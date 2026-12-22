# C/C++ Builds
Configure and build C and C++ projects with CMake, speed up rebuilds with ccache and debug the result with GDB. For other compiled languages see [Go and Rust Toolchains](go-rust-toolchains.md).

Documentation: [CMake](https://cmake.org/cmake/help/latest/), [CMake presets](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html), [CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html), [ccache manual](https://ccache.dev/manual/latest.html), [GDB manual](https://sourceware.org/gdb/current/onlinedocs/gdb/)

## CMake: Configure
COMMAND | DESCRIPTION
---|---
`cmake -S . -B build` | Configure source `.` into `build/` (3.13+)
`cmake -S . -B build -DCMAKE_BUILD_TYPE=Release` | Set a cache variable
`cmake -S . -B build -G Ninja` | Choose a generator
`cmake -S . -B build -G "Ninja Multi-Config"` | Pick the configuration at build time (3.17+)
`cmake --fresh -S . -B build` | Discard the old cache and configure again (3.24+)
`cmake -S . -B build -U<NAME>` | Remove a cache entry (globs allowed)
`cmake -N -L build` | List cache variables without reconfiguring
`cmake -N -LAH build` | Include advanced variables and help text
`cmake --help` | Options, and the generators on this platform (`*` marks the default)

A generator cannot be changed in an existing build directory: use `--fresh` or a new one.

## CMake: Common Cache Variables
Pass as `-D<NAME>=<VALUE>`.

OPTION | DESCRIPTION
---|---
`CMAKE_BUILD_TYPE` | `Debug`, `Release`, `RelWithDebInfo` or `MinSizeRel` (single-configuration generators only)
`CMAKE_INSTALL_PREFIX` | Install root (`/usr/local` by default on UNIX)
`CMAKE_PREFIX_PATH` | Extra prefixes for `find_package` and friends
`CMAKE_C_COMPILER` / `CMAKE_CXX_COMPILER` | Compiler. Set on the first configure
`CMAKE_C_FLAGS` / `CMAKE_CXX_FLAGS` | Extra compiler flags
`CMAKE_CXX_STANDARD` | C++ standard, e.g. `17` or `20`
`CMAKE_EXPORT_COMPILE_COMMANDS=ON` | Write `compile_commands.json` (Makefile and Ninja generators)
`CMAKE_TOOLCHAIN_FILE` | Cross-compile or package manager toolchain file
`CMAKE_C_COMPILER_LAUNCHER` / `CMAKE_CXX_COMPILER_LAUNCHER` | Prefix compile commands, e.g. `ccache`
`BUILD_SHARED_LIBS=ON` | Libraries without an explicit type are shared
`BUILD_TESTING=OFF` | Skip tests in projects that use `include(CTest)`
`CMAKE_POLICY_VERSION_MINIMUM=3.5` | Configure old projects that CMake 4 rejects (4.0+)

Environment variables that set defaults: `CMAKE_GENERATOR` (3.15+), `CMAKE_BUILD_TYPE` (3.22+), `CMAKE_EXPORT_COMPILE_COMMANDS` (3.17+), `CMAKE_TOOLCHAIN_FILE` (3.21+), `CMAKE_BUILD_PARALLEL_LEVEL` (3.12+).

## CMake: Build and Install
COMMAND | DESCRIPTION
---|---
`cmake --build build` | Build with whichever generator was used
`cmake --build build --parallel <JOBS>` | Parallel build, or `-j` (3.12+)
`cmake --build build --target <TARGET>` | One target, or `-t`
`cmake --build build --target help` | List targets (Makefile generators)
`cmake --build build --config Release` | Configuration for multi-configuration generators
`cmake --build build --clean-first` | Clean, then build
`cmake --build build --verbose` | Show the compiler command lines
`cmake --install build` | Install (3.15+)
`cmake --install build --prefix <DIR>` | Override the install prefix
`cmake --install build --component <NAME>` | One install component
`cmake --install build --config Release` | Multi-configuration install
`cmake --install build --strip` | Strip binaries while installing

## CMake: Presets
`CMakePresets.json` (commit it) and `CMakeUserPresets.json` (keep local) live next to the top `CMakeLists.txt`. Minimum versions: configure presets 3.19, build and test presets 3.20, preset file `"version": 3` 3.21, workflow presets 3.25 (`"version": 6`).

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "dev",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/${presetName}",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
      }
    }
  ],
  "buildPresets": [{ "name": "dev", "configurePreset": "dev" }],
  "testPresets": [
    {
      "name": "dev",
      "configurePreset": "dev",
      "output": { "outputOnFailure": true }
    }
  ]
}
```

COMMAND | DESCRIPTION
---|---
`cmake --list-presets=all` | List presets of every type
`cmake --preset dev` | Configure
`cmake --build --preset dev` | Build
`ctest --preset dev` | Test
`cmake --workflow --preset <NAME>` | Run a workflow preset: configure, build, test in order (3.25+)

`-D` on the command line overrides a preset's cache variable.

## CTest
Needs `include(CTest)` or `enable_testing()` and `add_test()` in the project.

COMMAND | DESCRIPTION
---|---
`ctest --test-dir build` | Run tests (3.20+; before that, `cd build && ctest`)
`ctest --test-dir build --output-on-failure` | Show the output of failed tests
`ctest --test-dir build -j <JOBS>` | Run in parallel
`ctest --test-dir build -N` | List tests without running them
`ctest --test-dir build -R <REGEX>` | Only tests whose name matches
`ctest --test-dir build -E <REGEX>` | Exclude matching names
`ctest --test-dir build -L <REGEX>` | Only tests with a matching label
`ctest --test-dir build -V` | Verbose output
`ctest --test-dir build --rerun-failed` | Only those that failed last time
`ctest --test-dir build --stop-on-failure` | Stop at the first failure
`ctest --test-dir build --repeat until-fail:<N>` | Repeat to catch flaky tests (3.17+)
`ctest --test-dir build --timeout <SECONDS>` | Default per-test timeout
`ctest --test-dir build --no-tests=error` | Fail if no tests are found
`ctest --test-dir build --output-junit <FILE>` | JUnit XML report (3.21+)
`ctest --test-dir build -C Release` | Configuration for multi-configuration generators

## Cross-Compiling
A toolchain file for 64-bit ARM Linux, saved as `cmake/aarch64.cmake` (Debian and Ubuntu package `g++-aarch64-linux-gnu`):

```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)

