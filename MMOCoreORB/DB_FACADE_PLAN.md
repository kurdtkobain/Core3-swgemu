# Database backend facade plan

**Status:** proposal, for review
**Scope:** engine3 persistence layer (`engine/db`) + ORB object store
**Goal:** make the object store backend-pluggable: Berkeley DB (current default),
SQLite (dev/tracing), MySQL (production scale).

---

## 1. Why

Berkeley DB is opaque to inspect and recover, and every custom inspection tool
has to be maintained against engine changes. SQL backends give us standard
tooling (a live server's objects can be traced with `sqlite3` / any SQL client)
and a path to better scaling. The facade is what makes that a configuration
choice instead of a rewrite.

Non-goals:

- redesigning the serialized object format,
- replacing the existing MySQL use for accounts / Mantis,
- normalized ("Oracle-style") object schemas.

## 2. Current state (measured)

- Berkeley wrapper: **~2020 LOC** across 13 files in
  `utils/engine3/MMOEngine/src/engine/db/berkeley/`.
- **18 files** reference `berkeley::` directly today: 13 in the engine
  (`engine/db/*`, `engine/orb/db/*`) and 5 in MMOCoreORB
  (`ObjectManager`, `StructureManager`, `SWGRealmsAPI`, `ObjectDatabaseCore`).
- BDB features actually used:
  - transactions incl. parent/child,
  - cursors: first/next/prev/last, search key, search-key-range, duplicates,
  - secondary indexes (`associate`) and dup keys (`DB_DUPSORT`),
  - partial get (`pget`),
  - lock modes (default / read committed / dirty read / RMW),
  - environment tuning (cache, locks, log), checkpoints, deadlock detection,
    `failcheck`, truncate, compact, stat.

The leak is concentrated: the ORB layer talks to `berkeley::Transaction`,
`Cursor`, `DatabaseEntry`, `LockMode` and `CursorConfig`.

## 3. Target architecture

```
engine::db
├── Environment / Transaction / Database / Cursor / DatabaseEntry / LockMode
├── Backend factory (config: "berkeley" | "sqlite" | "mysql")
└── backend/
    ├── berkeleydb/   (existing code, wrapped; default)
    ├── sqlite/
    └── mysql/
```

Rules:

1. Nothing outside `engine/db/backend/*` includes a backend header or mentions
   the backend namespace.
2. The facade owns generic behaviour that all backends share (secondary index
   maintenance, error mapping, nested-transaction emulation).
3. Backend-specific admin (BDB lock/cache tuning, SQLite pragmas, MySQL
   connection settings) stays inside the backend.

## 4. Facade API sketch

```cpp
namespace engine::db {

enum class LockMode { DEFAULT, READ_COMMITTED, READ_UNCOMMITTED, RMW };
enum class Status   { OK, NOT_FOUND, KEY_EXISTS, DEADLOCK, CORRUPT,
                      IO_ERROR, NOT_SUPPORTED, UNKNOWN };

class Transaction {
public:
    virtual ~Transaction();
    virtual Status commit()  = 0;
    virtual Status abort()   = 0;
    virtual Transaction* beginNested() = 0;   // savepoint / child txn
    virtual Status checkpoint() = 0;          // no-op where unsupported
};

class DatabaseEntry { /* key/data buffer, already exists */ };

class Cursor {
public:
    virtual bool first() = 0;
    virtual bool next()  = 0;
    virtual bool prev()  = 0;
    virtual bool last()  = 0;
    virtual bool search(const DatabaseEntry& key) = 0;
    virtual bool searchRange(DatabaseEntry& key) = 0;  // key >= input, updated
    virtual bool nextDup() = 0;
    virtual Status getKey(DatabaseEntry&)   = 0;
    virtual Status getValue(DatabaseEntry&) = 0;
};

class Database {
public:
    virtual Status get(Transaction*, DatabaseEntry& key,
                       DatabaseEntry& data, LockMode = LockMode::DEFAULT) = 0;
    virtual Status put(Transaction*, DatabaseEntry& key, DatabaseEntry& data) = 0;
    virtual Status del(Transaction*, DatabaseEntry& key) = 0;
    virtual Cursor* cursor(Transaction*) = 0;
    virtual Status truncate(Transaction*) = 0;
    virtual Status stat(DatabaseStats&) = 0;
    virtual Status sync() = 0;
    // secondary index; callback computes secondary keys from (key,data)
    virtual Status associate(Database* secondary,
        int (*callback)(Database* secondary, const DatabaseEntry* key,
                        const DatabaseEntry* data, DatabaseEntry* skey)) = 0;
};

class Environment {
public:
    static Environment* open(const String& dir, const EnvironmentConfig&);
    virtual Transaction* begin(Transaction* parent = nullptr,
                               LockMode = LockMode::DEFAULT) = 0;
    virtual Database* openDatabase(const String& file, const String& name,
                                   const DatabaseConfig&) = 0;
    virtual Status checkpoint(const CheckpointConfig&) = 0;
    virtual Status detectDeadlocks() = 0;
    virtual Status failCheck() = 0;
    virtual void close() = 0;
};

} // namespace engine::db
```

`berkeley::LockMode`, `CursorConfig`, `DatabaseEntry` move up (or are renamed)
so callers stop depending on a backend namespace.

## 5. Backend semantics matrix

| Concern | Berkeley DB | SQLite | MySQL (InnoDB) |
|---|---|---|---|
| Transactions | native, nested via parent txn | `BEGIN` + `SAVEPOINT` | `START TRANSACTION` + `SAVEPOINT` |
| Lock modes | lock manager; dirty read possible | ignore (WAL readers see a consistent snapshot); `READ_UNCOMMITTED` not really possible | `DEFAULT` → plain; `RMW` → `SELECT … FOR UPDATE`; `READ_UNCOMMITTED` → `READ UNCOMMITTED` |
| Deadlocks | `DB_LOCK_DEADLOCK` + retry | `SQLITE_BUSY` + retry | `ER_LOCK_DEADLOCK` + retry |
| Duplicate keys | `DB_DUPSORT` | secondary table / composite PK | composite PK index |
| Cursors | native | prepared statement + ordering | prepared statement + ordering |
| Secondary index | `associate` callback | maintained by facade in txn | maintained by facade in txn |
| Partial get | `DB_DBT_PARTIAL` | `substr()` or full blob | `SUBSTRING()` or full blob |
| Checkpoint | log checkpoint | `wal_checkpoint` (tunable) | server-managed (no-op) |
| Multi-process | shared env (`DB_SYSTEM_MEM`) | same-host WAL is multi-process | client/server |
| Recovery | `db_recover` | automatic (WAL/journal) | automatic |

## 6. SQL schema (SQLite and MySQL)

One logical table set per existing `.db` name (SQLite: one file per name;
MySQL: one table per name, or `db_name` column in a single table).

```sql
CREATE TABLE objects (
    oid     BIGINT UNSIGNED PRIMARY KEY,   -- SQLite: see note below
    class   TEXT,                          -- serialized class name, for tracing
    data    BLOB NOT NULL,                  -- compressed/serialized object
    updated BIGINT                         -- seconds since epoch
);

-- one table per secondary index
CREATE TABLE objects_<index> (
    skey BLOB NOT NULL,
    oid  BIGINT UNSIGNED NOT NULL,
    PRIMARY KEY (skey, oid)
);

CREATE TABLE metadata (
    name  TEXT PRIMARY KEY,
    value TEXT NOT NULL                    -- schema/format version
);
```

Notes:

- **uint64 keys:** MySQL `BIGINT UNSIGNED` covers the full range. SQLite
  `INTEGER` is signed 64-bit; OIDs above 2^63-1 would break. Safest SQLite
  option is a `BLOB(8)` key or a `WITHOUT ROWID` table keyed by BLOB. Decide
  after checking the OID range in a real database.
- `class` is filled at save time from the object's type info (cheap, and the
  whole point of the tracing goal).
