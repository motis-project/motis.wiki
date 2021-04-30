The steps to build the MOTIS distribution you can also download can found be [here](https://github.com/motis-project/motis/blob/master/.github/workflows/unix.yml).


***

Requirements:

- A recent C++ compiler: Either [Clang](https://llvm.org/) 11 (or newer) or GCC 10 (or newer)
- CMake 3.16 (or newer): [cmake.org](https://cmake.org/download/) ([Ubuntu APT Repository](https://apt.kitware.com/))
- Ninja: [ninja-build.org](https://ninja-build.org/)
- Git

*Note*: Unix Makefiles are not working. Please use Ninja to build.

## Build MOTIS using the command line

```sh
git clone git@github.com:motis-project/motis.git
cd motis
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -GNinja ..
ninja
```

Make sure the right compiler is used, e.g. by setting `CC` and `CXX` environment variables or using [toolchain files](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) if it is not the system default compiler.

Example toolchain file (clang with libc++):

```cmake
# clang11-toolchain.cmake
set(CMAKE_C_COMPILER /usr/bin/clang-11)
set(CMAKE_CXX_COMPILER /usr/bin/clang++-11)

set(CMAKE_C_FLAGS "-fcolor-diagnostics" CACHE STRING "" FORCE)
set(CMAKE_CXX_FLAGS "-fcolor-diagnostics -stdlib=libc++" CACHE STRING "" FORCE)
```

```sh
cmake -DCMAKE_TOOLCHAIN_FILE=path/to/clang11-toolchain.cmake -DCMAKE_BUILD_TYPE=Release -GNinja ..
```

Example without toolchain file:

```sh
cmake \
  -DCMAKE_C_COMPILER=/usr/bin/clang -DCMAKE_CXX_COMPILER=/usr/bin/clang++ \
  -DCMAKE_CXX_FLAGS="-fcolor-diagnostics -stdlib=libc++" \
  -GNinja -DCMAKE_BUILD_TYPE=Release ..
````