set(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)

# Optional: a copy of the target's root filesystem
# set(CMAKE_SYSROOT /path/to/sysroot)

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

COMMAND | DESCRIPTION
---|---
`cmake -S . -B build-arm64 --toolchain cmake/aarch64.cmake` | Configure with it (3.21+)
`cmake -S . -B build-arm64 -DCMAKE_TOOLCHAIN_FILE=cmake/aarch64.cmake` | Older form
`readelf -h build-arm64/<BINARY>` | Check the `Machine:` line

Use a separate build directory: the toolchain file is read on the first configure.

## ccache: Setup
ccache caches compiler output, so recompiling unchanged code is close to free. It does not cache linking.

COMMAND | DESCRIPTION
---|---
`cmake -S . -B build -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache` | Use it in a CMake project (Makefile and Ninja generators)
`export CMAKE_C_COMPILER_LAUNCHER=ccache` | Default for new build directories (3.17+; same for `CXX`)
`ccache gcc -c main.c` | Wrap one compile
`export PATH="/usr/lib/ccache:$PATH"` | Masquerade as the compiler (Debian and Ubuntu path)
`CCACHE_DISABLE=1 <COMMAND>` | Bypass the cache
`CCACHE_RECACHE=1 <COMMAND>` | Ignore cached results and store fresh ones

## ccache: Statistics and Size
COMMAND | DESCRIPTION
---|---
`ccache -s` | Hit rate and cache size
`ccache -sv` / `ccache -svv` | More detail, including why calls were uncacheable
`ccache -z` | Zero the counters
`ccache -M 10G` | Set the maximum size (default 5 GiB, `0` = no limit)
`ccache -F <NUM>` | Maximum number of files (`0` = no limit)
`ccache -c` | Clean up and recalculate sizes
`ccache -C` | Delete everything in the cache
`ccache --evict-older-than 7d` | Delete entries not used for 7 days
`ccache -x` | Compression statistics
`ccache -X <LEVEL>` | Recompress the cache
`ccache -p` | Show the configuration and where each value comes from
`ccache -o <KEY>=<VALUE>` | Write a setting to the config file
`ccache -k <KEY>` | Print one setting

The default cache directory on Linux is `~/.cache/ccache` (an existing `~/.ccache` takes precedence). Override it with `CCACHE_DIR`.

## ccache: CI
Persist `CCACHE_DIR` between jobs with the CI system's cache, keyed by compiler and architecture.

```bash
export CCACHE_DIR="$PWD/.ccache"
export CCACHE_MAXSIZE=2G
export CCACHE_COMPILERCHECK=content   # hash the compiler, not its mtime
export CCACHE_BASEDIR="$PWD"          # relative paths, so checkouts can move
export CCACHE_NOHASHDIR=1             # ignore the build directory with -g

ccache -z
cmake -S . -B build -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
cmake --build build --parallel "$(nproc)"   # a bare --parallel can mean unlimited make jobs
ccache -s
```

`CCACHE_NOHASHDIR` can leave another job's build path in the debug information. To share a cache between machines, see `remote_storage` (4.7+; called `secondary_storage` in 4.4 to 4.6) in the manual.

## GDB: Run
Build with debug information (`-g`, or `CMAKE_BUILD_TYPE=Debug` or `RelWithDebInfo`).

COMMAND | DESCRIPTION
---|---
`gdb ./app` | Load a program
`gdb --args ./app <ARG1> <ARG2>` | Load it with arguments
`gdb -tui ./app` | Start with the source window
`gdb -q -batch -ex run -ex bt --args ./app <ARGS>` | Run once and print a backtrace if it crashes
`gdb -x <FILE> ./app` | Run commands from a file
`run <ARGS>` / `r` | Start the program
`start` | Run and stop at `main`
`starti` | Stop at the first instruction
`set args <ARGS>` / `show args` | Change or show arguments
`set env <NAME>=<VALUE>` | Environment for the program
`kill` / `quit` | Stop the program / leave GDB
`layout src` / `tui disable` | Show or close the text UI

