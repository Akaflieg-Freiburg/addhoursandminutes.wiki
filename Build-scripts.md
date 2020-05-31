For the developer's convenience, there are several script that help to compile **Add Hours and Minutes** for various platforms.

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
