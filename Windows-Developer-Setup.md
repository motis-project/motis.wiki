The steps to build the MOTIS distribution you can also download can be found [here](https://github.com/motis-project/motis/blob/master/.github/workflows/windows.yml).


***


In the following, we list requirements and a download link. There may be other sources (like package managers) to install these.

  - CMake 3.16 (or newer): [cmake.org](https://cmake.org/download/)
  - Git: [git-scm.com](https://git-scm.com/download/win)
  - Visual Studio 2019 or at least "Build Tools for Visual Studio 2019": [visualstudio.microsoft.com](https://visualstudio.microsoft.com/de/downloads/)
  - Ninja: [ninja-build.org](https://ninja-build.org/)


## Build MOTIS using the command line

Start menu -> `Visual Studio 2019` -> `x64 Native Tools Command Prompt for VS 2019`, then enter:

```bat
git clone "git@github.com:motis-project/motis.git"
cd motis
mkdir build
cd build
cmake -GNinja -DCMAKE_BUILD_TYPE=Release ..
ninja
```

## Build MOTIS using CLion

Make sure that the architecture is set to `amd64` (Settings -> `Build, Execution, Deployment` -> `Toolchains`).

