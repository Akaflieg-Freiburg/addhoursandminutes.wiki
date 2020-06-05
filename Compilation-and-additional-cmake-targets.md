## 1. Compilation

**Add Hours and Minutes** is a small Qt application that can be build on a standard Linux system. The build relies on **cmake**. The author uses Fedora Linux. Builds on Windows or MacOS hosts has never been attempted.

### 1.1 Building a desktop app

On a standard Linux system, the following commands will build a desktop version
of the app. The commands produce a single binary at **./src/enroute** that links
to Qt dynamically, but contains all the data required to run.

```shell
# In source directory
# Create build directory
mkdir build
cd build

# Configure
cmake ..

# Build
make -j5

# Enjoy
./src/addhoursandminutes
```

We include a script, **buildscript-linux-debug.sh** that will build a debug
binary of **Add Hours and Minutes** with LLVM's address-sanitizer and undefined-sanitizer
included. The CLANG compiler set must be available.

```shell
# Go to the main directory
cd <wherever you git cloned the directory>/enroute

# Build. This will cread a directory 'build-debug' and create the binary there
./buildscript-linux-debug.sh

# Run the binary, with memory leak detection disabled
export ASAN_OPTIONS=detect_leaks=0
./build-debug/src/enroute
```

### 1.2 Building an Android app

The author uses Qt Creator to build Android apps.

### 1.3 Dependencies

* **Qt development libraries**, version ≥ 5.12.

* **CMake**, version ≥ 3.13 for the desktop app.


# 2. Other cmake targets

## 2.1 Target: generatedSources

This subdirectories of generatedSources contain source files that have been
generated from other sources, for instance icons in PNG format that have been
generated from scalable vector graphics. We include these generated sources in
our GIT repository because the tools required to build them are not universally
available on all platforms.

There exists a special CMake target, **generatedSources** that re-builds the
source files in this directory.