- `data` keeps the existing serialized/compressed format unchanged.

## 7. Secondary indexes

Today the callback is a BDB `associate` function receiving raw `DBT`s.
Plan: move the callback into the facade. On every `put`/`del` the facade:

1. calls the callback to compute zero or more secondary keys,
2. updates `objects_<index>` rows in the same transaction,
3. serves secondary cursors by joining to `objects`.

This keeps one implementation for all backends and preserves
`pGetMultiple`-style access (secondary key → primary key + value).

## 8. Phasing and acceptance criteria

### Phase 0 – baseline (S)
- Build and boot the current server; record BDB `stat` output (object counts,
  blob sizes, page counts) and instrument writes/sec, transactions/sec,
  average transaction size.
- Produce a reference database copy for round-trip tests.
- **Acceptance:** numbers documented in this file.

### Phase 1 – facade + BDB adapter (M)
- Introduce `engine::db` facade types; port the existing BDB code behind it.
- Update the 18 call sites.
- **Acceptance:** core3 still boots to `READY`; same object count after a
  boot/write cycle; BDB file layout unchanged; no backend namespace in callers.

### Phase 2 – SQLite backend (M)
- Implement the facade over SQLite (WAL, `synchronous=NORMAL`,
  `busy_timeout`, one writer connection pool).
