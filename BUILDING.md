<!-- Building instructions of the CDAF repository. ASCII art taken from Building.txt. -->

# Building CDAF

```text
Compact Distributed Architecture Framework (CDAF)
          _____                    _____                    _____                    _____
         /\    \                  /\    \                  /\    \                  /\    \
        /::\    \                /::\    \                /::\    \                /::\    \
       /::::\    \              /::::\    \              /::::\    \              /::::\    \
      /::::::\    \            /::::::\    \            /::::::\    \            /::::::\    \
     /:::/\:::\    \          /:::/\:::\    \          /:::/\:::\    \          /:::/\:::\    \
    /:::/  \:::\    \        /:::/  \:::\    \        /:::/__\:::\    \        /:::/__\:::\    \
   /:::/    \:::\    \      /:::/    \:::\    \      /::::\   \:::\    \      /::::\   \:::\    \
  /:::/    / \:::\    \    /:::/    / \:::\    \    /::::::\   \:::\    \    /::::::\   \:::\    \
 /:::/    /   \:::\    \  /:::/    /   \:::\ ___\  /:::/\:::\   \:::\    \  /:::/\:::\   \:::\    \
/:::/____/     \:::\____\/:::/____/     \:::|    |/:::/  \:::\   \:::\____\/:::/  \:::\   \:::\____\
\:::\    \      \::/    /\:::\    \     /:::|____|\::/    \:::\  /:::/    /\::/    \:::\   \::/    /
 \:::\    \      \/____/  \:::\    \   /:::/    /  \/____/ \:::\/:::/    /  \/____/ \:::\   \/____/
  \:::\    \               \:::\    \ /:::/    /            \::::::/    /            \:::\    \
   \:::\    \               \:::\    /:::/    /              \::::/    /              \:::\____\
    \:::\    \               \:::\  /:::/    /               /:::/    /                \::/    /
     \:::\    \               \:::\/:::/    /               /:::/    /                  \/____/
      \:::\    \               \::::::/    /               /:::/    /
       \:::\____\               \::::/    /               /:::/    /
        \::/    /                \::/____/                \::/    /
         \/____/                  ~~                       \/____/
```

This document describes how to build the six CDAF language bindings (C++, C#, Java, Python,
Ruby and MATLAB) against **ZeroC Ice 3.8.x** on Linux, macOS and Windows (Ruby: Linux and macOS;
MATLAB: tested on Linux only). For an overview of the
framework itself, see [CDAF_README.md](CDAF_README.md).

## Contents