## GDB: Breakpoints and Stepping
COMMAND | DESCRIPTION
---|---
`break <FUNCTION>` / `b` | Break at a function
`break <FILE>:<LINE>` | Break at a line
`break <LOCATION> if <CONDITION>` | Conditional breakpoint
`tbreak <LOCATION>` | Break once
`rbreak <REGEX>` | Break on every matching function
`catch throw` / `catch catch` | Stop when a C++ exception is thrown or caught
`catch syscall <NAME>` / `catch fork` | Stop on a system call or fork
`info breakpoints` | List breakpoints, watchpoints and catchpoints
`disable <NUM>` / `enable <NUM>` | Toggle one
`delete <NUM>` | Delete it (all if no number)
`commands <NUM>` | Commands to run when it is hit, finished with `end`
`save breakpoints <FILE>` | Save them for `-x` or `source`
`continue` / `c` | Resume
`next` / `n` | Step over
`step` / `s` | Step into
`finish` | Run until the current function returns
`until <LOCATION>` / `advance <LOCATION>` | Run to a location

## GDB: Backtraces and Data
COMMAND | DESCRIPTION
---|---
`bt` | Backtrace
`bt full` | Backtrace with local variables
`thread apply all bt` | Backtrace of every thread
`info threads` / `thread <NUM>` | List or switch threads
`frame <NUM>` / `up` / `down` | Move between stack frames
`info frame` / `info args` / `info locals` | Frame details, arguments, locals
`list` | Show source
`print <EXPR>` / `p` | Evaluate an expression
`print/x <EXPR>` | In hexadecimal
`print *<PTR>@<N>` | `N` elements of an array behind a pointer
`ptype <EXPR>` | Show its type
`display <EXPR>` | Print at every stop
`x/8wx <ADDRESS>` | Eight words of memory in hex
`set var <NAME>=<VALUE>` | Change a variable
`info registers` / `disassemble /s` | Registers / assembly with source
`set print pretty on` | Indented structs
`set pagination off` | No "press return" pauses
`handle SIGPIPE nostop noprint pass` | Do not stop on a signal
`set follow-fork-mode child` | Debug the child after a fork

## GDB: Watchpoints
COMMAND | DESCRIPTION
---|---
`watch <EXPR>` | Stop when the value changes
`rwatch <EXPR>` | Stop when it is read
`awatch <EXPR>` | Stop on read or write
`watch <EXPR> if <CONDITION>` | Conditional watchpoint
`watch -location <EXPR>` | Watch the address, so it survives leaving scope
`info watchpoints` | List them

Watching a local variable needs the program to be running and stopped where it is in scope.

## GDB: Attach to a Process
COMMAND | DESCRIPTION
---|---
`gdb -p <PID>` | Attach to a running process (it pauses)
`attach <PID>` | Attach from inside GDB
`detach` | Let it carry on
`gcore -o <PREFIX> <PID>` | Save `PREFIX.PID` core file of a running process

`ptrace: Operation not permitted`: with Yama `ptrace_scope=1` (check `/proc/sys/kernel/yama/ptrace_scope`) you may only trace your own child processes, so use `sudo`. In a container, add the `SYS_PTRACE` capability.

## GDB: Core Dumps
COMMAND | DESCRIPTION
---|---
`ulimit -c unlimited` | Allow core files from this shell
`cat /proc/sys/kernel/core_pattern` | Where cores go (`\|` means they are piped to a handler)
`coredumpctl list` | Dumps collected by `systemd-coredump`
`coredumpctl debug <PID>` | Open one in GDB (latest if no argument)
`gdb ./app <CORE_FILE>` | Open a core file; use the exact binary that crashed
`generate-core-file <FILE>` | Write a core of the program being debugged
`set substitute-path <FROM> <TO>` | Find sources that moved since the build

## Troubleshooting
SYMPTOM | FIX
---|---
`CMAKE_BUILD_TYPE` has no effect | Multi-configuration generator: use `--config` and `ctest -C`
Compiler or generator change ignored | `cmake --fresh`, or a new build directory
`No symbol table is loaded` | Rebuild with `-g`
`<optimized out>` | Debug an unoptimised build (`-O0` or `-Og`)
ccache always misses between directories | Set `base_dir`; `-g` also needs `hash_dir = false` or `-fdebug-prefix-map`
ccache misses after reinstalling the compiler | `compiler_check = content`

## Not Verified
Checked on Debian 13 with CMake 3.31.6, ccache 4.11.2 and GDB 16.3, and minimum versions against the official documentation. Not run: anything that needs CMake 4, attaching to a process (blocked in the test container), `gcore`, `coredumpctl`, the text UI, `CMAKE_SYSROOT`, running the cross-compiled binary, and ccache remote storage.

## See Also
- [Go and Rust Toolchains](go-rust-toolchains.md)
- [Git](git.md)