- **Acceptance:** full object-by-object byte comparison against the BDB
  reference dump; server boots to `READY`; write throughput measured and
  documented; kill -9 during writes reopens cleanly.

### Phase 3 – MySQL backend (L)
- Implement the facade over MySQL using the existing client library.
- **Acceptance:** same round-trip comparison; boot to `READY`; multi-process
  (`odb3` + zones) smoke test; deadlock retry verified; throughput measured.

### Phase 4 – switch-over and docs (S)
- Config option `engine.databaseBackend = berkeley|sqlite|mysql`.
- Default stays `berkeley` until the benchmark numbers justify changing it.
- Document the SQL schema and tracing queries in `WINDOWS.md`/README.

## 9. Testing strategy

1. **Round-trip:** iterate every OID from the reference BDB environment, read
   through each backend, compare exact bytes.
2. **Boot:** start the server on a converted database, reach `READY`.
3. **Crash:** kill the process during a write burst, reopen, verify integrity.
4. **Performance:** replay a captured workload (transaction sizes and blob
   distribution from the baseline) on each backend and record
   ops/sec, p50/p99 latency.
5. **Scale estimate:** extrapolate to 4000 concurrent users from measured
   writes/player/sec, not guesses.

## 10. Performance notes / 4000-user question

- SQLite: one writer; with WAL + `synchronous=NORMAL` + batched transactions
  it can do tens of thousands of small writes/sec. The risk is the single
  writer lock and checkpoint stalls.
- MySQL: row-level locking and true concurrent writers; network round-trip
  latency is the cost, largely hidden by the existing commit-thread batching.
- Berkeley DB: page-level locking is actually good for concurrent writes; its
  weakness is tooling, not throughput.
- The decision should be made from Phase 0 measurements, not assumptions.

## 11. Risks

- **SQLite write bottleneck** at high concurrency (see above).
- **MySQL latency** in the transaction path if batching regresses.
- **uint64 keys in SQLite** (signed 64-bit limitation).
- **Semantic drift**: BDB lock modes, dup ordering, and partial get have no
  exact SQL equivalents; facade must document the mapping.
- **ODB multi-process environment** assumptions (`shm_key`) do not map to SQL.
- **Maintenance cost**: three backends instead of one; keep BDB as the
  reference implementation and run the round-trip test in CI.
- **Windows/Linux parity**: SQL backends must behave identically on both.

## 12. Open questions

1. Is BDB to remain the default after the SQL backends exist?
2. Is MySQL an acceptable hard dependency for a production server, or must it
   stay optional?
3. What is the real target: live tracing while the server runs, offline
   inspection, editing, or long-term storage migration?
4. Is 4000 concurrent users a real target or a stress ceiling?
5. Is an interim SQLite **trace mirror** (write-through copy of oid/class/blob)
   wanted to get tracing sooner, independent of the full facade?
