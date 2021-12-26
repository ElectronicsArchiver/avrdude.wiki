## Prerequisites

On FreeBSD, you can normally install AVRDUDE through the ports subsystem, as `devel/avrdude`.

To build AVRDUDE yourself for FreeBSD, you need to install the following packages:

```console
pkg install cmake libftdi hidapi
```

## Build Instructions

To build AVRDUDE for FreeBSD, run the following commands:

```console
git clone https://github.com/avrdudes/avrdude
cd avrdude/src
cmake -DCMAKE_C_FLAGS=-I/usr/local/include -DCMAKE_EXE_LINKER_FLAGS=-L/usr/local/lib -DCMAKE_BUILD_TYPE=Release -B build_freebsd
cmake --build build_freebsd
```

## Installation

To install a local build on your system, run the following commands:

```console
sudo cmake --build build_freebsd --target install
```
