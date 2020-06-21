## 1. Compilation

### 1.1 Standard compilations

**Add Hours and Minutes** is a small Qt application that can be build on a standard Linux system. The build relies on **cmake**. The author uses Fedora Linux. Builds on Windows or MacOS hosts has never been attempted.

On a standard Linux system, the following commands will build a desktop version of the app. The commands produce a single binary at **./src/addhoursandminuts** that links to Qt dynamically, but contains all the data required to run.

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

### 1.2 Webassembly platforms notes

As of the time of writing (Jun20), it seems that Qt does not support compilation for the webassembly platform with cmake. As a temporary workaround, cmake configures a qmake file, **src/addhoursandminites.pro**, that can be used to build the app for webassembly.


## 2. Other cmake targets

### 2.1 Target: generatedSources

This subdirectories of generatedSources contain source files that have been
generated from other sources, for instance icons in PNG format that have been
generated from scalable vector graphics. We include these generated sources in
our GIT repository because the tools required to build them are not universally
available on all platforms.

There exists a special CMake target, **generatedSources** that re-builds the
source files in this directory.

### 2.2 Target: flatpak

This creates two files in the directory packaging/flatpak that are ready to be uploaded to flathub.

- A flatpak build manifest: **de.akaflieg_freiburg.cavok.add_hours_and_minutes.json**

- A tar.gz file containing the complete source tree: **addhoursandminutes-x.y.z.tar.gz**


### 2.3 Target: flatpak-binary

This builds the target "flatpak", and then uses flatpak-builder to create a flatpak binary that can be run and installed. The command required to run the app will be shown once the binary has been created successfully.

**WARNING:** The target uses the **flatpak** command to download and install an appropriate version of **org.kde.Sdk** in the user's account. This is a big download that might duplicate a system-wide installation.


### 2.4 Target: publish-to-flathub

This builds the target "flatpak-binary", and then upload all relevant files to flathub.org, where flathub will publish them. This target makes assumptions about the file system layout, requires access to the GIT repository at flathub, and is not expect to work anywhere except on the author's own machine.

