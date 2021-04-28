The steps to build the MOTIS distribution you can also download can found be [here](https://github.com/motis-project/motis/blob/master/.github/workflows/unix.yml).


***

Requirements:

- A recent C++ compiler: Either [Clang](https://llvm.org/) 11 (or newer) or GCC 10 (or newer)
- CMake 3.16 (or newer): [cmake.org](https://cmake.org/download/) ([Ubuntu APT Repository](https://apt.kitware.com/))
- Ninja: [ninja-build.org](https://ninja-build.org/)
- Git

*Note*: Unix Makefiles are not working. Please use Ninja to build.

**Build MOTIS using the command line**:

```sh
git clone git@github.com:motis-project/motis.git
cd motis
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -GNinja ..
ninja
```

Make sure the right compiler is used, e.g. by setting `CC` and `CXX` environment variables or using [toolchain files](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) if it is not the system default compiler.
