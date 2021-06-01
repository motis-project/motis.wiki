The following options can be set to `ON` or `OFF` (e.g. `cmake ... -DMOTIS_WITH_WEBUI=ON ...`):

* `MOTIS_WITH_WEBUI` (default `OFF`): Enable the `motis-web-ui` target
* `MOTIS_AVX` (default `ON`): Enable AVX functions ([supported CPUs](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions#CPUs_with_AVX))
* `MOTIS_AVX2` (default `ON`): Enable AVX2 + FMA3 functions (supported CPUs: [AVX2](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions#CPUs_with_AVX2), [FMA3](https://en.wikipedia.org/wiki/FMA_instruction_set#CPUs_with_FMA3))
* `MOTIS_CUDA` (default `OFF`): Enable CUDA functions
* `MOTIS_LINT` (default `OFF`): Run clang-tidy with the compiler
* `MOTIS_DEBUG_SYMBOLS` (MSVC only, default `ON`): Generate debug symbols (for Debug and RelWithDebInfo builds)
* `NO_BUILDCACHE` (default `OFF`): Disable the integrated [BuildCache](https://github.com/mbitsnbites/buildcache)

The following options have string values:

* `MODULES` (default: all available modules): Select a list of modules to compile (e.g. `cmake ... -DMODULES="routing lookup" ...`)