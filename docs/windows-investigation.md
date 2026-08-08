# KOReader Windows Build Investigation

Notes from reproducing and diagnosing the dead `TARGET=win32` build path,
ahead of submitting fixes upstream to `koreader/koreader` and
`koreader/koreader-base`.

Environment used for this investigation: Ubuntu 24.04 (container), GCC
13.2.0, `gcc-mingw-w64-x86-64` / `g++-mingw-w64-x86-64` (CHOST
`x86_64-w64-mingw32`), CMake 3.28, Ninja 1.11.1, Meson 1.3.2, NASM,
autoconf/automake/libtool, GNU Make 4.3.

## Repository structure
KOReader is split across two repos, which matters a lot for anyone trying to build it from a plain "Download ZIP":
- **`koreader/koreader`** this is i guess Lua frontend (`frontend/`), plugins, resources,
  per-platform packaging rules (`make/*.mk`), and `platform/<name>/` install
  assets (icons, launcher scripts, `.desktop` files, and — for win32 — a bare
  `platform/win32/` directory containing four MinGW runtime DLLs:
  `SDL2.dll`, `libwinpthread-1.dll`, `libgcc_s_sjlj-1.dll`,
  `libstdc++-6.dll`).
- **`koreader/koreader-base`** this is the actual C/C++ build engine: CMake
  project, ~30 thirdparty C libraries (LuaJIT, MuPDF/djvulibre, zlib,
  brotli, SDL2, etc.), and all cross-compile `CHOST`/`TARGET` logic in
  `Makefile.defs`.
- `koreader-base` is wired in as a **git submodule** at `base/`. GitHub's
  "Download ZIP" button does **not** include submodule content, so a zip
  download has an empty `base/` directory and cannot build anything. A full
  clone will require
  
  git clone --recurse-submodules https://github.com/koreader/koreader.git
  
- Build orchestration for humans goes through `./kodev` (a bash wrapper),
  which shells out to `make TARGET=<name>` in the top-level `Makefile`,
  which in turn recurses into `base/Makefile` / CMake for the native
  dependency build.

## Build pipeline
High-level flow for any target (`kindle`, `kobo`, `android-*`, `linux`,
`macos`, `win32`, ...):
1. `./kodev build <target>` this thing validates the target name and (for some
   targets) the host OS, then calls `make TARGET=<target>`.
2. Top-level `Makefile` sets `MACHINE`/`CHOST`/install paths and recurses
   into `base/Makefile`.
3. `base/Makefile` invokes CMake (`base/cmake/CMakeLists.txt`), which
   configures and builds every thirdparty dependency as an
   `external_project` (via `koreader_thirdparty_common.cmake` helpers),
   then builds LuaJIT and the native `ffi`/`cre` glue code.
4. Back in the top-level `Makefile`, an `update`/release rule
   (`make/<target>.mk`) assembles the final install tree thats Lua frontend,
   fonts, resources, and platform-specific launcher/runtime assets — for
   win32 this is the `ifdef WIN32` block that symlinks the four DLLs from
   `platform/win32/` into the install dir.
The `win32` target already has real, non-trivial plumbing in
`base/Makefile.defs`:
makefile
else ifeq ($(TARGET), win32)
    CHOST?=x86_64-w64-mingw32
    WIN32=1
    SDL=builtin

This is a genuine mingw-w64 cross-compile target (build *from* Linux,
targeting Windows), It is obviously not a native Windows only build.

As Someone who works extensively on windows I went further deep- 

## Dependencies
Toolchain needed to attempt `TARGET=win32` from a Linux host  (Ubuntu
package names):
- `gcc-mingw-w64-x86-64`, `g++-mingw-w64-x86-64` (provides
  `x86_64-w64-mingw32-{gcc,g++,ld,objcopy,windres}`)
