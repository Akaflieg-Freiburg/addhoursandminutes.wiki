For the developer's convenience, there are several script that help to compile **Add Hours and Minutes** for various platforms.

## buildscript-linux-debug.sh

We include a script, **buildscript-linux-debug.sh** that will build a debug
binary of **enroute** with LLVM's address-sanitizer and undefined-sanitizer
included. The CLANG compiler set must be available.

```shell
# Go to the main 'enroute' directory
cd <wherever you git cloned the directory>/enroute

# Build. This will cread a directory 'build-debug' and create the binary there
./buildscript-linux-debug.sh

# Run the binary, with memory leak detection disabled
export ASAN_OPTIONS=detect_leaks=0
./build-debug/src/enroute
```

## buildscript-webasm-release.sh

This script builds **Add Hours and Minutes** for Webasm in **Release mode**. The script is meant to be run on a linux host. It expects that the current working directory is the root of the source tree (= the same place where the script resides).  The script will create a directory **build-android-debug** where compilation takes place and where the binaries will be placed.

### Environment variables 

#### Mandatory variables

It also expects that the following environment variables are set.

* **Qt5_DIR_WASM** full path to a binary installation of Qt for WebAssembly

* **EMSDK** full path to an installation of emsdk, where a compiler version compatible with Qt needs to be installed and activated

#### Sample values

On the author's machine, the following variables are set in **.bashrc**.

    export Qt5_DIR_WASM=$HOME/Software/buildsystems/Qt/5.15.0/wasm_32
    export EMSDK=$HOME/Software/buildsystems/emsdk