- [Supported platforms](#supported-platforms)
- [Prerequisites](#prerequisites)
- [Environment](#environment)
- [Linux and macOS](#linux-and-macos)
  - [C++](#c-linux-and-macos) · [C#](#c-linux-and-macos-1) · [Java](#java-linux-and-macos) · [Python](#python-linux-and-macos) · [Ruby](#ruby-linux-and-macos) · [MATLAB](#matlab-linux)
- [Windows](#windows)
  - [C++](#c-windows) · [C#](#c-windows-1) · [Java](#java-windows) · [Python](#python-windows)
- [Build outputs at a glance](#build-outputs-at-a-glance)
- [Building the documentation](#building-the-documentation)

---

## Supported platforms

| Binding | Linux and macOS | Windows |
|---------|-----------------|---------|
| **C++** | Ice 3.8.x, C++11 mapping (`cpp11`); CMake ≥ 3.20 (or GNU make via MPC-generated makefiles) | Ice 3.8.x, C++11 mapping; CMake ≥ 3.20 with Visual Studio 2019 or 2022 (or MPC) |
| **C#** | Ice 3.8.x; .NET 8 SDK (`dotnet`) | Ice 3.8.x; .NET 8 SDK or Visual Studio 2019/2022 |
| **Java** | Ice 3.8.x; JDK 17 and Gradle (wrapper included) | Ice 3.8.x; JDK 17 and Gradle (wrapper included) |
| **Python** | Ice 3.8.x; Python 3.10 or later | Ice 3.8.x; Python 3.10 or later |
| **Ruby** (client side only) | Ice 3.8.x (Ice for Ruby); Ruby 3.0 or later and `rake` | not supported (ZeroC provides Ice for Ruby for Linux and macOS only) |
| **MATLAB** (client side only) | Linux: MATLAB R2025b with the Ice for MATLAB 3.8 toolbox built for it; macOS not tested | not tested (the launcher `matlab/bin/cdaf_matlab` is a bash script) |

**Platform support and testing.** CDAF is developed, built and tested on Linux, in the CDAF
Docker containers. The CDAF image (`ndi/ansible/Dockerfile`) contains ZeroC Ice, the compilers
and SDKs of every binding, the third-party libraries and the tools to build, debug and run CDAF
applications, so Docker is the only requirement on the host. On Windows and macOS, the
recommended way is to run the same Linux containers with Docker Desktop: they give the same
environment as on Linux. The sources are portable, and the build files and instructions include
Windows and macOS variants (CMake presets for Visual Studio, the .NET solution, the Gradle
wrapper, the Python package), so CDAF can be built, installed and run natively on these
platforms as well. Native builds on Windows and macOS, however, have been tested little or not at
all, and CDAF does not describe how to set up a native development environment there: ZeroC Ice,
the compilers, the third-party libraries and the build and debug tools have to be installed and
configured by hand.

## Prerequisites

| Component | Needed for | Notes |
|-----------|------------|-------|
| ZeroC Ice 3.8.x | all bindings | Installed in `ICE_HOME` (Slice compilers, C++ libraries, C# assemblies). Python can use the `zeroc-ice` package instead; Java takes the Ice jars and `slice2java` from Maven Central. |
| CMake ≥ 3.20 | C++ | The C++ build (`cpp/CMakeLists.txt`); the presets in `cpp/CMakePresets.json` need CMake ≥ 3.21. |
| Perl | C++ (MPC build) | Runs MPC (`ndi/mpc/mwc.pl`), which generates the makefiles / Visual Studio projects of the MPC build, kept next to CMake for now. |
| GCC or Clang / Visual Studio 2019 or 2022 | C++ | C++20-capable compiler. |
| Boost, Redis client (`redis-cpp`), infoware, ACL | C++ | Third-party libraries used by the framework and examples. |
| Google Test 1.18 | C++ unit tests | Installed in `GOOGLE_TEST_HOME` (shared libraries `libgtest`, `libgmock`); only `cpp/tst/UT` needs it. |
| .NET 8 SDK | C# | NLog 5.5.1 and CommandLineParser 2.9.1 come from NuGet (`csharp/common.props`), so the first build needs access to nuget.org (or a NuGet mirror). |
| JDK 17 | Java | The Gradle wrapper (Gradle 9.1) downloads Gradle on first use. |
| Python ≥ 3.10, PyPA `build` and `hatchling` | Python | Runtime dependencies are listed in `python/pyproject.toml`. The CDAF image has the build tools; PyArmor is needed only for the encrypted wheel. |
| Ruby ≥ 3.0, `rake`, `minitest` | Ruby | `rake` and `minitest` come with Ruby (Debian/Ubuntu: `ruby-full`). Ice for Ruby is built with Ice (`$ICE_HOME/ruby`); there is no `zeroc-ice` gem dependency. A Ruby application configured with `--Ice.ProgramName=<yaml>@<server id>` also needs the Python binding (it runs `CDAF_SingleConfig.py`). |
| MATLAB R2025b, Ice for MATLAB 3.8.3 toolbox | MATLAB | The toolbox (`ice-3.8.3.0-R2025b-linux.mltbx`) contains `slice2matlab` and the Ice Slice files; install it through Add-Ons, or use the MATLAB image, which has it. Java must be enabled in MATLAB (the default). Like Ruby, `--Ice.ProgramName=<yaml>@<server id>` needs Python with the CDAF sources' packages (zeroc-ice, PyYAML, jsonpickle, redis, psutil). |

## Environment

The build scripts and generated makefiles rely on these variables:

| Variable | Linux example | Purpose |
|----------|---------------|---------|
| `CDAF_HOME` | `~/SW/CDAFREPO` | Root of this repository |
| `ICE_HOME` | `/opt/ndi/ice/Ice-3.8.3` | Ice installation |
| `MPC_ROOT` | `$CDAF_HOME/ndi/mpc` | Makefile, Project and Workspace Creator (MPC) |
| `CDAF_CPP_BUILD_SCRIPTS_HOME` | `$CDAF_CPP_HOME/bld/run/lnx` (Windows: `%CDAF_CPP_HOME%\bld\run\win`) | `cdafMake`, pre/post-build scripts |
| `CDAF_CPP_BUILD_BASE_SCRIPTS_HOME` | `$CDAF_CPP_BUILD_SCRIPTS_HOME/base` | `createMakefiles` used by `cdafMake` |
| `GOOGLE_TEST_HOME` | `/opt/ndi/googletest/1.18.0` | Google Test (`include`, `lib`) for the C++ unit tests |
| `DOT_NET_VERSION` | `Net80` | Output folder name of the C# build (`csharp/bin/$DOT_NET_VERSION`) |
| `PATH` | `+= $MPC_ROOT:$CDAF_CPP_BUILD_SCRIPTS_HOME` | Finds `mwc.pl` and `cdafMake` |
| `LD_LIBRARY_PATH` | `+= $ICE_HOME/lib/x86_64-linux-gnu:$CDAF_CPP_HOME/lib/Debug/Ice38` | Run-time lookup of the Ice and CDAF libraries |
| `RUBYLIB` | `$ICE_HOME/ruby` | Ice for Ruby (`require 'Ice'`); add `$CDAF_HOME/ruby/src` to use the Ruby framework from the source tree (`require 'cdaf'`) |
| `CDAF_MATLAB_ICE_HOME` | `$CDAF_HOME/matlab/ice` (MATLAB image: `/home/matlab/cdaf/matlab-ice`) | Output folder of the MATLAB Slice code |
| `CDAF_PYTHON` | `python3` (MATLAB image: `$CDAF_HOME/matlab/bin/cdaf_python`) | Python with which the Ruby and MATLAB bindings run `CDAF_SingleConfig.py` |

On Windows, `bld\run\win\cdaf_env_win.bat` sets the corresponding variables
permanently (`setx`); review its paths for your machine before running it. It also creates the
include folders `cpp\inc\win\cdaf\ice`, `pattern` and `wrapper` as directory junctions
(`bld\run\win\make_include_links.bat`, no administrator rights needed; the CMake build runs it
too when they are missing). On Linux the links of `cpp/inc/lnx/cdaf` are in the repository.

---

## Linux and macOS

```text
 .----------------.  .----------------.  .-----------------. .----------------.  .----------------.
| .--------------. || .--------------. || .--------------. || .--------------. || .--------------. |
| |   _____      | || |     _____    | || | ____  _____  | || | _____  _____ | || |  ____  ____  | |
| |  |_   _|     | || |    |_   _|   | || ||_   \|_   _| | || ||_   _||_   _|| || | |_  _||_  _| | |
| |    | |       | || |      | |     | || |  |   \ | |   | || |  | |    | |  | || |   \ \  / /   | |
| |    | |   _   | || |      | |     | || |  | |\ \| |   | || |  | '    ' |  | || |    > `' <    | |
| |   _| |__/ |  | || |     _| |_    | || | _| |_\   |_  | || |   \ `--' /   | || |  _/ /'`\ \_  | |
| |  |________|  | || |    |_____|   | || ||_____|\____| | || |    `.__.'    | || | |____||____| | |
| |              | || |              | || |              | || |              | || |              | |
| '--------------' || '--------------' || '--------------' || '--------------' || '--------------' |
 '----------------'  '----------------'  '----------------'  '----------------'  '----------------'
```

### C++ (Linux and macOS)

```text
   (
   )\
 (((_)    _      _
 )\___  _| |_  _| |_
((/ __||_   _||_   _|
 | (__   |_|    |_|
  \___|
```

Build the Ice 3.8 C++ framework with the C++11 mapping using CMake (`cpp/CMakeLists.txt`). One
build configures and builds the Slice library `CDAF_ice`, the framework (`CDAF_WRAPPER`,
`CDAF_PATTERN`), the services, the examples (`cpp/tst`) and the Google Test unit tests
(`cpp/tst/UT`):

```bash
cd $CDAF_CPP_HOME
cmake --preset debug                  # configure: bld/cmake/Debug
cmake --build --preset debug -j       # debug build
ctest --preset debug                  # run the unit tests (CDAF_UT_WRAPPER, CDAF_UT_PATTERN)

cmake --preset release && cmake --build --preset release -j     # release build
```

Without presets: `cmake -S . -B bld/cmake/Debug -DCMAKE_BUILD_TYPE=Debug` and
`cmake --build bld/cmake/Debug -j`. Configure again only when a `CMakeLists.txt` changes or a
source file is added to a folder that is listed by a pattern (CMake checks the patterns at
every build). Other targets: `cmake --build --preset debug --target clean`, or one program,
e.g. `--target CDAF_TPCMGR` for the Topic Manager (the target names are the MPC project names).

| Option (`-D<option>=ON\|OFF`) | Default | Builds |
|---|---|---|
| `CDAF_BUILD_EXAMPLES` | `ON` | the examples and test programs of `cpp/tst` |
| `CDAF_BUILD_UNIT_TESTS` | `ON` | the unit tests of `cpp/tst/UT` (needs `GOOGLE_TEST_HOME`) |
| `CDAF_BUILD_INTEGRATION_TESTS` | `OFF` | the integration tests of `cpp/tests` (presets `debug-tests`, `release-tests`) |

The third-party folders come from the environment as before (`ICE_HOME`, `BOOST_ROOT`,
`ACL_HOME`, `INFOWARE_HOME`, `REDIS_CPP_ROOT`, `GOOGLE_TEST_HOME`, `CDAF_OS_COMPILER_FLAGS`,
`CDAF_PYTHON_CONFIG`); a `-D<name>=<folder>` overrides one. The settings shared by all
targets (flags, macros, include folders, libraries) and the helper functions are in
`cpp/cmake/CDAF.cmake`.

| Output | Debug | Release |
|--------|-------|---------|
| Framework libraries | `$CDAF_CPP_HOME/lib/Debug/Ice38` | `$CDAF_CPP_HOME/lib/Release/Ice38` |
| Framework binaries (services) | `$CDAF_CPP_HOME/bin/Debug/Ice38` | `$CDAF_CPP_HOME/bin/Release/Ice38` |
| Example libraries | `$CDAF_CPP_HOME/lib/app/Debug/Ice38` | `$CDAF_CPP_HOME/lib/app/Release/Ice38` |
| Example binaries (`CDAF_tst_*`), unit tests | `$CDAF_CPP_HOME/bin/app/Debug/Ice38` | `$CDAF_CPP_HOME/bin/app/Release/Ice38` |

The output folders and file names are the same as with MPC: debug libraries end in `d`
(`libCDAF_WRAPPERd.so`, `.so.38`), and in Debug the plug-in and IceBox service libraries are
also linked under the names without `d` that the deployment files use. The Slice code is
generated next to the `.ice` files (`cpp/ice`, the example folders), where the sources include
it from.

**MPC (still available).** The MPC build is kept until the CMake build has replaced it: `cdafMake -n CDAF.mwc`
generates the makefiles (again whenever an `.mpc`/`.mwc` file changes), then `make` (debug)
or `make CFG=Release`; `make clean`, `make realclean`. Many CDAF environments define the
shell alias `rmake` for `make CFG=Release`. While both are kept, a change to an `.mpc` file
needs the same change in the `CMakeLists.txt` of its folder.

**Unit tests.** `cpp/tst/UT` (`CDAF_UT_WRAPPER`, `CDAF_UT_PATTERN`) is built with the framework;
run it with `ctest --preset debug` or from the binary folder (`CDAF_UT_WRAPPER && CDAF_UT_PATTERN`).
See `cpp/tst/UT/README.md`.

**Integration tests.** `cpp/tests` holds multi-process tests in the style of the ZeroC Ice tests
(CDAF servers and clients configured from YAML, IceStorm, Glacier2, IceBox, the CDAF Topic
Manager). Build them with the framework (`cmake --preset debug-tests && cmake --build --preset
debug-tests -j`; MPC: `cd $CDAF_CPP_HOME/tests && cdafMake -n CDAF_tests.mwc && make`), then run
`python3 allTests.py` in `cpp/tests`. See `cpp/tests/README.md`.

### C# (Linux and macOS)

```text
   (       _ _
   )\    _| | |_
 (((_)  |_  .  _|
 )\___  |_     _|
((/ __|   |_|_|
 | (__
  \___|
```

Build the Ice 3.8 C# framework with the .NET SDK:

```bash
export DOT_NET_VERSION=Net80  # output folder name, see Environment
cd $CDAF_CS_HOME
dotnet restore
dotnet msbuild CDAFREPO_cs.sln
```

Binaries are written to `$CDAF_CS_HOME/bin/Net80/<Configuration>/net8.0`.

Check the installed SDK and runtimes if the build fails:

```bash
dotnet --version
dotnet --list-sdks
dotnet --list-runtimes
```

**Integration tests.** `csharp/tests` holds multi-process tests in the style of the ZeroC Ice
tests (CDAF C# servers and clients configured from YAML, IceStorm, Glacier2, IceBox), with a
solution of its own: `cd $CDAF_CS_HOME/tests && dotnet build CDAF_tests_cs.sln`, then
`python3 allTests.py`. See `csharp/tests/README.md`.

### Java (Linux and macOS)

```text
   (       )    )        )
   )\   ( /(   /((    ( /(
  ((_)  )(_)) (_))\   )(_))
 _ | | ((_)_  _)((_) ((_)_
| || | / _` | \ V /  / _` |
 \__/  \__,_|  \_/   \__,_|
```

Build the Ice 3.8 Java framework with the Gradle wrapper:

```bash
cd $CDAF_JAVA_HOME
./gradlew build
```

This builds the framework (`java/src`) and then the test programs (`java/tst`). Both folders
are Gradle builds of their own, included by the build in `java`; the test programs use the
framework built in the same run, and are compiled only after the whole framework build.

The jars are written to `$CDAF_JAVA_HOME/lib`: `cdaf_java-3.8.3.jar` (framework and
services), plus the `-sources` and `-javadoc` jars and the Maven `pom`. The Ice version is
set by `iceVersion` in `java/gradle.properties` (also used when `java/src` is built on its own).

To build only one part:

| Command | Builds |
|---|---|
| `cd java/src && ./gradlew build` | the framework only |
| `cd java/tst && ./gradlew build` | the test programs only, against the jar in `java/lib` |
| `./gradlew :src:build` (in `java`) | the framework only |
| `./gradlew :tst:build` (in `java`) | the test programs, after the framework they use |
| `./gradlew :tst:UT:test` (in `java`) | only the unit tests, after the framework |

The test programs include the JUnit 5 unit tests of the framework in `java/tst/UT`; they run
with every `build` of `java` and `java/tst` (a failing test fails the build), or on their own
with `cd java/tst/UT && ./gradlew test`. See `java/tst/UT/README.md`.

**Integration tests.** `java/tests` holds multi-process tests in the style of the ZeroC Ice tests
(CDAF Java servers and clients configured from YAML, IceStorm, Glacier2, IceBox, the CDAF Topic
Manager). It is a Gradle build of its own that the builds of `java` and `java/tst` do not include:
`cd java/tests && ./gradlew build` (against the jar in `java/lib`), then `python3 allTests.py`.
See `java/tests/README.md`.

The build scripts use the Kotlin DSL (`java/settings.gradle.kts`, `java/src/settings.gradle.kts`,
`java/src/build.gradle.kts`), like the test programs in `java/tst`. The CDAF Slice files are compiled with ZeroC's Slice Tools
Gradle plugin, and the Ice jars come from Maven Central, so the first build needs network access.
Other tasks: `./gradlew alljavadoc`
(API documentation in `java/build/docs/javadoc`) and `./gradlew install` (copies the jars and the
pom to `<prefix>/lib`; `prefix` and `DESTDIR` in `java/gradle.properties`).

### Python (Linux and macOS)

```text
    ___    _  _    _      _
   | _ \  | || |  | |_   | |_      ___    _ _
   |  _/   \_, |  |  _|  | ' \    / _ \  | ' \
  _|_|_   _|__/   _\__|  |_||_|   \___/  |_||_|
_| """ |_| """"|_|"""""|_|"""""|_|"""""|_|"""""|
"`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-'
```

Build the wheel and the source distribution with PyPA `build` in a CDAF container, which has
`build`, `hatchling`, `zeroc-ice` and `slice2py`. Build in the repository, not in a copy of
`python/` alone: the wheel needs the `.ice` files in `../ice`.

```bash
cd $CDAF_PY_HOME
CDAF_WHEEL_ENCRYPT=0 python3 -m build --no-isolation
ls dist
# cdaf-3.8.3-py3-none-any.whl  cdaf-3.8.3.tar.gz
```

- `--no-isolation` uses the build tools of the container and needs no internet access;
  without it, `build` downloads `hatchling` into a temporary environment.
- `CDAF_WHEEL_ENCRYPT=0` builds a plain wheel. Without it, the build hook
  (`python/hatch_build.py`) encrypts the wheel with PyArmor, which must be installed and needs
  a PyArmor licence (the free trial stops with `out of license`). See `python/README.md`.

Install the wheel into a virtual environment (Debian and Ubuntu do not allow `pip install` into
the system Python):

```bash
python3 -m venv ~/cdaf-venv
~/cdaf-venv/bin/pip install dist/cdaf-3.8.3-py3-none-any.whl
```

**Slice stubs.** `python/hatch_slice.py` is called by the Hatch build hook of the package
(`python/hatch_build.py`, `[tool.hatch.build.hooks.custom]` in `pyproject.toml`). For the wheel it runs `slice2py` on
all CDAF `.ice` files and puts the generated package `CDAF` (`CDAF.CDAF_ICE`) into the wheel;
for the sdist it adds the `.ice` files as `slice/*.ice`, so that a wheel can also be built
from the sdist. An installed wheel therefore needs neither `CDAF_HOME` nor `slice2py` at run
time.

- `slice2py` is taken from `$ICE_HOME/bin`, from `PATH`, or from the `zeroc-ice` package of
  the build interpreter (`python3 -m build --no-isolation` with `zeroc-ice` installed).
- `CDAF_WHEEL_SLICE_STUBS=0` builds a wheel without stubs (they are then generated at run
  time from `CDAF_HOME`).

**Working in the source tree.** With `$CDAF_PY_HOME/ice/CDAF_generated` on
`PYTHONPATH`, `CDAF_IceBuilder` generates the stubs there from `$CDAF_HOME/ice` when a CDAF
module is first imported, and again only when the content of an `.ice` file, the
`slice2py` installation or the options change (SHA-256 manifest
`.cdaf_slice_manifest.json`; timestamps do not matter). Each build replaces the folder as a
whole, so modules of deleted Slice types disappear, and a failed build keeps the previous
stubs. Set `CDAF_ICE_NO_BUILD=1` to never build at import.

**Unit tests.** The `unittest` tests of the 11 Python packages (`cdaf_wrapper`, `cdaf_pattern`,
`cdaf_service` and the desktop programs) are in `python/tst/UT`, one folder per package. They need
no build and no running services: `cd $CDAF_PY_TST_HOME/UT && python3 run_tests.py`. See
`python/tst/UT/README.md`.

**Integration tests.** `python/tests` holds multi-process tests in the style of the ZeroC Ice
tests (CDAF Python servers configured from YAML, IceStorm, Glacier2, the C++ Topic Manager):
`cd $CDAF_PY_HOME/tests && python3 allTests.py` (no build step). See `python/tests/README.md`.

### Ruby (Linux and macOS)

```text
 ____           _
|  _ \  _   _  | |__   _   _
| |_) || | | | | '_ \ | | | |
|  _ < | |_| | | |_) || |_| |
|_| \_\ \__,_| |_.__/  \__, |
                       |___/
```

The Ruby binding is the client side of CDAF (Ice for Ruby has no object adapters). Ruby code
is not compiled: the build generates the Ruby code of the Slice files with `slice2rb`, runs the
unit tests and packs a gem. It uses `rake` with `ruby/Rakefile`:

```bash
cd $CDAF_HOME/ruby
rake                  # = rake build: slice, test, gem, verify
ls pkg
# cdaf-3.8.3.gem
```

| Task | Does |
|------|------|
| `rake slice` | Generates the Ruby code of the CDAF Slice files (`$CDAF_HOME/ice`) and of the examples' Slice files into `ruby/ice` |
| `rake test` | Runs the unit tests (`ruby/tst/UT`); `TESTOPTS="-v"` passes options to `run_tests.rb` |
| `rake gem` | Builds `ruby/pkg/cdaf-3.8.3.gem` (staged in `ruby/build/gem`) |
| `rake verify` | Installs the gem into `ruby/build/verify` and loads it without `CDAF_HOME` |
| `rake install` | `gem install --local pkg/cdaf-3.8.3.gem` (honours `GEM_HOME`) |
| `rake clean` / `rake clobber` | Removes `ruby/build` / also `ruby/pkg` and the generated `ruby/ice` |

The build needs the same environment as the framework at run time: `CDAF_HOME`, `slice2rb`
(`$ICE_HOME/bin` or `PATH`) and Ice for Ruby on `RUBYLIB`. The version is `CDAF::VERSION` in
`ruby/src/cdaf_version.rb`; `gem build cdaf.gemspec` on its own is refused, because the gem
would lack the Slice code.

**Slice code.** The gem contains the Ruby code of the CDAF Slice files, generated in advance,
and the CDAF Slice files: after `gem install`, `require 'cdaf'` needs neither `CDAF_HOME` nor
`slice2rb` for the CDAF code. The `.ice` files of an application are generated at first use
into `~/.cache/cdaf/ruby/ice` (`XDG_CACHE_HOME`). With `CDAF_RUBY_ICE_HOME` set, the gem's code
is not used and everything is built from `$CDAF_HOME/ice` into that folder.

**Working in the source tree.** With `$CDAF_HOME/ruby/src` on `RUBYLIB` (or with
`require_relative`), `CDAF_SliceBuilder` generates the Slice code into `ruby/ice` (or
`CDAF_RUBY_ICE_HOME`) when the framework is first loaded, and again only when a Slice file,
the include folders or `slice2rb` change (SHA-256 manifest). `rake slice` does this in advance;
`CDAF_ICE_NO_BUILD=yes` then uses the generated code as it is (read-only installations).

**Unit tests.** The Minitest tests are in `ruby/tst/UT`: `rake test`, or
`ruby ruby/tst/UT/run_tests.rb`. They need no running services. See `ruby/tst/UT/README.md`.

**Integration tests.** `ruby/tests` holds multi-process tests in the style of the ZeroC Ice
tests: Ruby clients of the C++ test servers and of the CDAF and Ice services (IceStorm,
Glacier2, the CDAF Topic Manager). Build `cpp/tests` first, then
`cd $CDAF_HOME/ruby/tests && python3 allTests.py`. See `ruby/tests/README.md`.

### MATLAB (Linux)

```text
 __  __     _     _____  _         _     ____
|  \/  |   / \   |_   _|| |       / \   | __ )
| |\/| |  / _ \    | |  | |      / _ \  |  _ \
| |  | | / ___ \   | |  | |___  / ___ \ | |_) |
|_|  |_|/_/   \_\  |_|  |_____|/_/   \_\|____/
```

The MATLAB binding is the client side of CDAF (Ice for MATLAB has no object adapters). It has
no build step and no package: MATLAB code is not compiled, and the Slice code is generated at
run time. Put the framework on the MATLAB path:

```matlab
addpath(fullfile(getenv('CDAF_HOME'), 'matlab', 'src'));
```

**Slice code.** `CDAF.WRAPPER.CDAF_SliceBuilder` runs the toolbox's `slice2matlab` on
`$CDAF_HOME/ice` the first time an application starts (about 2 s), into `matlab/ice` (or
`CDAF_MATLAB_ICE_HOME`), and again only when a Slice file, the include folders or
`slice2matlab` change (SHA-256 manifest). `buildFolder(<folder>)` does the same for an
application's own `.ice` files. `CDAF_ICE_NO_BUILD=yes` uses the generated code as it is.
The builder also corrects a defect of `slice2matlab` 3.8.3, which declares `sequence<string>`
fields as one character vector.

**The MATLAB image.** `ndi/ansible/Dockerfile.matlab` builds `tesla/cdaf-matlab:r2025b` on
`mathworks/matlab:r2025b`. The image has the toolbox in `/opt/ice-matlab` (on the path through
`MATLABPATH`), a Python environment for `CDAF_SingleConfig.py` (zeroc-ice is compiled in a
builder stage), MATLAB Compiler and MATLAB Coder for `matlab/tools/mcompile` (installed with the
MATLAB Package Manager; build argument `MATLAB_PRODUCTS`, empty for none), an SSH server with
the user `ansible` for the Ansible playbooks (SSH on `127.0.0.1:2241`) and the `CDAF_*`
variables. `ndi/ansible/docker__compose_matlab.yaml` builds and
runs it as `container-matlab`, with the repository at `/work/CDAFREPO`:

```bash
cd $CDAF_HOME/ndi/ansible
docker compose -f docker__compose_matlab.yaml build
docker compose -f docker__compose_matlab.yaml up -d
```

See `ndi/ansible/README.md` (MATLAB container) for licensing and the volumes.

**Running applications.** In MATLAB, an application class derived from
`CDAF.PATTERN.CDAF_ClientApplicationBase` runs with `app.run({'--Ice.ProgramName=<yaml>@<id>'})`.
From a shell, and when IceGrid starts a server of language `matlab`, the launcher
`matlab/bin/cdaf_matlab <folder>/client.m [arguments]` runs it with `matlab -batch`, which needs
a license that works without a sign-in (batch licensing, a license server or a license file).

**Examples.** `matlab/tst` holds MATLAB clients of the C++ example servers. With the C++
examples built and the MATLAB container running, `matlab/tst/run_demos.sh` starts the servers
in throw-away containers, runs all eight examples and checks the results
(`--engine <name>` uses an open MATLAB session shared with `matlab.engine.shareEngine`). See
`matlab/tst/README.md`.

**Unit tests.** The `matlab.unittest` tests are in `matlab/tst/UT` (98 tests, about a minute).
They need no running services and write nothing into the repository: the Slice code goes to a
temporary folder.

```bash
matlab -batch "cd('$CDAF_HOME/matlab/tst/UT'); exit(run_tests())"
```

In MATLAB: `run_tests` in that folder, or for instance `run_tests("Logger", Verbose = true)`;
`JUnitFile = <file>` also writes JUnit XML. On the Docker host, `matlab/tst/run_demos.sh --ut-only`
runs them in the MATLAB container, and `--ut` runs them followed by the examples. See
`matlab/tst/UT/README.md`.

**Integration tests.** `matlab/tests` holds multi-process tests in the style of the ZeroC Ice
tests: MATLAB clients of the C++ test servers and of the CDAF and Ice services (IceStorm,
Glacier2, the CDAF Topic Manager and Forward Manager), with the driver of `ruby/tests`. Build
`cpp/tests` first, then run `matlab/tests/run_tests.sh` on the Docker host
(`--engine <name>` for an open, shared MATLAB session). It starts the servers in a throw-away
container that shares the MATLAB container's network. See `matlab/tests/README.md`.

---

## Windows

```text
 .----------------.  .----------------.  .-----------------. .----------------.  .----------------.  .----------------.  .----------------.
| .--------------. || .--------------. || .--------------. || .--------------. || .--------------. || .--------------. || .--------------. |
| | _____  _____ | || |     _____    | || | ____  _____  | || |  ________    | || |     ____     | || | _____  _____ | || |    _______   | |
| ||_   _||_   _|| || |    |_   _|   | || ||_   \|_   _| | || | |_   ___ `.  | || |   .'    `.   | || ||_   _||_   _|| || |   /  ___  |  | |
| |  | | /\ | |  | || |      | |     | || |  |   \ | |   | || |   | |   `. \ | || |  /  .--.  \  | || |  | | /\ | |  | || |  |  (__ \_|  | |
| |  | |/  \| |  | || |      | |     | || |  | |\ \| |   | || |   | |    | | | || |  | |    | |  | || |  | |/  \| |  | || |   '.___`-.   | |
| |  |   /\   |  | || |     _| |_    | || | _| |_\   |_  | || |  _| |___.' / | || |  \  `--'  /  | || |  |   /\   |  | || |  |`\____) |  | |
| |  |__/  \__|  | || |    |_____|   | || ||_____|\____| | || | |________.'  | || |   `.____.'   | || |  |__/  \__|  | || |  |_______.'  | |
| |              | || |              | || |              | || |              | || |              | || |              | || |              | |
| '--------------' || '--------------' || '--------------' || '--------------' || '--------------' || '--------------' || '--------------' |
 '----------------'  '----------------'  '----------------'  '----------------'  '----------------'  '----------------'  '----------------'
```

All Windows commands are run from a command prompt in which the CDAF environment is set
(see [Environment](#environment)). The Ruby binding is not built on Windows: ZeroC provides
Ice for Ruby for Linux and macOS only. The MATLAB binding has not been tested on Windows.

### C++ (Windows)

```text
   (
   )\
 (((_)    _      _
 )\___  _| |_  _| |_
((/ __||_   _||_   _|
 | (__   |_|    |_|
  \___|
```

Build the Ice 3.8 C++ framework with the C++11 mapping using CMake with the Visual Studio
generator, directly or through `cdaf_build_win.bat`:

```bat
cd /d %CDAF_CPP_HOME%
cmake --preset vs2022                        :: or vs2019; bld\cmake\vs2022-x64
cmake --build --preset vs2022-debug          :: or vs2022-release
```

The solution `bld\cmake\vs2022-x64\CDAF.sln` can also be opened in Visual Studio. The outputs
go to `lib|bin[\app]\vc<toolset>\<platform>\<configuration>\Ice38`, as with MPC. The
third-party folders come from `ICE_HOME`, `BOOST_HOME`, `ACL_HOME`, `INFOWARE_HOME`,
`REDIS_CPP_ROOT`, `GOOGLE_TEST_HOME`, `PYTHON_HOME` and `OPENSSL_HOME`
(`include`, `lib\vc<toolset>\<platform>\<configuration>`; `libssl` and `libcrypto` are linked).
Like the MPC prebuild (`cpp\ice\link_ice.bat`), the configure step links the missing
`cpp\ice\*.ice` files to `%CDAF_HOME%\ice`. That needs Developer Mode or the right to create
symbolic links; without it CMake prints a warning and the build still works, because slice2cpp
reads the files from `%CDAF_HOME%\ice`.

`cdaf_build_win.bat` opens a Visual Studio developer prompt and builds with CMake (or, with
`-u mpc`, generates the solution with MPC and builds it with `msbuild`):

```bat
%CDAF_CPP_BUILD_SCRIPTS_HOME%\cdaf_build_win.bat -h
```

| Option | Values | Default |
|--------|--------|---------|
| `-s` | `vs2019`, `vs2022` (also `vs2017`, `vc14`: MPC only) | `vs2017` |
| `-l` | `cpp`, `csharp` | `cpp` |
| `-t` | `Clean`, `Build`, `Rebuild` | `Build` |
| `-p` | `x64`, `Win32` | `x64` |
| `-c` | `Debug`, `Release` | `Debug` |
| `-u` | `cmake`, `mpc` (C++ build system) | `cmake` |
| `-m` | additional `msbuild` parameters | — |
| `-g` | list the Visual Studio installations | — |

Examples:

```bat
:: Debug | x64, Visual Studio 2022
%CDAF_CPP_BUILD_SCRIPTS_HOME%\cdaf_build_win.bat -s vs2022 -p x64 -c Debug

:: Release | x64, Visual Studio 2022
%CDAF_CPP_BUILD_SCRIPTS_HOME%\cdaf_build_win.bat -s vs2022 -p x64 -c Release

:: Debug | x64, Visual Studio 2019, MPC
%CDAF_CPP_BUILD_SCRIPTS_HOME%\cdaf_build_win.bat -s vs2019 -p x64 -c Debug -u mpc
```

### C# (Windows)

```text
   (       _ _
   )\    _| | |_
 (((_)  |_  .  _|
 )\___  |_     _|
((/ __|   |_|_|
 | (__
  \___|
```

Build the Ice 3.8 C# framework with the .NET SDK, exactly as on Linux:

```bat
set DOT_NET_VERSION=Net80
cd /d %CDAF_CS_HOME%
dotnet restore
dotnet msbuild CDAFREPO_cs.sln
```

`CDAFREPO_cs.sln` can also be opened and built in Visual Studio 2019 or 2022.

Binaries are written to:

```text
%CDAF_CS_HOME%\bin\Net80\Debug
%CDAF_CS_HOME%\bin\Net80\Release
```

### Java (Windows)

```text
   (       )    )        )
   )\   ( /(   /((    ( /(
  ((_)  )(_)) (_))\   )(_))
 _ | | ((_)_  _)((_) ((_)_
| || | / _` | \ V /  / _` |
 \__/  \__,_|  \_/   \__,_|
```

Build the Ice 3.8 Java framework with the Gradle wrapper:

```bat
cd /d %CDAF_JAVA_HOME%
gradlew.bat build
```

This builds the framework (`java\src`) and then the test programs (`java\tst`). The jars are
written to `%CDAF_JAVA_HOME%\lib`. `gradlew.bat build` in `java\src` builds only the framework,
in `java\tst` only the test programs (against the jar in `java\lib`).

### Python (Windows)

```text
    ___    _  _    _      _
   | _ \  | || |  | |_   | |_      ___    _ _
   |  _/   \_, |  |  _|  | ' \    / _ \  | ' \
  _|_|_   _|__/   _\__|  |_||_|   \___/  |_||_|
_| """ |_| """"|_|"""""|_|"""""|_|"""""|_|"""""|
"`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-'
```

```bat
cd /d %CDAF_PY_HOME%
py -m pip install --upgrade build hatchling "zeroc-ice>=3.8,<3.9"
set CDAF_WHEEL_ENCRYPT=0
py -m build --no-isolation
dir dist
:: cdaf-3.8.3-py3-none-any.whl  cdaf-3.8.3.tar.gz
```

`zeroc-ice` provides `slice2py` for the Slice stubs (or set `ICE_HOME` to an Ice installation).
`CDAF_WHEEL_ENCRYPT=0` builds a plain wheel; see the Linux section and `python\README.md` for
the encrypted wheel.

---

## Build outputs at a glance

| Binding | Output |
|---------|--------|
| C++ | `lib/<Debug\|Release>/Ice38`, `bin/<Debug\|Release>/Ice38`, examples under `lib/app` and `bin/app` |
| C# | `csharp/bin/Net80/<Debug\|Release>/net8.0` |
| Java | `java/lib/cdaf_java-3.8.3.jar` (+ sources, javadoc, pom) |
| Python | `python/dist/cdaf-3.8.3-py3-none-any.whl`, `python/dist/cdaf-3.8.3.tar.gz` |
| Ruby | `ruby/pkg/cdaf-3.8.3.gem`; generated Slice code in `ruby/ice` |
| MATLAB | no package; generated Slice code in `matlab/ice` (or `CDAF_MATLAB_ICE_HOME`); image `tesla/cdaf-matlab:r2025b` |

## Building the documentation

| API | Command | Output |
|-----|---------|--------|
| C++ | `cd doc/Doxygen && doxygen` | `doc/Doxygen/output/html` |
| Slice | `cd doc/Doxygen/Slice && doxygen` | `doc/Doxygen/Slice/output/html` |
| C# | `cd doc/Doxygen/CSharp && doxygen` | `doc/Doxygen/CSharp/output/html` |
| Python | `doc/Sphinx/build_docs.sh` (Windows: `doc\Sphinx\build_docs.bat`) | `doc/Sphinx/build/html` |
| Java | `./gradlew build` (javadoc jar) | `java/lib/cdaf_java-3.8.3-javadoc.jar` |
