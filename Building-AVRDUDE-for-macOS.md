## Prerequisites

To build AVRDUDE for macOS, you need to install the following packages:

```console
brew install cmake flex bison libelf libusb libftdi hidapi
```

## Build Instructions

To build AVRDUDE for macOS, run the following commands:

```console
git clone https://github.com/avrdudes/avrdude
cd avrdude/src
cmake -DCMAKE_C_FLAGS=-I/usr/local/include -DCMAKE_EXE_LINKER_FLAGS=-L/usr/local/Cellar -DCMAKE_BUILD_TYPE=Release -B build_macos
cmake --build build_macos
```

## Installation

To install a local build on your system, run the following commands:

```console
sudo cmake --build build_macos --target install
```
