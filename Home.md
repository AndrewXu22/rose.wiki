# **Description**

How to install ROSE from source code.

# Virtual Machine Images

If you don't want to install ROSE from scratch, you can try to use the virtual machine image with ROSE installed. See more at [https://en.wikibooks.org/wiki/ROSE_Compiler_Framework/Virtual_Machine_Image](https://en.wikibooks.org/wiki/ROSE_Compiler_Framework/Virtual_Machine_Image)

# Downloading ROSE

ROSE is distributed under a modified BSD license. The ROSE team at Lawrence Livermore National Laboratory makes two kinds of public source releases both as Git repositories.

* **Development Branch (recommended)**: The development "Level-1" releases occur on the "master" branch of [http://rosecompiler.org/ROSE_HTML_Reference/group__license.html](http://rosecompiler.org/ROSE_HTML_Reference/group__license.html). These releases undergo a limited amount of testing and are intended for those users that require the latest bleeding edge versions and aren't afraid to get their hands dirty in source code. The "limited" testing includes running more than 50,000 tests on numerous operating systems and backend compilers for approximately three hours.
* **Release Candidate**: Once every few weeks the development release goes through a more extensive testing process and a "Level-2" release is pushed to the "master" branch of [https://github.com/rose-compiler/rose-develop](https://github.com/rose-compiler/rose-develop) if all tests pass. In general, bug fixes are not backported from the Level-1 release to Level-2.
ROSE can be downloaded with standard Git commands. Do not use Github's "Download ZIP" button since this strips necessary version information from the ZIP archive.

ROSE can be downloaded with standard Git commands. _Do not use Github's "Download ZIP" button since this strips necessary version information from the ZIP archive_.

~~~~
git clone https://github.com/rose-compiler/rose-develop rose
cd rose
~~~~

# Hardware requirements

ROSE is tested and supported on [RedHat Enterprise Linux](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux) RHEL6 and RHEL7 running on Intel x86-64 hardware. It also runs on other operating systems and platforms, including Debian and Ubuntu.

The ROSE library consists of approximately two million lines of C++ and requires substantial resources to compile. The machine should have at least eight gigabytes of free RAM available, and the build system can make use of multiple CPU cores. Compiling the ROSE library (no projects or tests) with all features enabled will take approximately 30 minutes on a 12 core machine with 48 gigabytes of RAM. Developers working on ROSE itself may want to consider using ccache to speed up recompiles; rebuilding the library takes about two minutes on the same hardware with ccache.

The ROSE library consists of approximately two million lines of C++ and requires substantial resources to compile. The machine should have at least eight gigabytes of free RAM available, and the build system can make use of multiple CPU cores. Compiling the ROSE library (no projects or tests) with all features enabled will take approximately 30 minutes on a 12 core machine with 48 gigabytes of RAM. Developers working on ROSE itself may want to consider using [ccache](https://ccache.dev) to speed up recompiles; rebuilding the library takes about two minutes on the same hardware with ccache.

# Software dependencies

In order to build ROSE from source code, software dependencies should first be installed.


| __Software component__ | __Necessity__ | __Supported Versions__ | __Purpose__ |  |
|-------------|------------|------------|------------|------------|
| Git        | Required    | Any recent version      | Portability: 1.9.1, 2.1.4, 2.7.4, 2.11.0; Integration: | Used for cloning the ROSE release repository to your local machine. See Installing Git. |
| wget        | Required | Any recent version    |Portability: 1.15, 1.16, 1.17, 1.18; Integration: 1.12, 1.16 | Used to download the EDG binary tarball, a C/C++ parser. This is currently (Sep 2015) required even when ROSE is configured without the C/C++ frontend languages. See Installing wget.|
| GNU Compiler Collection     | Required | GCC-4.2.4 or later  |Portability: GCC-4.8.4 (C++03, C++11), GCC-4.8.5 (C++03, C++11), GCC-4.9.2 (C++03, C++11), GCC-4.9.3 (C++03, C++11), GCC-5.4.0 (C++03, C++11), GCC-6.3.0 (C++03, C++11), LLVM-3.5.0 (C++03, C++11), LLVM-3.8.0 (C++03); Integration: GCC-4.8.4 (C++03, C++11), Intel 14.0.3, 15.0.4, 16.0.3, 17.0.4| To compile ROSE. The gcc, g++, and gfortran compilers are required. Furthermore, all libraries on which ROSE depends should be compiled with the same compiler for best results. See Installing the GNU Compiler Collection. |
| GNU autotools  | Required (or cmake) | automake-1.11.1 or later; autoconf-2.59 or later; libtool-1.5.6 or later | Portability: automake-1.14.1, automake-1.15, autoconf-2.69, libtool-2.4.2, libtool-2.4.6; Integration: automake-1.11.1, autoconf-2.67, libtool-2.2.6b | Automake, autoconf, and libtool are used to configure ROSE and generate makefiles. You can install either this dependency or the cmake dependency. See Installing GNU Autotools. |
| CMake  | Required (or autotools) | 2.8.12 or later | Portability: untested; Integration: 2.8.12 | Configures ROSE and generates makefiles. You can install either this dependency or the GNU autotools. See Installing CMake. |
| Flex and bison  | Required | bison-2.4.1 or later | Portability: flex-2.5.35, flex-2.5.39, flex-2.6.0, flex-2.6.1, bison-3.0.2, bison-3.0.4; Integration: flex-2.5.35, 2.5.39, 2.6.0, 2.6.1, bison-4.2.1, 3.0.2, 3.0.4 | Generates code for lexical analyzers and parsers. See Installing flex and bison. |
| Java Virtual Machine | Required | Sun/Oracle version 7 | Portability: Oracle JDK 8.161; Integration: 1.7.0_51| Runtime for Java and Fortran frontends in ROSE. See Installing the Java runtime environment. |
| Java Development Kit | Required (cmake) | Any version 7 | Portatility: Oracle JDK 8.161; Integration: OpenJDK 7 | A JDK is required when configuring ROSE with cmake, even if the Java and Fortran frontends are disabled. See Installing the Java development kit. Avoid Sun/Oracle version 1.7.0_25. |
| Boost | Required | 1.57 through 1.69 | Portability: 1.57.0, 1.58.0, 1.59.0, 1.60.0, 1.61.0, 1.62.0, 1.63.0, 1.64.0, 1.65.1, 1.66.0; Integration: ? | C++ portable runtime features. ROSE and/or software used by ROSE requires the following Boost libraries: chrono, date_time, filesystem, iostreams, program_options, random, regex, signals, system, thread, and wave. See Installing Boost. More info here. |

The following table lists optional packages for advanced users.

| __Software component__ | __Necessity__ | __Supported Versions__ | __Purpose__ |  |
|-------------|------------|------------|------------|------------|
| Python       | Required    | 3     | Portability: 3.6.0; Integration: 3.1.3 | Needed for the ROSE Python frontend. See Installing Python. |
| Doxygen      | Optional    | 1.8.1 through 1.8.10     | Portability: untested; Integration: 1.8.1 | Generates local copies of the online documentation. See Installing Doxygen. |
