# Build system

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `SConstruct`, both build scripts, `requirements.txt`, the manifest, `.gitignore`, `deploy.yml` and godot-cpp's `SConstruct` and `tools/*.py` (shared clone on branch `4.5`); `scons -n` dry runs, small partial builds, a `scons -c` run and `g++ -fsyntax-only` checks (SCons 4.11.0, Python 3.14.2, Linux x86_64 host) in scratch copies of `SConstruct`, `C.H.E.S.S/modules/` and godot-cpp (one copy held the full 596 MB clone without `.git`); both scripts run against a stub `scons`; `readelf` and `objdump` on the local binaries; `file` on a macOS library read out of git history (`origin/dev/macos-setup`); headless Godot 4.7.2 load probes against a scratch copy of the project. **Audience:** contributors and maintainers.

## At a glance

| Question | Answer |
|---|---|
| What is built | One shared library, `C.H.E.S.S/bin/libkCC_modules<suffix>.so` (or `.dll`), from the five `.cpp` files in `C.H.E.S.S/modules/`, linked against godot-cpp's static library. |
| Tool | SCons, run from the repo root. The root `SConstruct` is short (about three dozen lines) and delegates almost everything to `godot-cpp/SConstruct`. |
| Contract | The output file name must equal one of the six `[libraries]` values in `C.H.E.S.S/bin/gdexample.gdextension`. A name the manifest does not list is never loaded. |
| Typical commands | One `scons` run per platform and target, from the repo root. The commands are in [getting-started.md](getting-started.md#3-build-the-extension); the name each one produces is in [Option combinations](#option-combinations-against-the-manifest). |
| Not built by | CI ([KI-009](../known-issues.md#ki-009), major) and neither build script is reliable ([KI-008](../known-issues.md#ki-008), major; [KI-054](../known-issues.md#ki-054), minor). |
| Hazards worth knowing first | Several ordinary scons options silently change the output name ([KI-078](../known-issues.md#ki-078), info). Local Linux binaries need glibc 2.38 ([KI-053](../known-issues.md#ki-053), minor). `scons -c` deletes godot-cpp's generated bindings, which is not in the register (see [Cleaning](#cleaning-and-rebuilding)). Ranked list: [Build-system issues by priority](#build-system-issues-by-priority). |

## Build-system issues by priority

What blocks what: a direct `scons` run with default options names its output as the manifest expects on x86_64 Linux and Windows (dry runs; no full build was run for this page), so none of the items below stops a local build on those hosts. On a Mac the script route is blocked by KI-008. A release from CI is blocked first by KI-009.

| Priority | Item | Effect on a contributor | Proposed |
|---|---|---|---|
| 1 | [KI-009](../known-issues.md#ki-009), major | CI never builds the extension, so the Godot export is predicted to fail on branches that track no library (static trace, not observed in CI; see [How CI relates](#how-ci-relates)). | Build per platform in CI and stage the release names in `C.H.E.S.S/bin/` before export. |
| 2 | [KI-008](../known-issues.md#ki-008), major | `build_modules_macos.sh` exits silently and builds nothing. | Run the two `scons platform=macos ...` lines directly; fix the counters ([BLD-05](troubleshooting.md#bld-05)). |
| 3 | [KI-053](../known-issues.md#ki-053), minor | Linux libraries built on a recent distribution do not load on older ones. Matters when a Linux build is shipped. | Build Linux in an older-glibc container and record the minimum. |
| 4 | [KI-054](../known-issues.md#ki-054), minor | `build_modules.sh` assumes Linux or WSL and mislabels the macOS output. | Call `scons` directly ([BLD-06](troubleshooting.md#bld-06)). |
| 5 | [KI-078](../known-issues.md#ki-078), info | Ordinary options and ARM hosts produce names the manifest does not list. The register's "objects are per target" sentence does not match the observed paths (see [Source discovery](#source-discovery)). | Check the name after each build ([BLD-04](troubleshooting.md#bld-04)); correct the register sentence. |
| 6 | Not in the register: `scons -c` removes the shared `godot-cpp/gen/` | Cleaning one target deletes the generated bindings that every target shares (observed in a scratch copy); the next build of any target regenerates them. In a worktree the directory belongs to the shared clone. | Clean by deleting `build_cache/` and the one library instead ([Cleaning](#cleaning-and-rebuilding)). |
| 7 | Not in the register: debug and release share one set of module `.os` paths | Switching target recompiles the five module files and relinks. Mild. | No change proposed; this explains why a target switch rebuilds the module files. |
| 8 | Not in the register: worktrees share one godot-cpp clone | Inferred, not tested: concurrent builds from two worktrees write the same files in `godot-cpp/gen` and `godot-cpp/bin`. | Build one at a time. |

## Toolchain

| Piece | Requirement | Notes |
|---|---|---|
| SCons | `requirements.txt` pins `SCons==4.10.1`. godot-cpp's `SConstruct` itself only asserts SCons 4.0 or newer and Python 3.8 or newer. | The dry runs for this page used the distribution's SCons 4.11.0 on Python 3.14.2 and worked, so the pin is not a hard limit. The README's prerequisites and install steps are stale ([KI-058](../known-issues.md#ki-058)). If the shell cannot find `scons`, see [BLD-11](troubleshooting.md#bld-11). |
| godot-cpp | A clone at the repo root named `godot-cpp/`, on branch `4.5`. It is gitignored (`/godot-cpp`). | In this worktree `godot-cpp` is a symlink to the main checkout's clone (observed: branch `4.5` at `27d9dd2`; its `gdextension/extension_api.json` header says Godot 4.5.0). Every worktree therefore shares the clone's generated bindings, objects and static libraries. |
| Linux compiler | `g++` by default; `use_llvm=yes` switches to `clang++`. | The local Linux libraries were built with GCC 15.3.1 (`.comment` section of the `.so`). A missing compiler is [BLD-11](troubleshooting.md#bld-11). |
| Windows compiler | MinGW-w64 (`x86_64-w64-mingw32-g++`) when cross-compiling from Linux or WSL. | godot-cpp also has native MSVC and MinGW branches. No repo document or script exercises them, and they were not run here. A missing MinGW compiler is [BLD-07](troubleshooting.md#bld-07). |
| macOS compiler | Xcode command line tools on a Mac, or OSXCross on Linux (`OSXCROSS_ROOT` set in the environment, plus `osxcross_sdk=<darwinNN>`). | Without a Mac host or `OSXCROSS_ROOT`, godot-cpp raises `Required toolchain not found for platform macos` ([BLD-10](troubleshooting.md#bld-10)). |

## SConstruct walk-through

```text
scons [options]
  |
  +- SConscript("godot-cpp/SConstruct") -> env
  |     options, platform tool, flags, defines, env["suffix"]
  |     bindings    godot-cpp/gen/...                       (from extension_api.json)
  |     static lib  godot-cpp/bin/libgodot-cpp<suffix>.a    (added to LIBS, Default)
  |
  +- macOS only: SHLIBSUFFIX = ".so"
  +- VariantDir  build_cache/<platform>  ->  C.H.E.S.S/modules   (duplicate=0)
  +- Glob        build_cache/<platform>/*.cpp  ->  <name>.os objects
  +- SharedLibrary  C.H.E.S.S/bin/libkCC_modules<suffix><SHLIBSUFFIX>
  +- Default(library)
```

| Statement in `SConstruct` | Effect |
|---|---|
| `env = SConscript("godot-cpp/SConstruct")` | godot-cpp registers its options, resolves platform, target and arch, selects the toolchain, appends flags and defines, computes `env["suffix"]`, sets up binding generation and the static library `godot-cpp/bin/libgodot-cpp<suffix>.a`, appends that library to `LIBS` and its include directories to `CPPPATH`, and returns `env`. |
| `if env["platform"] == "macos": env["SHLIBSUFFIX"] = ".so"` | SCons's darwin platform sets `SHLIBSUFFIX` to `.dylib` (read in SCons 4.11.0's `Platform/darwin.py`). The override makes a native Mac build match the manifest's `.so` names. On a Linux host using OSXCross SCons's default is already `.so`, so the line changes nothing there. |
| `VariantDir("build_cache/<platform>", "C.H.E.S.S/modules", duplicate=0)` | Module objects are written under `build_cache/<platform>/`. `duplicate=0` means sources are not copied: the compiler reads `C.H.E.S.S/modules/*.cpp` in place. |
| `env.Append(CPPPATH=["C.H.E.S.S/modules/"])` | Adds `-IC.H.E.S.S/modules` to every compile line (dry run). It is redundant for the current layout: the bare-name includes between module files (`#include "board.h"`) resolve through the compiler's same-directory lookup for quoted includes, because `duplicate=0` compiles the sources in place. All five `.cpp` files passed `g++ -fsyntax-only` without the flag (scratch check). A header placed in another directory would need it. godot-cpp separately adds `godot-cpp/gdextension`, `godot-cpp/include` and `godot-cpp/gen/include`. |
| `sources = Glob("build_cache/<platform>/*.cpp")` | Source discovery; see below. |
| `env.SharedLibrary("C.H.E.S.S/bin/libkCC_modules" + suffix + SHLIBSUFFIX, source=sources)` | Links the objects plus `libgodot-cpp<suffix>.a` into the output. The `lib` prefix is part of the literal name on every platform, so there is no double prefix on Windows. |
| `Default(library)` | Adds the library to the default targets. godot-cpp already makes its static library a default target, so bare `scons` builds both. Partial targets work (for example `scons platform=linux build_cache/linux/zobrist.os`). |

The two comments in `SConstruct` that mention `src/` and a rename from "NeuralNet" to "chess_ai" are stale; the code is authoritative ([KI-078](../known-issues.md#ki-078) lists them).

### What godot-cpp's SConstruct adds

| Behaviour | Detail |
|---|---|
| Options | Parsed with SCons `Variables` from the command line. A name it does not know only prints `WARNING: Unknown SCons variables were passed and will be ignored` (observed with `foo=bar`), so a misspelt option is silently dropped. A bad value for an enum option aborts (`target=release` gives `Invalid value for enum variable 'target'`). |
| `custom.py` | Read from `godot-cpp/`, not from the repo root: a `custom.py` containing `target="template_release"` flipped the output name when placed in `godot-cpp/` and had no effect in the repo root (scratch dry run). Inferred: in a worktree `godot-cpp/` is the shared clone, so a `custom.py` there would apply to every worktree's builds. Proposed: pass options on the command line instead. The `profile=<file>` argument is read the same way. |
| Parallelism | With no `-j`, godot-cpp sets the job count to the core count, minus one when there are more than four cores, and prints `Auto-detected N CPU cores ...`. An explicit `-j` is honoured and the message disappears (observed). |
| Shared cache | If the environment variable `SCONS_CACHE` is set, godot-cpp calls `CacheDir()` and switches the decider to MD5. The static library is excluded from the cache (`NoCache`). |
| Default platform and target | `platform` defaults to the host (`linux`, `macos` or `windows`) and is case-insensitive (`platform=Linux` worked). `target` defaults to `template_debug`. `platform=android`, `ios` and `web` are accepted by the option parser but the repo has no manifest entries for them; on this Linux host `ios` and `web` stopped with `Required toolchain not found` and `android` stopped with a Python traceback. |
| Dry run side effect | Even `scons -n` creates an empty `.sconsign.dblite` (observed). |

## Source discovery

The project's source list is not written anywhere. `Glob("build_cache/<platform>/*.cpp")` runs on every scons invocation. Because `build_cache/<platform>` is a variant directory, SCons maps the pattern back to `C.H.E.S.S/modules/` and returns the matching files there.

Observed in a scratch copy (Linux filesystem, `scons -n verbose=yes`):

| Change in `C.H.E.S.S/modules/` | Linked? |
|---|---|
| New `extra.cpp` | Yes: `build_cache/linux/extra.os` appears in the link line. |
| New `sub/x.cpp` | No: the glob is not recursive. |
| New `foo.cc` or `Upper.CPP` | No: only the literal pattern `*.cpp` matches (case-insensitive file systems were not tested). |
| `zobrist.cpp` removed | Its object is dropped from the link line. The stale `build_cache/linux/zobrist.os` stays on disk, unused. |

Current sources: `agent.cpp`, `board.cpp`, `neural_network.cpp`, `register_types.cpp`, `zobrist.cpp` (headers `agent.h`, `board.h`, `neural_network.h`, `register_types.h`, `zobrist.h`). A stray `*.cpp` left in the folder (a backup, a scratch test) is compiled and linked like any other. `modules/.gdignore` keeps Godot's file scan out of the folder.

Header dependencies are scanned: appending a line to `zobrist.h` made scons recompile `zobrist.cpp` while an untouched tree reported `is up to date` (probe).

**Object naming.** Module objects are `build_cache/<platform>/<name>.os` with no target in the name, so `template_debug` and `template_release` share one object path per platform.

- Cause: godot-cpp puts the suffix into `OBJSUFFIX` only, and `SharedObject` uses `SHOBJSUFFIX` (`.os` on the GCC, MinGW and OSXCross paths seen here).
- Evidence: the dry runs for both targets print `-o build_cache/linux/agent.os`; the main checkout's `build_cache/linux` and `build_cache/windows` hold only unsuffixed `.os` files; after building `zobrist.os` for `template_debug`, a dry run for `template_release` reported the object as to be rebuilt, a real `template_release` build recompiled it, and a dry run for `template_debug` then reported it as to be rebuilt again.
- Consequence: switching target recompiles the five module files and relinks. godot-cpp's own objects carry the suffix (`godot-cpp/src/core/class_db.linux.template_debug.x86_64.o`) and are untouched.
- Unknown: whether MSVC (a native Windows build) names the module objects differently.

Proposed: correct [KI-078](../known-issues.md#ki-078). Its text says "Objects are per target so debug and release do not collide", which the observed paths contradict. This page follows the observed paths.

Inferred, not tested: two scons processes in one checkout would write the same `.os` paths. Proposed: run one at a time per checkout.

## Output-name contract

### How the name is composed

godot-cpp's `generate()` builds `env["suffix"]`:

```python
suffix = ".{}.{}".format(env["platform"], env["target"])
if env.dev_build:
    suffix += ".dev"
if env["precision"] == "double":
    suffix += ".double"
suffix += "." + env["arch"]
if env["ios_simulator"]:
    suffix += ".simulator"
if not env["threads"]:
    suffix += ".nothreads"
```

`SConstruct` then names the library `C.H.E.S.S/bin/libkCC_modules` + `suffix` + `SHLIBSUFFIX`, giving `libkCC_modules.<platform>.<target>[.dev][.double].<arch>[.simulator][.nothreads].<so|dll>`. The same suffix, plus `libgodot-cpp` and `.a`, names godot-cpp's static library. godot-cpp also prepends it to its object suffix (`OBJSUFFIX = suffix + OBJSUFFIX`), giving godot-cpp objects such as `class_db.linux.template_debug.x86_64.o`.

`ios_simulator` is an iOS option, but godot-cpp registers every platform's options for every build, so `ios_simulator=yes platform=linux` really does give `...x86_64.simulator.so` (observed).

### Architecture resolution

If `arch` is empty (the default), godot-cpp chooses it:

| Platform | Default `arch` |
|---|---|
| macOS, iOS | `universal` |
| Android | `arm64` |
| Web | `wasm32` |
| Everything else (Linux, Windows) | The host machine: `platform.machine().lower()`, mapped through godot-cpp's `architecture_aliases` table: `x64` and `amd64` to `x86_64`; `armv7` to `arm32`; `armv8`, `arm64v8` and `aarch64` to `arm64`; `rv`, `riscv` and `riscv64` to `rv64`; `ppcle` and `ppc` to `ppc32`; `ppc64le` to `ppc64`. A host name already in godot-cpp's `architecture_array` is used as is. Otherwise a name containing `86` (`i386`, `i686`) becomes `x86_32`, and anything else prints `Unsupported CPU architecture` and exits 1. |

Two consequences. First, an ARM Linux host defaults to `arm64`, so a plain `scons` writes `...linux.template_debug.arm64.so`, which the manifest does not list. Second, on Linux and Windows the default follows the build host, not the target: cross-compiling Windows from an ARM Linux host selects the `aarch64-w64-mingw32-` toolchain and writes `...windows.template_debug.arm64.dll` (the toolchain prefix was confirmed with `arch=arm64` on this x86_64 host; the ARM host itself was not available). On macOS only `universal`, `arm64` and `x86_64` are accepted; anything else prints `Only universal, arm64, and x86_64 are supported on macOS. Exiting.` and exits.

### Option combinations against the manifest

Names below come from `scons -n` dry runs (the `Linking Shared Library` line) on a Linux x86_64 host. The macOS rows used `OSXCROSS_ROOT=/opt/osxcross` with no toolchain installed, which is enough for a dry run. No row was built on a Mac.

| Command line | Output file name | Manifest key matched |
|---|---|---|
| `platform=linux` (also `target=template_debug`) | `libkCC_modules.linux.template_debug.x86_64.so` | `linux.debug.x86_64` |
| `platform=linux target=template_release` | `libkCC_modules.linux.template_release.x86_64.so` | `linux.release.x86_64` |
| `platform=linux arch=x64` or `arch=amd64` | `libkCC_modules.linux.template_debug.x86_64.so` | `linux.debug.x86_64` (aliases) |
| `platform=linux target=editor` | `libkCC_modules.linux.editor.x86_64.so` | none |
| `platform=linux dev_build=yes` | `libkCC_modules.linux.template_debug.dev.x86_64.so` | none |
| `platform=linux precision=double` | `libkCC_modules.linux.template_debug.double.x86_64.so` | none |
| `platform=linux threads=no` | `libkCC_modules.linux.template_debug.x86_64.nothreads.so` | none |
| `platform=linux arch=arm64` (or `aarch64`, or an ARM host with no `arch`) | `libkCC_modules.linux.template_debug.arm64.so` | none |
| `platform=linux arch=x86_32` | `libkCC_modules.linux.template_debug.x86_32.so` | none |
| `platform=linux arch=universal` | `libkCC_modules.linux.template_debug.universal.so` | none (the Linux tool has no flags for it) |
| `platform=linux ios_simulator=yes` | `libkCC_modules.linux.template_debug.x86_64.simulator.so` | none |
| `platform=linux dev_build=yes precision=double threads=no target=editor` | `libkCC_modules.linux.editor.dev.double.x86_64.nothreads.so` | none |
| `platform=linux` with any of `debug_symbols`, `optimize`, `lto`, `use_llvm`, `use_static_cpp`, `disable_exceptions`, `symbols_visibility`, `compiledb`, `verbose`, `-j` | unchanged | same as the row without them |
| `platform=windows` (with or without `use_mingw=yes`) | `libkCC_modules.windows.template_debug.x86_64.dll` | `windows.debug.x86_64` |
| `platform=windows target=template_release` | `libkCC_modules.windows.template_release.x86_64.dll` | `windows.release.x86_64` |
| `platform=windows` with `dev_build=yes`, `precision=double`, `threads=no` or `target=editor` | `.template_debug.dev.x86_64.dll`, `.template_debug.double.x86_64.dll`, `.template_debug.x86_64.nothreads.dll`, `libkCC_modules.windows.editor.x86_64.dll` | none |
| `platform=windows arch=arm64` or `arch=x86_32` | `libkCC_modules.windows.template_debug.arm64.dll`, `...x86_32.dll` | none |
| `platform=macos` | `libkCC_modules.macos.template_debug.universal.so` | `macos.debug` |
| `platform=macos target=template_release` | `libkCC_modules.macos.template_release.universal.so` | `macos.release` |
| `platform=macos arch=arm64` or `arch=x86_64` | `libkCC_modules.macos.template_debug.arm64.so`, `...x86_64.so` | none |
| `platform=macos dev_build=yes` | `libkCC_modules.macos.template_debug.dev.universal.so` | none |
| `platform=macos arch=x86_32` | no file: scons exits | none |

The manifest lists six distinct file names, each matched by one key. Seven rows above carry a key, because the `arch=x64` or `arch=amd64` alias row produces the same name as the first Linux row. Everything else is unloadable until the manifest gains a matching entry. [KI-078](../known-issues.md#ki-078) records the contract, and [BLD-04](troubleshooting.md#bld-04) covers the symptom.

The manifest's `macos.*` keys carry no arch tag. Observed: a universal macOS `.so` tracked on `origin/dev/macos-setup` (not built from this commit) is, per `file`, a Mach-O universal binary with x86_64 and arm64 slices. Inferred: a library built here with the default `arch=universal` has the same two slices (the compile and link lines carry `-arch x86_64 -arch arm64`) and so serves Intel and Apple Silicon. Neither a build on a Mac nor loading on either architecture was run.

To check a name without compiling, add `-n` and read the `Linking Shared Library` line.

## Options that matter

Run `scons -h platform=<p>` for the full list from godot-cpp. The ones relevant here:

| Option | Default | Effect on this project |
|---|---|---|
| `platform` | host | `linux`, `windows`, `macos` are the supported values here. |
| `target` | `template_debug` | `template_debug` fills the manifest's `*.debug` keys, `template_release` the `*.release` keys. godot-cpp's own comment says editor and `template_debug` binaries are interchangeable and release templates need `template_release`. `editor` adds `TOOLS_ENABLED` and a name the manifest lacks. |
| `arch` | see above | Part of the name. |
| `dev_build` | `no` | Adds `.dev`, `-O0`, `-g3`, defines `DEV_ENABLED` and omits `NDEBUG`. |
| `precision`, `threads` | `single`, `yes` | Add `.double` or `.nothreads`. |
| `debug_symbols` | off, unless given on the command line or `dev_build=yes` (then on; `debug_symbols=no` turns it off again) | See [Debug symbols](#debug-symbols-and-the-compile-database). |
| `optimize` | `speed_trace` (`-O2`) for `template_debug`, `speed` (`-O3`) for `template_release`, `none` for `dev_build` | Accepts `none`, `custom`, `debug`, `speed`, `speed_trace`, `size`. Taken only from the command line, with the target default otherwise. |
| `lto` | `none` | `auto` becomes `full` on Linux and on MinGW, `none` on macOS. `thin` needs `use_llvm=yes` on Linux and Windows. |
| `use_llvm`, `use_mingw`, `mingw_prefix` | `no`, `no`, `$MINGW_PREFIX` | Compiler selection. On a Linux host `use_mingw=yes` is redundant: MSVC is absent, so godot-cpp takes the MinGW cross branch anyway (dry run printed `x86_64-w64-mingw32-g++` with and without it). `mingw_prefix` makes the compiler `<prefix>/bin/x86_64-w64-mingw32-g++`. |
| `use_static_cpp` | effectively `yes` on Linux and Windows; no effect on macOS | The option is declared by `linux.py` and `windows.py` only, and godot-cpp's `macos.py` never reads it (the OSXCross dry-run link line has no `-static-libgcc` or `-static-libstdc++`). See [Flags](#compiler-flags-and-defines). |
| `disable_exceptions` | `yes` | Adds `-fno-exceptions`. `no` removes it. |
| `symbols_visibility` | `hidden` | `-fvisibility=hidden` on GNU-style compilers. |
| `use_hot_reload` | on unless `template_release` | Defines `HOT_RELOAD_ENABLED`; see [Reload](#reload-behaviour). |
| `compiledb`, `compiledb_file` | `no`, `compile_commands.json` | See below. |
| `macos_deployment_target`, `macos_sdk_path`, `osxcross_sdk` | `default`, empty, `darwin16` | `-mmacosx-version-min`, `-isysroot`, and the OSXCross tool prefix. `osxcross_sdk` exists only when `OSXCROSS_ROOT` is in the environment. |
| `generate_bindings`, `build_library`, `build_profile`, `custom_tools`, `gdextension_dir`, `custom_api_file` | godot-cpp defaults | Not used by this repo. `generate_bindings=yes` forces binding regeneration. |

## Compiler flags and defines

How these were determined: read from godot-cpp's `tools/godotcpp.py`, `common_compiler_flags.py`, `linux.py`, `windows.py` and `macos.py`, then confirmed by `scons -n verbose=yes platform=<p> target=<t>` in the scratch copy, which prints the real compile and link commands for `agent.cpp` and the library. Two properties were also checked on the existing binaries (below).

Linux x86_64, GCC (the differences between the two targets are the `-O` level, `-fno-gnu-unique` and the defines):

| | `template_debug` | `template_release` |
|---|---|---|
| Compile flags | `-std=c++17 -fno-exceptions -fPIC -Wwrite-strings -m64 -march=x86-64 -fvisibility=hidden -O2 -fno-gnu-unique` | same with `-O3` and without `-fno-gnu-unique` |
| Defines | `LINUX_ENABLED UNIX_ENABLED THREADS_ENABLED HOT_RELOAD_ENABLED DEBUG_ENABLED NDEBUG GDEXTENSION` | `LINUX_ENABLED UNIX_ENABLED THREADS_ENABLED NDEBUG GDEXTENSION` |
| Link flags | `-Wl,-R,'$ORIGIN' -m64 -march=x86-64 -static-libgcc -static-libstdc++ -fvisibility=hidden -s -shared` | same |
| Include paths | `godot-cpp/gdextension`, `godot-cpp/include`, `godot-cpp/gen/include`, `C.H.E.S.S/modules` | same |

Windows cross-compile with MinGW (`x86_64-w64-mingw32-g++`): the same `-std=c++17 -fno-exceptions -Wwrite-strings -fvisibility=hidden -fPIC` and `-O2` or `-O3`, defines `WINDOWS_ENABLED THREADS_ENABLED GDEXTENSION NDEBUG` (plus `HOT_RELOAD_ENABLED DEBUG_ENABLED` for `template_debug`), and link flags `-Wl,--no-undefined -static -static-libgcc -static-libstdc++ -fvisibility=hidden -s -shared`. macOS adds `-arch x86_64 -arch arm64` to compile and link, defines `MACOS_ENABLED UNIX_ENABLED`, and links with `-shared` on the OSXCross path (a native Mac build uses SCons's darwin link rules, which were not read or run here).

What these mean for module code:

- **`-fno-exceptions`** is a C++ flag from godot-cpp's `disable_exceptions` option, which defaults to `yes`. It applies to the module sources because they are compiled with godot-cpp's `env`. A `try`, `catch` or `throw` in module code does not compile ([BLD-08](troubleshooting.md#bld-08)). The modules contain none today.
- **`NDEBUG`** is defined whenever `dev_build` is off, so in both template targets `assert()` compiles to nothing. The modules contain no `assert(` and no use of `NDEBUG`, `DEBUG_ENABLED`, `DEV_ENABLED` or `HOT_RELOAD_ENABLED` (grep), so these defines only affect godot-cpp's headers and any code you add.
- **`-fvisibility=hidden`** hides every symbol that is not marked. The entry point `chess_ai_library_init` is exported through `GDE_EXPORT` in `register_types.cpp` (`nm -D` on the local `.so` lists it as `T`). A new function that Godot must call by symbol needs the same macro.
- **`use_static_cpp`** is declared twice: in `linux.py` (default `False`) and in `windows.py` (default `True`). godot-cpp registers the platforms' options in sorted platform order, so the later Windows declaration is the one in force. Observed effect: the default Linux link line contains `-static-libgcc -static-libstdc++`, and `use_static_cpp=no` removes them. Inferred cause: the Windows default replaces the Linux one. `macos.py` never reads the option, so it does nothing on macOS. The local Linux `.so` files list only `libm.so.6`, `libc.so.6` and `ld-linux-x86-64.so.2` as `NEEDED`, with `RUNPATH` `$ORIGIN`. A reader of `linux.py` alone would expect `False` and a dynamic C++ runtime; the dry-run link line and the `NEEDED` list say otherwise.
- **No `-Wall` or other warning flags** are set beyond `-Wwrite-strings`.
- The Linux link line has no `-Wl,--no-undefined`, the Windows one does. A reference to a function whose source file you removed therefore links on Linux (a plain `g++ -shared` test showed this) and fails on Windows at link time. When it fails on Linux depends on how Godot calls `dlopen`: Unknown, not checked.

## Debug symbols and the compile database

**Symbols.** godot-cpp computes `debug_symbols` as `get_cmdline_bool("debug_symbols", env.dev_build)`: it is on only if you pass `debug_symbols=yes` or `dev_build=yes`, even for `template_debug`. Without it the link line carries `-s`, which is why the local libraries are stripped (`file` reports `stripped` for both `.so` files). With `debug_symbols=yes` the compile line gains `-gdwarf-4 -g2` (`-g3` for `dev_build`) and `-s` disappears (dry run). The output name does not change, so a symbol build overwrites the stripped library under the same name. In a scratch copy with the objects built, a dry run with `debug_symbols=yes` listed all five module objects and two sampled godot-cpp objects (`src/core/memory.cpp`, `src/godot.cpp`) for recompilation, and a dry run without the option listed none. Inferred: the other godot-cpp objects behave the same, since they carry the same flags and keep the same paths, so flipping the option rebuilds the roughly thousand godot-cpp sources each time. That full rebuild was not run.

**Compile database.** `scons platform=linux target=template_debug compiledb=yes` builds as usual and also writes `compile_commands.json` at the repo root (`compiledb_file=<path>` relocates it; its parent directory must exist). `scons platform=linux compiledb=yes compiledb` runs only the alias: in a scratch copy with an empty `build_cache/` it wrote the file and `build_cache/linux/` stayed empty. The scratch file held 1027 entries: 5 module entries (with `-o build_cache/linux/<name>.os`) and 1022 godot-cpp entries (32 from `godot-cpp/src` and 990 generated sources), and each entry's `directory` is an absolute path, so the file is machine-specific. It is gitignored. The alias lists godot-cpp's generated sources by name even before they exist, so run a normal build first if your editor needs the generated headers.

## Build scripts

Neither script is reliable. Calling `scons` directly is the supported route ([getting-started.md](getting-started.md#34-the-build-scripts)). Behaviour below was read from the scripts and exercised against a stub `scons` on GNU bash 5.3. macOS's own shell was not available, so nothing here was run under it.

### build_modules.sh (Linux or WSL)

| Step | Behaviour |
|---|---|
| 1 | `CORES=$(nproc)`. `nproc` is not available on a stock Mac. |
| 2 | Prompts `Select platforms to build (press Enter for all)`: 1 Windows, 2 Linux, 3 macOS. The answer is matched by substring, so `13` selects Windows and macOS. Enter gives `123`. An answer with none of the digits selects nothing. |
| 3 | Prompts for build type: 1 Debug, 2 Release, same matching, Enter gives `12`. |
| 4 | Sets `OSXCROSS_ROOT` to `/opt/osxcross` if unset and exports it. macOS counts as available if `$OSXCROSS_ROOT/target/bin/x86_64-apple-darwin25.1-clang++` or the `arm64-apple-darwin25.1-clang++` equivalent exists. If macOS was selected and neither exists, it prints a warning and drops macOS. godot-cpp's OSXCross branch uses the `arm64-apple-<sdk>-` prefix only for `arch=arm64` and the `x86_64-apple-<sdk>-` prefix for every other arch, including the default `universal` that the script builds (dry runs with `osxcross_sdk=darwin25.1` named `x86_64-apple-darwin25.1-clang++`, and the `arm64-` one with `arch=arm64`). So the check is right when the `x86_64-` `clang++` exists. It also passes when only the `arm64-` `clang++` exists, and then the build is pointed at tools that are absent (Inferred: no OSXCross toolchain was available to run it). It never looks for the `ar`, `ranlib` or `as` that godot-cpp also takes from that prefix ([KI-054](../known-issues.md#ki-054), [BLD-06](troubleshooting.md#bld-06)). |
| 5 | Computes the artifact count. Zero prints `Error: No builds selected. Exiting.` and exits 1. Choosing only macOS without OSXCross ends here (observed, exit 1). |
| 6 | Runs scons sequentially, in this order, with `-j"${CORES}"`. Windows: `platform=windows target=template_debug use_mingw=yes`, then `template_release`. Linux: `platform=linux target=template_debug`, then `template_release`. macOS: `platform=macos target=template_debug osxcross_sdk=darwin25.1`, then `template_release`. After each, a non-zero status prints `!! Error during <platform> <type> build` and exits 1, leaving artifacts from earlier steps in place. |
| 7 | Prints `Build Complete!`, then lists directories only. The macOS line says `macOS binaries (.dylib) compiled`, but `SConstruct` forces `.so` and the manifest lists `.so` ([KI-054](../known-issues.md#ki-054)). |

Other behaviour. The script never changes directory, so it runs scons in the caller's working directory: it must be started from the repo root (confirmed: the stub printed the caller's directory; elsewhere scons reports `No SConstruct file found`, [BLD-02](troubleshooting.md#bld-02)). It checks neither that scons, MinGW nor `godot-cpp/` exist; the failure comes from scons or the compiler. It is interactive only, though piped stdin works and empty answers mean everything. It passes `-j` with all cores, which overrides godot-cpp's cores-minus-one default. The README sends macOS users to this script anyway ([KI-054](../known-issues.md#ki-054)). Symptoms and fixes for the common failures: [BLD-06](troubleshooting.md#bld-06) (macOS dropped, "No builds selected"), [BLD-02](troubleshooting.md#bld-02) (wrong directory).

### build_modules_macos.sh (native Mac)

| Step | Behaviour |
|---|---|
| 1 | `set -e`; changes to the script's own directory, so it can be started from anywhere; `CORES=$(sysctl -n hw.ncpu)`. |
| 2 | Preflight: `scons` on `PATH`, `xcode-select -p` succeeds, and a `godot-cpp` directory exists (a symlink to a directory passes). Each failure prints an `Error:` line and exits 1. |
| 3 | Prompts for build type (1 Debug, 2 Release, Enter for both). |
| 4 | Counts builds. Under `set -e` the counting aborts the script for every valid answer, so nothing is built and nothing is printed ([KI-008](../known-issues.md#ki-008), [BLD-05](troubleshooting.md#bld-05); reproduced on GNU bash 5.3 only). |
| 5 | If it ever ran: `scons platform=macos target=template_debug -j"${CORES}"` and the `template_release` equivalent, then `ls -1 C.H.E.S.S/bin/libkCC_modules.macos.*`. The default `arch=universal` compiles both `x86_64` and `arm64` slices. |

Proposed: until the counters are fixed, on a Mac run the two `scons platform=macos ...` lines from step 5 directly from the repo root. [KI-008](../known-issues.md#ki-008) lists the fix, and [BLD-05](troubleshooting.md#bld-05) has the symptom.

## Manifest

`C.H.E.S.S/bin/gdexample.gdextension` is a Godot ConfigFile. The file name is still the engine template's, and its `.uid` sidecar travels with it ([KI-079](../known-issues.md#ki-079)). The `bin/` directory is mostly gitignored, with exceptions for `*.gdextension` and `*.gdextension.uid`.

```ini
[configuration]

entry_symbol = "chess_ai_library_init"
compatibility_minimum = "4.5"

[libraries]

windows.debug.x86_64 = "res://bin/libkCC_modules.windows.template_debug.x86_64.dll"
windows.release.x86_64 = "res://bin/libkCC_modules.windows.template_release.x86_64.dll"
linux.debug.x86_64 = "res://bin/libkCC_modules.linux.template_debug.x86_64.so"
linux.release.x86_64 = "res://bin/libkCC_modules.linux.template_release.x86_64.so"
macos.debug = "res://bin/libkCC_modules.macos.template_debug.universal.so"
macos.release = "res://bin/libkCC_modules.macos.template_release.universal.so"
```

| Key | Meaning |
|---|---|
| `entry_symbol` | The exported C function Godot calls. It must match the function in `register_types.cpp`, which registers `Board`, `NeuralNet` and `Agent`. The 4.7.2 binary contains the error `GDExtension configuration file must contain a "configuration/entry_symbol" key`. |
| `compatibility_minimum` | Required (the 4.7.2 binary contains the matching `must contain a "configuration/compatibility_minimum" key` error). An engine older than this value refuses to load the library (probed with `"4.9"` on 4.7.2, below). The value is `4.5`, the same as the godot-cpp clone's branch. Proposed: keep it equal to the clone's API version. |
| `[libraries]` keys | Dot-separated Godot feature tags. A key matches if every tag is a feature of the running engine; the key with the most matching tags wins. The value is a `res://` path. |
| Optional, unused here | `compatibility_maximum` and `autodetect_library_prefix` (both names are present in the 4.7.2 binary) and `reloadable` (see [Reload](#reload-behaviour)). |

Feature tags seen by the 4.7.2 editor binary used for the probes: `debug` true, `release` false, `editor` true, `x86_64` true (`OS.has_feature`). So the editor and `godot --path` look up the `linux.debug.x86_64` entry, and a library built with `target=template_release` is not used there. Export is the other side of this: the 4.7.2 `--export-release` probes recorded in [release-and-ci.md](release-and-ci.md#native-libraries-at-export-time) looked for the `template_release` library only. The feature tags of an exported game's own run were not probed.

### What happens on a mismatch

Probed on 2026-11-27 with Godot 4.7.2 (headless, `--script`) against a scratch copy of the project that had the prebuilt Linux libraries. Each case was undone before the next, and a final run loaded normally.

| Change | Godot output | Result |
|---|---|---|
| None | nothing | `ClassDB.class_exists` is true for `Board`, `Agent`, `NeuralNet` |
| File for the matched key is missing (for example a `dev_build` file under another name) | `Can't open dynamic library, file not found: '<absolute path>'`, then `GDExtension dynamic library not found: 'res://bin/gdexample.gdextension'`, then `Error loading extension: 'res://bin/gdexample.gdextension'` | the three classes are absent |
| No key matches (the `linux.debug.x86_64` line removed, `linux.release.x86_64` still present) | `No GDExtension library found for current OS and architecture (linux.x86_64) in configuration file: res://bin/gdexample.gdextension`, then the same two lines | classes absent |
| A different platform's binary under the right name (the `.dll` copied over the `.so`) | `Can't open dynamic library: <path>. Error: <path>: invalid ELF header.`, then `Can't open GDExtension dynamic library`, then `Error loading extension` | classes absent |
| `compatibility_minimum` above the engine (`"4.9"` on 4.7.2) | `GDExtension only compatible with Godot version 4.9.0 or later: res://bin/gdexample.gdextension, but your Godot version is 4.7.2`, then the two follow-up lines | classes absent |
| A broader key (`linux.x86_64`) added while the debug file is missing | the error names the debug file, not the broader key's file | the most specific key wins and there is no fallback |
| `C.H.E.S.S/.godot/` absent (a fresh clone that was never imported) | no message at all | classes absent; after `godot --headless --path C.H.E.S.S --editor --quit` the import writes `.godot/extension_list.cfg` listing `res://bin/gdexample.gdextension` and the classes load |

A failed load is not fatal to the engine. GDScript files that name `Board`, `Agent` or `NeuralNet` as types then fail to parse ([LOD-02](troubleshooting.md#lod-02)); the other rows of the [troubleshooting](troubleshooting.md#find-a-row-by-message) table map messages to causes. A library that loads but is older than the sources loads without complaint: nothing in the repo compares a binary with the source it came from. A stale build shows up as `Invalid call. Nonexistent function` when a newly bound method is called ([RUN-01](troubleshooting.md#run-01)).

## Reload behaviour

The manifest has no `reloadable = true`, so the editor does not hot-reload the library. Godot 4.7.2's binary contains the message `This GDExtension is not marked as 'reloadable' or doesn't support reloading`, and the key is an optional `[configuration]` entry that is off by default. Rebuilding therefore needs a restart of the editor or game ([LOD-06](troubleshooting.md#lod-06)). Inferred: a game started with `godot --path` has no reload trigger either, since reload is an editor feature.

The default `template_debug` build is already compiled for reload: `HOT_RELOAD_ENABLED` is defined on every platform and, on Linux with GCC, `-fno-gnu-unique` is added (godot-cpp's comment: required for extensions to truly unload). Only `linux.py` adds that flag: the Windows MinGW and macOS OSXCross `template_debug` dry-run compile lines define `HOT_RELOAD_ENABLED` and have no `-fno-gnu-unique`. `template_release` has neither on any platform. Turning reload on would also need module-side care, because the transposition table is allocated once and never freed ([KI-072](../known-issues.md#ki-072)). Proposed: close the editor and any running game before rebuilding, since rebuilding replaces the file Godot has loaded; the effect of overwriting a loaded library was not tested here, and on Windows an open DLL is normally locked.

## Binary compatibility

| Platform | Observed on the local binaries (`C.H.E.S.S/bin/`, file times 2026-11-10) | Consequence |
|---|---|---|
| Linux x86_64 | `file`: stripped ELF shared object. `NEEDED`: `libm.so.6`, `libc.so.6`, `ld-linux-x86-64.so.2`. The highest versioned symbols are `fmodf` and `__isoc23_strtoul` at `GLIBC_2.38`, `arc4random` at `GLIBC_2.36` and `_dl_find_object` at `GLIBC_2.35`, identical in the debug and release files. Built with GCC 15.3.1 (Red Hat). | The glibc floor is set by the build host. Inferred: a host whose glibc is older than 2.38 cannot load these files, because the dynamic loader refuses a binary that needs a newer symbol version; no such host was available, and [LOD-03](troubleshooting.md#lod-03) reproduced the message only on a scratch binary with `GLIBC_2.38` rewritten to `GLIBC_2.99` ([KI-053](../known-issues.md#ki-053)). C++ runtime is static, so no `libstdc++` dependency. |
| Windows x86_64 | The only imported DLLs are `KERNEL32.dll` and `msvcrt.dll`. | Inferred: the C++ runtime is linked statically (the link line has `-static -static-libgcc -static-libstdc++`), so no MinGW runtime DLL is needed next to the file. Loading on a Windows host was not tested. |
| macOS | No macOS library exists locally. The manifest names universal `.so` files. | Not built or loaded in this audit. The exporter copies a `.so` into the app's `Contents/Frameworks` and never signs it individually ([KI-051](../known-issues.md#ki-051)). |

Godot version. The libraries are built against godot-cpp 4.5 and the manifest says `compatibility_minimum = "4.5"`. The prebuilt Linux library loaded in Godot 4.7.2 (all probes above). Loading in 4.5 or 4.6 was not run. CI exports with 4.5 while the project file was last saved by 4.7 ([KI-050](../known-issues.md#ki-050)). A godot-cpp clone newer than the running engine makes the library refuse to start ([BLD-03](troubleshooting.md#bld-03)). Proposed: do not move the clone off `4.5` without moving the manifest and CI together.

Architectures. Only x86_64 (Linux, Windows) and universal (macOS) are in the manifest. Proposed, not tested: to support `arm64`, build it (`arch=arm64`) and add matching manifest keys such as `linux.debug.arm64`. No ARM binary was built or loaded here.

## Generated and ignored artefacts

This table is the detailed list; [getting-started.md](getting-started.md#31-linux) carries the short version.

| Path | Written by | Git |
|---|---|---|
| `godot-cpp/` (the clone) | `git clone -b 4.5`; a symlink to the main checkout's clone in this worktree | ignored (`/godot-cpp`) |
| `godot-cpp/gen/` (generated bindings, and godot-cpp's `.o` files beside them) | scons, from `extension_api.json` | inside the ignored clone |
| `godot-cpp/<src subdirs>/*.<suffix>.o` | scons | inside the ignored clone (`*.o` is also ignored) |
| `godot-cpp/bin/libgodot-cpp<suffix>.a` | scons | inside the ignored clone |
| `build_cache/<platform>/*.os` | scons (module objects) | ignored |
| `C.H.E.S.S/bin/libkCC_modules*` | scons | ignored (`C.H.E.S.S/bin/*`, except `*.gdextension` and `*.gdextension.uid`) |
| `.sconsign.dblite` (repo root) | scons, even for `-n` | ignored |
| `compile_commands.json` (repo root) | `compiledb=yes` | ignored |
| `C.H.E.S.S/.godot/` | the Godot import, not scons | ignored (`C.H.E.S.S/.gitignore`) |

Observed sizes in the shared clone with four platform and target combinations built: `godot-cpp/gen` 291 MB and `godot-cpp/bin` 293 MB. The local `C.H.E.S.S/bin/` holds Linux and Windows debug and release libraries only.

### Cleaning and rebuilding

`scons -c` is broader than it looks. In a scratch copy, `scons -c platform=linux target=template_debug` removed the debug library, the debug static library, the debug godot-cpp objects, the shared module objects (`build_cache/linux/*.os`, which the release target uses too), and all generated binding sources and headers under `godot-cpp/gen/` (990 `.cpp`, 1010 `.hpp` and 2 `.inc` files, none left; `gen/include` no longer existed), which every target shares. The release and Windows objects and libraries stayed, but their generated sources were gone, so the next build of any target has to regenerate the bindings: a dry run for `target=template_release` after the clean listed `Generating godot-cpp/gen/...` and planned to compile the 990 generated sources. In this worktree that directory belongs to the shared clone.

Proposed: to force a clean module rebuild, delete `build_cache/` and the `C.H.E.S.S/bin/libkCC_modules.*` file you want to replace, and leave `godot-cpp/` alone. To force a rebuild of one translation unit, delete its `build_cache/<platform>/<name>.os`.

Inferred, not tested: concurrent builds from two worktrees write the same files in the shared `godot-cpp/gen` and `godot-cpp/bin`, so run them one at a time. Each worktree has its own `.sconsign.dblite`, `build_cache/` and `C.H.E.S.S/bin/`.

## How CI relates

`.github/workflows/deploy.yml` (triggered by a push that touches `C.H.E.S.S/CHANGELOGS.md`) checks out the repo, downloads Godot 4.5, runs a headless import, exports the `windows`, `linux` and `macos` presets with `firebelley/godot-export`, then publishes. It has no step that installs SCons, clones godot-cpp, runs `scons`, or fetches prebuilt libraries. Because `/godot-cpp` and `C.H.E.S.S/bin/*` are gitignored, the runner's checkout has the manifest and none of the six libraries it names, on trees that do not track them (`main`, `fix/we're-back`). `origin/dev/macos-setup` does track all six libraries and carries its own copy of `deploy.yml` ([release-and-ci.md](release-and-ci.md#branches-that-track-the-libraries)). Predicted, not observed: per [KI-009](../known-issues.md#ki-009) (a static trace of Godot 4.5 and godot-export sources, not run in CI; [release-and-ci.md](release-and-ci.md#predicted-outcome-per-leg) adds a local 4.7.2 export probe), the export is expected to fail at the first preset on a tree without the libraries. `discord-commits.yml` only posts notifications. Nothing compiles C++ or runs a check on pull requests ([KI-079](../known-issues.md#ki-079)).

[release-and-ci.md](release-and-ci.md) owns the workflow and the safe release procedure. For this page the point is the contract: a release export packs only the matching release library (probed on 4.7.2, see [Native libraries at export time](release-and-ci.md#native-libraries-at-export-time)), so a future CI build needs the three release names (`libkCC_modules.linux.template_release.x86_64.so`, `libkCC_modules.windows.template_release.x86_64.dll`, `libkCC_modules.macos.template_release.universal.so`) in `C.H.E.S.S/bin/` before the export step runs, built from a godot-cpp clone on `4.5`. The debug entries are not consumed by a release export; they matter for the editor and `godot --path`. Proposed: build Linux in an older-glibc container ([KI-053](../known-issues.md#ki-053)) and record the minimum glibc.

## Not verified

- No full build was run for this page. The binaries in `C.H.E.S.S/bin/` were inspected, not rebuilt, and nothing was built inside the repo. Partial scratch builds covered the five module objects, two godot-cpp objects, and the compile-database alias; `scons -c` was run only in a scratch copy of the godot-cpp clone.
- Native Windows (MSVC or MinGW on a Windows host) and native macOS builds, the OSXCross link step, and any macOS binary: no such host or toolchain was available.
- ARM hosts: the default `arch` was derived from godot-cpp's source, not observed.
- MSVC object naming; behaviour on case-insensitive file systems; the effect of toggling `debug_symbols` on godot-cpp objects beyond the two sampled ones.
- Godot's `dlopen` flags, and loading the libraries in Godot 4.5 or 4.6.

## Adding or removing a source file

Adding:

1. Put the `.cpp` (and its `.h`) directly in `C.H.E.S.S/modules/`. The extension must be lowercase `.cpp`. Do not edit `SConstruct`: the glob finds it on the next run. Files in subfolders are skipped ([BLD-09](troubleshooting.md#bld-09)).
2. Include project headers by bare name. Files in the same folder resolve through the quoted-include lookup, and the folder is also on the include path.
3. If the file defines a class that GDScript uses, include its header in `register_types.cpp` and add a `ClassDB::register_class<T>()` call in `initialize_chess_ai_module`, after its base class. A new exported C function needs `GDE_EXPORT` because of `-fvisibility=hidden`. [conventions.md](conventions.md#52-add-a-cpp-file) lists the code-side checklist.
4. Check that it will be linked: `scons -n verbose=yes platform=linux 2>&1 | grep libkCC_modules` should list `build_cache/linux/<name>.os`.
5. Rebuild every target you run or ship (each platform and each of debug and release); then restart Godot. Switching target recompiles the module files, as described under [Source discovery](#source-discovery).
6. Keep the output name unchanged. A new file never changes it.

Removing:

1. Delete the `.cpp` and `.h`, then delete every reference to them: includes, `register_class` calls, and callers in other files.
2. Rebuild. The object drops out of the link line (observed). The stale `build_cache/<platform>/<name>.os` stays on disk but is not linked; delete it for tidiness.
3. Beware dangling references. On Windows `-Wl,--no-undefined` fails the link. On Linux the link succeeds even if a definition is gone, so grep for the removed symbols and run the check in [testing-and-validation.md](testing-and-validation.md) after the rebuild.
4. If the removed file registered a class, remove its `register_class` call and every GDScript use of the class before restarting Godot.
