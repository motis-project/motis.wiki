## Windows Developer Setup

The steps to build the MOTIS distribution you can also download can be [here](https://github.com/felixguendling/motis/blob/master/.github/workflows/windows.yml).

In the following, we list requirements and a download link. There may be other sources (like package managers) to install these and other software (for example other archive tools than 7zip, other Git distributions, etc.).

  - 7zip: [7-zip.org](https://www.7-zip.org/)
  - Boost 1.72.0: [boost.org](https://dl.bintray.com/boostorg/release/1.72.0/source/boost_1_72_0.7z)
  - CMake 3.16: [cmake.org](https://cmake.org/download/)
  - Git: [git-scm.com](https://git-scm.com/download/win)
  - Visual Studio 2019 or at least "Build Tools for Visual Studio 2019": [visualstudio.microsoft.com](https://visualstudio.microsoft.com/de/downloads/)
  - zlib: [zlib.net](https://www.zlib.net/)

After you have installed 7zip, CMake, Git and Visual Studio listed above, follow these steps:

**Build zlib**:

  - Extract the zlib package to `C:\zlib-1.2.11`
  - Start the 64bit Developer Command Prompt
  - `cd C:\zlib-1.2.11`
  - `cmake -DCMAKE_BUILD_TYPE=Release .`
  - `cmake --build .`

**Build Boost**:

  - Extract Boost to `C:\boost_1_72_0` (other paths will work too - adjust in further instructions if you change it)
  - Start the 64bit Developer Command Prompt
  - `cd C:\boost_1_72_0`
  - `bootstrap`
  - `b2 --with-system --with-filesystem --with-chrono --with-thread --with-date_time --with-regex --with-filesystem --with-iostreams --with-program_options  threading=multi link=static runtime-link=static address-model=64 -s ZLIB_SOURCE=C:\zlib-1.2.11`

**Build MOTIS**:

  - `git clone git@github.com:motis-project/motis.git`
  - `cd motis`
  - `cmake -G "Visual Studio 16 2019" -A x64 -S . -B build`
  - `cmake --build build --config Release --target motis motis-test motis-itest path-prepare deps/ppr/ppr-preprocess deps/osrm-backend/osrm-extract deps/osrm-backend/osrm-contract deps/address-typeahead/at-example`