- `cmake`, `ninja-build`
- `meson` 
- `nasm` 
- `autoconf`, `automake`, `libtool`
- `pkg-config`
- `git` 
This list was derived empirically by running the build and installing
packages as each "command not found" error appeared ; it is not yet
cross-checked against `.ci/` or documented anywhere in-repo for win32
specifically (that documentation gap is itself worth fixing for a user in windows ).

## Historical issues I Noticed while reading the repo 
Timeline reconstructed from `koreader/koreader` issues/discussions and
`git blame`:
- **2014**  [`koreader#920`](https://github.com/koreader/koreader/issues/920):
  a contributor got a mingw-w64 cross-compiled build running under
  Windows XP in VirtualBox and said a PR would follow but he/she never merged as a
  maintained target.
- **2019** [`koreader#4512`](https://github.com/koreader/koreader/issues/4512):
  `./kodev build win32` on Kubuntu 18.10 fails at CMake's very first
  compiler sanity check (`Check for working C compiler: ... broken`),
  the root caused in the log to a `libjpeg-turbo` cross compile failure.
  It Closed **`wontfix`** with the label "PR are welcomed" i.e. maintainers
  acknowledged the target was broken and open to a fix, but sadly nobody
  followed up
- **2021**  [`koreader#7653`](https://github.com/koreader/koreader/issues/7653):
  feature request for Windows support, effectively unaware that the `win32`
  target already existed in the codebase
- **~2023–2024** — [`koreader#11378`](https://github.com/koreader/koreader/discussions/11378)
  (discussion): a user tries to get `TARGET=win32` working via
  MSYS2/MINGW64 and cannot get past the LuaJIT build. Maintainer response:
  *"There's no such thing as a Windows build."*
- **2024-08-11** commit `f586613f9` ("kodev: rewrite most of it"): a
  large, otherwise-unrelated refactor of `kodev` that factored out target
  setup into a generic `is_system()` gate. Before this commit,
  `kodev build win32` simply ran `make TARGET=win32` on any host. After
  it, `win32` was grouped with `macos` under `is_system Windows`, which
  requires `$OSTYPE` to be `cygwin` or `msys` — i.e. it now refuses to
  even attempt a cross-build from Linux, contradicting the cross-compile
  design (`CHOST=x86_64-w64-mingw32`) still present in
  `koreader-base/Makefile.defs`. Nothing in the commit message suggests
  this was intentional for win32; it reads as incidental fallout from
  generalizing target setup for the whole target list.

Net effect finally was two independent, uncoordinated regressions (an unfixed 2019
thirdparty cross-compile bug, and an unrelated 2024 tooling gate) layered
on top of each other, with no CI coverage to catch either. Nobody
deliberately killed Windows support; it simply had zero test coverage and
rotted from both ends.

## Current failure is- 

Reproduced fresh on 2026-08-03 with the toolchain listed above, bypassing
the `kodev` OS gate by calling `make TARGET=win32` directly.

**Failure 1 — confirmed root cause of the 2019 report, still present**

```
-- Check for working C compiler: /usr/bin/x86_64-w64-mingw32-gcc - broken
...
/usr/bin/x86_64-w64-mingw32-ld: unrecognized option '--disable-new-dtags'
```

The Cause for this is because `base/Makefile.defs` (~line 646) applies `origin.ldflags`
(`--disable-new-dtags -rpath $ORIGIN -rpath $ORIGIN/libs`) and
`-Wl,-z,noexecstack` inside an `ifndef DARWIN` / `ifndef ANDROID` block
with **no `ifndef WIN32` guard**. Both flags are ELF-only concepts
(`DT_RPATH`/dynamic tags and `PT_GNU_STACK` don't exist in the PE/COFF
format mingw-w64 targets), so `x86_64-w64-mingw32-ld` rejects them
outright, and CMake's compiler sanity check fails before configuration
even begins matching the exact symptom in `koreader#4512` from 2019.

**Fix applied and verified locally in my device :** added `ifndef WIN32` around both
flag blocks. After the patch, CMake's compiler check passes
(`Check for working C compiler: ... - skipped`), and the build proceeds
to actually compile and link real PE objects — `brotli` (all three
libraries) and `zlib` both built successfully.

**Failure 2 — new, found immediately after fixing Failure 1:**

```
+ x86_64-w64-mingw32-objcopy --only-keep-debug .../staging/lib/libz-1.dll ...
x86_64-w64-mingw32-objcopy: '.../staging/lib/libz-1.dll': No such file
```

Cause maybe because `base/thirdparty/zlib/CMakeLists.txt` calls
`append_shared_lib_install_commands(INSTALL_CMD z VERSION 1)`, which
assumes the mingw build produces a versioned DLL named `libz-1.dll`. The
pinned zlib release (1.3.2) actually produces an unversioned `libz.dll`
(confirmed: only `libz.dll`, `libz.dll.a`, and `libzs.a` exist in the
staging output — no `-1` suffix anywhere). The debug-symbol-splitting step
in `koreader_thirdparty_common.cmake` then fails looking for a file that
doesn't exist.
## Hypothesis from my side - 

- Failure 1 is a straightforward, low-risk, single-file fix that the ELF-only
  linker flag block just needs the same `WIN32` exclusion that `DARWIN`
  and `ANDROID` already have. This is almost certainly the correct and
  complete fix for that specific error — verified by successful
  recompilation, not just by inspection.
- Failure 2 suggests a broader pattern `append_shared_lib_install_commands`
  and similar helpers in `koreader_thirdparty_common.cmake` likely encode
  DLL-naming assumptions (`lib<name>-<soversion>.dll`) that may not match
  every thirdparty package's actual CMake/Meson/autotools install output on
  every pinned version, and probably nobody has verified this per-package
  for win32 since the target predates several of the current pinned
  dependency versions. Each of the ~30 thirdparty packages is a candidate
  for a similar, independent small drift bug (wrong DLL name, missing
  Windows-specific `#ifdef`, POSIX-only header assumption, etc.) rather
  than one shared root cause — this needs to be worked through
  package-by-package rather than assumed fixed after one or two patches.
- The `kodev` `is_system` gate (2024 regression) is a separate, easy fix
  once the underlying cross-compile is known to work again: `win32` needs
  to be moved out of the native-build branch and treated like the other
  cross-compile device targets.

## Next steps

1. Work through the remaining thirdparty packages one at a time inside a
   pinned, reproducible container (Ubuntu 24.04 + the exact toolchain
   versions listed under **Dependencies**), fixing DLL-naming and
   Windows-specific build assumptions as they surface, and keeping a
   running log of which packages needed a patch and why.
2. Once `base/Makefile.defs` builds clean end-to-end for `TARGET=win32`,
   fix the `kodev` `is_system()` gate so `kodev build win32` works from a
   Linux host again (matching pre-2024-rewrite behavior) rather than
   requiring MSYS2/Cygwin.
3. Wire a real `make/windows.mk` release rule (there currently is none 
   only the DLL-install stanza in the top-level `Makefile`) to produce a
   packaged, portable `.zip` the way `linux.mk`/`macos.mk` do for their
   platforms.
4. Add a GitHub Actions job building `TARGET=win32` on every push, so this
   can't silently bit-rot a third time.
5. Split the work into upstream-sized PRs rather than one giant PR:
   - PR 1: the `origin.ldflags`/`noexecstack` `WIN32` guard fix
     (`koreader-base`), referencing `koreader#4512`.
   - PR 2 (or a running series): per-package thirdparty fixes as they're
     found.
   - PR 3: `kodev` gate fix (`koreader`).
   - PR 4: `make/windows.mk` release packaging + CI job.
   - Optional PR 5: Dockerfile / dev-container for reproducible win32
     builds, referenced from `README.md`/`kodev` help text.
