# CDAF — Compact Distributed Architecture Framework

CDAF is a framework for building distributed systems on top of
[ZeroC Ice](https://zeroc.com) **3.8**. It gives applications a common structure (life
cycle, configuration, logging, servants), ready-made distributed patterns
(publish/subscribe, sessions, discovery, replication) and a set of infrastructure
services (topic, application, alarm, session and message management, routing), together
with a **Deploy Manager** that configures, starts and monitors a whole deployment from a
single YAML file.

The same concepts are available in four languages — **C++, C#, Java and Python** — and
all of them talk to each other through the same Slice-defined interfaces. Two more bindings,
**Ruby** and **MATLAB**, provide the client side (Ice for Ruby and Ice for MATLAB have no
server side): Ruby and MATLAB applications call CDAF servers and services, publish to topics
and use CDAF and Glacier2 sessions.

**Website:** [cdaframework.org](https://cdaframework.org) · **Source:**
[github.com/ozguryildiz74/cdaframework](https://github.com/ozguryildiz74/cdaframework)

---

## Capabilities

| Area | What CDAF provides |
|------|--------------------|
| **Application model** | Base classes for Ice applications, Ice plug-ins and IceBox services; uniform start-up from configuration (INI/properties, YAML), signal and Ctrl-C handling, managed object state (lock/unlock, enable/disable), and an application agent that reports every process to the Application Manager. |
| **Servants** | A component base class for all servants (name, adapter, proxy), servant life-cycle events, dynamic invocation and request forwarding. |
| **Publish/subscribe** | Topic creation and subscription through the CDAF Topic Manager on top of IceStorm: publishers, suppliers and consumers with QoS, delivery modes and subscription status tracking. |
| **Sessions** | Session factories, sessions and per-session objects (with client callbacks), and Glacier2 sessions for clients outside the network, all reported to the Session Manager. |
| **Alarms** | ITU-T X.733-style alarms: alarm agents raise and clear runtime alarms from configured events (type, probable cause, severity, repair actions); administrators query them. |
| **Replication** | Service state stored in Redis so that replicas of a service share it; IceGrid replica groups with load balancing. |
| **Deployment** | The Deploy Manager turns a deployment YAML into IceGrid registries and nodes, Glacier2 routers, IceStorm instances and IceGrid applications on one or more hosts (or Docker containers), starts and stops them, and stores configuration and runtime state in Redis. Deploy Managers find each other by multicast discovery or fixed ports. |
| **Monitoring** | Application status, operational state and up-time; Ice metrics (IceMX) of every process through the Application Manager; throughput and latency test servants. |
| **Security** | Glacier2 routing with permission verification and sessions; IceSSL configuration per service and per deployment. |
| **Utilities** | Asynchronous TCP/UDP/multicast and serial I/O, threads and thread pools, timers, events, logging with rotation, IPC queues and shared memory, system/process/CPU information, encryption, CRC and hashing helpers (the set varies by language). |

---

## Architecture

Each language binding is organized in the same layers:

```
 ┌──────────────────────────────────────────────────────────────┐
 │  Applications (yours)                                        │
 ├──────────────────────────────────────────────────────────────┤
 │  SERVICE   Topic / Application / Alarm / Session / Message   │
 │            Manager, Router, Forward Manager, Deploy Manager  │
 ├──────────────────────────────────────────────────────────────┤
 │  PATTERN   Application & servant base classes, pub/sub,      │
 │            sessions, discovery, proxy lookup, Redis helpers  │
 ├──────────────────────────────────────────────────────────────┤
 │  WRAPPER   OS and common components (threads, timers,        │
 │            events, logging, sockets, IPC, configuration)     │
 ├──────────────────────────────────────────────────────────────┤
 │  ZeroC Ice 3.8 — IceGrid · IceStorm · Glacier2 · IceBox      │
 │  Redis (state replication, deployment store)                 │
 └──────────────────────────────────────────────────────────────┘
```

The remote interfaces and data types shared by all languages are defined in Slice
(`ice/*.ice`, module `CDAF::CDAF_ICE`) and generated per language with `slice2cpp`,
`slice2cs`, `slice2java`, `slice2py`, `slice2rb` and `slice2matlab`.

The Ruby and MATLAB bindings have the WRAPPER and PATTERN layers only, and only their client
side: application base, configuration, logging, proxy lookup of the services, topic
publishers and Glacier2 session clients.

### Infrastructure services

| Service | Slice interface | Purpose | Implemented in |
|---------|-----------------|---------|----------------|
| Deploy Manager | `CDAFDeployManager` | Configures and runs deployments from YAML; one per host, a master coordinates | Python (`python/src/cdaf_service/CDAF_DEPMGR`) |
| Topic Manager | `CDAFTopicManager` | Creates IceStorm topics, manages subscriptions, publishes topic and service state | C++, Java |
| Application Manager | `CDAFApplicationManager` | Registry of all CDAF processes, operational state, managed object state, Ice metrics | C++, Java |
| Alarm Manager | `CDAFAlarmManager` | Alarm agents and runtime alarms (X.733) | C++ |
| Session Manager | `CDAFSessionManager` | Registry of session factories, sessions and session objects | C++ |
| Message Manager | `CDAFMessageManager` | Registry of message queues and their status | C++ |
| Router | `CDAFRouter` | Glacier2 permissions verifier and session manager | C++ |
| Glacier2 Session Manager | `CDAFGlacier2SessionManager` | Glacier2 sessions with application-defined session objects | C++ |
| Forward Manager | — | Forwards requests to other Ice objects | C++, C#, Java |

Services can run as stand-alone executables, Ice plug-ins or IceBox services (C++ and
Java), and are normally deployed as IceGrid servers by the Deploy Manager. A command line
client (`python/src/cdaf_cli`) operates the Deploy Manager.

---

## Language bindings

| Language | Folder | Toolchain | Namespace / package | Build |
|----------|--------|-----------|---------------------|-------|
| **C++** | `cpp/src/`, `cpp/inc/` | C++20, CMake (Makefiles / Visual Studio); MPC still available | `CDAF::WRAPPER`, `CDAF::PATTERN`, `CDAF::SERVICE` | `cd $CDAF_CPP_HOME && cmake --preset debug && cmake --build --preset debug -j` (release: `--preset release`) |
| **C#** | `csharp/` | .NET 8 | `CDAF.WRAPPER`, `CDAF.PATTERN`, `CDAF.SERVICE` | `cd csharp && dotnet restore && dotnet msbuild CDAFREPO_cs.sln` |
| **Java** | `java/` | Gradle | `org.cdaframework.cdaf.wrapper`, `.pattern`, `.service` | `cd java && ./gradlew build` → `java/lib/cdaf_java-3.8.3.jar` |
| **Python** | `python/` | Python ≥ 3.10, asyncio | `cdaf_wrapper`, `cdaf_pattern`, `cdaf_service`, `cdaf_cli` | `cd python && CDAF_WHEEL_ENCRYPT=0 python3 -m build --no-isolation` → wheel in `python/dist` |
| **Ruby** (client side) | `ruby/` | Ruby ≥ 3.0, rake | `CDAF::WRAPPER`, `CDAF::PATTERN` | `cd ruby && rake` → `ruby/pkg/cdaf-3.8.3.gem` |
| **MATLAB** (client side) | `matlab/` | MATLAB R2025b with the Ice for MATLAB 3.8 toolbox | `CDAF.WRAPPER`, `CDAF.PATTERN` | no build step: `addpath(fullfile(getenv('CDAF_HOME'), 'matlab', 'src'))` |

All bindings use the Ice installation given by `ICE_HOME` (Python can also use the
`zeroc-ice` package from PyPI). The Python wheel contains the generated Slice modules; in
the source tree `CDAF_IceBuilder` generates them into `$CDAF_PY_HOME/ice/CDAF_generated`
when the `.ice` files change (see [BUILDING.md](BUILDING.md)). Ruby works the same way: the
gem contains the generated Slice code, and in the source tree `CDAF_SliceBuilder` generates it
into `ruby/ice` with `slice2rb`; Ice for Ruby is taken from `$ICE_HOME/ruby` (`RUBYLIB`).
MATLAB has no package: `CDAF_SliceBuilder` generates the Slice code with the toolbox's
`slice2matlab` at first use (into `matlab/ice`, or `CDAF_MATLAB_ICE_HOME`), and again only
when a Slice file changes.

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

The Ruby binding runs on Linux and macOS only, where Ice for Ruby is available; the MATLAB
binding has been tested on Linux only. The MATLAB image (`tesla/cdaf-matlab:r2025b`, with
the toolbox and the Python packages the binding needs) is defined in
`ndi/ansible/Dockerfile.matlab`.

[BUILDING.md](BUILDING.md) contains the detailed build instructions per language and
platform.

---

## APIs

| API | Where | Reference documentation |
|-----|-------|-------------------------|
| Slice interfaces and types (`CDAF::CDAF_ICE`) | `ice/*.ice` | Doxygen — `doc/Doxygen/Slice` |
| C++ API | `src/CDAF_WRAPPER`, `src/CDAF_PATTERN`, `src/CDAF_SERVICE`, `src/CDAF_Redis` | Doxygen — `doc/Doxygen` |
| C# API | `csharp/src/CDAF_WRAPPER`, `csharp/src/CDAF_PATTERN` | Doxygen — `doc/Doxygen/CSharp` |
| Java API | `java/src/src/main/java/org/cdaframework/cdaf` | Javadoc — see `doc/JavaDoc/README` |
| Python API | `python/src` | Sphinx — `doc/Sphinx` |
| Ruby API | `ruby/src` | `ruby/README.md` and the comments in the sources (no generated reference) |
| MATLAB API | `matlab/src` | `matlab/README.md` and the help text of the classes (`help CDAF.PATTERN.CDAF_ClientApplicationBase`) |

Generate the HTML documentation:

```bash
cd doc/Doxygen && doxygen                 # C++     → doc/Doxygen/output/html
cd doc/Doxygen/Slice && doxygen           # Slice   → doc/Doxygen/Slice/output/html
cd doc/Doxygen/CSharp && doxygen          # C#      → doc/Doxygen/CSharp/output/html
doc/Sphinx/build_docs.sh                  # Python  → doc/Sphinx/build/html
```

### Main entry points

- **Writing an application:** the application base class of your language
  (`CDAF_IceApplicationBase` in C++ and C#, `CDAF_Application` in Python, the
  `pattern.app` package in Java, `CDAF_ClientApplicationBase` in Ruby and MATLAB) and the
  component/servant base class (`CDAF_ICE_ComponentImplBase`, `CDAF_ComponentImpl`,
  `CDAF_ComponentImplBase`; not in Ruby and MATLAB).
- **Publish/subscribe:** publisher, supplier and consumer classes of the pattern layer,
  backed by the Topic Manager (`CDAFTopicManager`); Ruby and MATLAB publish only
  (`CDAF_DataPublisher`).
- **Sessions:** session factory and session base classes (`SessionFactory`, `Session`,
  `SessionObject` in Slice), Glacier2 sessions (`CDAFGlacier2Session`; Ruby and MATLAB clients
  use `CDAF_Glacier2SessionClient`).
- **Operating a deployment:** `CDAFDeployManager` (Slice) or the CLI client.

---

## Deployment in brief

1. Describe the deployment in a YAML file: hosts, IceGrid registries and nodes, Glacier2
   routers, IceStorm instances, Redis databases, SSL settings and the applications with
   their servants, replicas and logging (examples: `python/dep/`,
   `python/src/cdaf_service/CDAF_DEPMGR/workaround/`). An application's `language` is
   `cpp`, `cs`, `java`, `py`, `ruby` or `matlab`; a Ruby or MATLAB server is a plain client
   application (no servants, no managed object, no replication). IceGrid starts a MATLAB
   server with `matlab/bin/cdaf_matlab` (`matlab -batch`, which needs a license that works
   without a sign-in).
2. Start a Deploy Manager on every host (or container); they discover each other.
3. Configure the deployment on the master (`configureDeployment`), then start services
   (`serviceAction`) and applications (`applicationAction`) — through the CLI client or
   any Ice client.
4. Monitor status through the Deploy Manager, the Application Manager and the management
   topics of the services.

Redis is required by the Deploy Manager (configuration and runtime store) and by services
that run with replication (`CDAF.Application.Redis.Replication=YES`).

> **SSL certificates:** the certificates in `certs/` are demo certificates. Their private keys
> are published in this repository with the password `password`, so they must never be used
> in a real deployment. Create your own CA and certificates and keep them outside the
> repository; see [`certs/README.md`](certs/README.md).

---

## Repository layout

| Path | Content |
|------|---------|
| `ice/` | Slice definitions of all CDAF interfaces |
| `cpp/src/`, `cpp/inc/` | C++ framework (wrapper, pattern, Redis, services) |
| `csharp/` | C# framework, solution `CDAFREPO_cs.sln` |
| `java/` | Java framework (Gradle) |
| `python/` | Python framework (`pyproject.toml`), samples in `dep/`, tests in `tests/` |
| `ruby/` | Ruby framework, client side (`Rakefile`, `cdaf.gemspec`); examples in `tst/` (clients of the C++ example servers), unit tests in `tst/UT`, integration tests in `tests/` |
| `matlab/` | MATLAB framework, client side (`src/+CDAF`, launcher `bin/cdaf_matlab`); examples in `tst/` (clients of the C++ example servers), run and checked by `tst/run_demos.sh`; unit tests in `tst/UT`, integration tests in `tests/` |
| `cpp/tst/` | C++ examples and tests (`CDAF_tst_*`), configured by `tst/tests.yaml` |
| `dep/` | Deployment samples and scripts (Deploy Manager configuration, alarm configuration, Docker compose template) |
| `cpp/CMakeLists.txt`, `cpp/cmake/`, `cpp/CMakePresets.json` | CMake build of the C++ framework (a `CMakeLists.txt` in every project folder) |
| `cpp/bld/` | MPC build configurations (`bld/cfg`), build scripts (`bld/run`), CMake build folders (`bld/cmake`) |
| `doc/` | Documentation projects (Doxygen, Sphinx, Javadoc) |
| `ndi/` | Third-party tools and Docker images (`redis_docker`, MPC, ...) |
| `certs/` | **Demo** certificates for IceSSL / Glacier2 (tests and development only: the private keys are public; see [`certs/README.md`](certs/README.md)) |

## Environment

| Variable | Meaning |
|----------|---------|
| `CDAF_HOME` | Root of this repository |
| `ICE_HOME` | ZeroC Ice installation (Slice files, compilers, libraries) |
| `CDAF_RUNTIME_HOME` | Runtime folder of deployments (registry/node data, logs, generated configuration) |
| `CDAF_CONFIG_HOME` | Folder of the generated configuration files |
| `ICE_CERT_HOME` | Folder of the SSL certificates the deployment files use (`dir: ${ICE_CERT_HOME}`); `$CDAF_HOME/certs` (the demo certificates) in the CDAF images |
| `RUBYLIB` | Ruby library path: `$ICE_HOME/ruby` (Ice for Ruby), plus `$CDAF_HOME/ruby/src` to use the Ruby framework from the source tree |
| `CDAF_RUBY_ICE_HOME` | Optional output folder of the generated Ruby Slice code (default `$CDAF_HOME/ruby/ice`) |
| `CDAF_MATLAB_ICE_HOME` | Optional output folder of the generated MATLAB Slice code (default `$CDAF_HOME/matlab/ice`) |
| `CDAF_PYTHON` | Python interpreter the Ruby and MATLAB bindings run `CDAF_SingleConfig.py` with (default `python3`; in the MATLAB image `matlab/bin/cdaf_python`) |

## License

CDAF is free software under the **GNU General Public License, version 2** (GPL-2.0); the
full text is in [LICENSE](LICENSE). Copyright (c) cdaframework.org.

Third-party software the repository uses or contains keeps its own license:

| Component | License |
|-----------|---------|
| [ZeroC Ice](https://zeroc.com) 3.8, the middleware CDAF is built on (not included; installed separately) | GPL-2.0, or a commercial license from ZeroC |
| Test programs and build files based on the [ZeroC Ice demos](https://github.com/zeroc-ice/ice-demos) | ZeroC's copyright notices are kept in the files |
| MPC, the Makefile, Project and Workspace Creator (`ndi/mpc/`) | its own license, [ndi/mpc/docs/LICENSE](ndi/mpc/docs/LICENSE) |
| NLog and CommandLineParser (C# binding; from NuGet) | BSD-3-Clause and MIT |
| Log4j 2, Jedis and the other Java libraries (from Maven Central) | Apache-2.0 and others, as published there |

The certificates and keys in [certs/](certs/README.md) are public demo keys for tests and
development only.
