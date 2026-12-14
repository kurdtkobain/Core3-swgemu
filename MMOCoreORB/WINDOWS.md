# Building Core3 (MMOCoreORB) on Windows

Core3 can be built on Windows with **clang-cl** and **CMake**, using **vcpkg**
for the third-party dependencies. The Unix build is unchanged.

## Prerequisites

- Visual Studio 2022 (or Build Tools) with the MSVC x64 toolchain, Windows SDK
  and the CMake/Ninja components
- LLVM/clang for Windows (`clang-cl` on `PATH`)
- CMake 3.20 or newer
- [vcpkg](https://github.com/microsoft/vcpkg) with `VCPKG_ROOT` pointing at it
- A Java runtime (needed by `idlc` to generate the ORB sources)
- A MySQL/MariaDB server for the game database (the client library comes from
  vcpkg)

## Configure and build

From `Core3/MMOCoreORB`, in an **x64 Developer Command Prompt** (so the
MSVC/Windows SDK environment is available to clang-cl):

```bat
cmake --preset windows-clang-cl
cmake --build --preset windows-clang-cl
```

The dependencies are declared in `vcpkg.json` and installed automatically by
vcpkg on the first configure. The server binary is copied to `bin\core3.exe`
after a successful build.

To also build the client, enable `ENABLE_BUILD_CLIENT` (it is ON by default).
Use the `windows-clang-cl-debug` preset for a debug build.

## Notes

- engine3 is built as part of the configure through the engine3 submodule.
  Build it standalone first if you prefer
  (`cmake --preset windows-clang-cl` in
  `utils/engine3/MMOEngine`, see its `WINDOWS.md`).
- Lua is pinned to 5.3 in `vcpkg.json` (the Lua API used by the server and by
  engine3 targets 5.3).
- Berkeley DB 5.3.28 is downloaded from Oracle and built from source at
  configure time (`utils/engine3/MMOEngine/build/cmake/Modules/BerkeleyDB53.cmake`),
  matching the Berkeley DB version used on Linux so database environments are
  compatible between platforms.
- The concurrent queues use Boost.Lockfree by default. Configure with
  `-DUSE_MOODYCAMEL_QUEUE=ON` (or use the `windows-clang-cl-moodycamel`
  preset) to use the vendored moodycamel queue instead, which removes the
  Boost.Lockfree dependency entirely.
- The pthreads API is provided by PThreads4W (vcpkg port `pthreads`), and the
  MySQL client by the `libmysql` port.
- Unix-only features are compiled out on Windows: the forked child-process
  watchdog/service mode, the gdb stub, and kernel memory protection through
  multimmap. `odb3` is not Unix-only, but it is optional (`ENABLE_ODB`) and has
  not been tested on Windows.
- At runtime the vcpkg DLL dependencies (Lua, PThreads4W, MySQL, OpenSSL,
  zlib, Boost) must be next to `core3.exe`. vcpkg copies them next to the
  executable in the build directory; copy them to `bin\` together with the
  binary.
- The Linux/macOS build still uses
  `cmake -S . -B build && cmake --build build`, with the system Lua, Berkeley DB,
  MySQL client and Boost.
