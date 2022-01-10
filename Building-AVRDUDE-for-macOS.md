## Prerequisites

The following things are needed to build AVRDUDE on MacOS:

* A C compiler; either full XCode, or the XCode Command Line tools
* git, cmake, hidapi, libftdi1, libusb, libelf;
  they can be installed e.g. from Mac Ports using

```console
port install git cmake flex bison \
  hidapi libftdi1 libusb libelf
```

## Build Instructions

To build AVRDUDE for macOS using Mac Ports, run the following commands:

```console
git clone https://github.com/avrdudes/avrdude
cd avrdude/src
cmake -DCMAKE_C_FLAGS=-I/opt/local/include -DCMAKE_EXE_LINKER_FLAGS=-L/opt/local/lib -DCMAKE_BUILD_TYPE=Release -B build_macos
cmake --build build_macos
```

To build AVRDUDE for macOS using Mac Brew, run the following commands:

```console
git clone https://github.com/avrdudes/avrdude
cd avrdude/src
cmake -DCMAKE_C_FLAGS=-I/usr/local/include -DCMAKE_EXE_LINKER_FLAGS=-L/usr/local/Cellar -DCMAKE_BUILD_TYPE=Release -B build
cmake --build build_macos
```

## Installation

To install a local build on your system, run the following commands:

```console
sudo cmake --build build_macos --target install
```
