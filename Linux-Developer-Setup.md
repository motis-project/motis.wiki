The steps to build the MOTIS distribution you can also download can found be [here](https://github.com/motis-project/motis/blob/master/.github/workflows/linux.yml).


***


On Linux, there are different options. Either you install every dependency into your system or you use the Docker container that is also used for CI builds.

**Docker**:

Tested with Ubuntu 18.04.

  - Install Docker from [docker.com](https://docs.docker.com/engine/install/).
  - Install Git: `sudo apt install git`
  - `git clone git@github.com:motis-project/motis.git`
  - `cd motis`

Build:

    docker run \              
      -v "$PWD:/repo" \
      -e CCACHE_DIR=/repo/ccache \
      --rm motisproject/cpp-build:latest \
      bash -c "ccache -z && cmake-ccache-clang-9 -DCMAKE_BUILD_TYPE=Release /repo && ninja motis && cp motis /repo && ccache -s"

You should have the MOTIS binary now in the "motis" folder.

**Directly**:

Execute the steps from the [Dockerfile](https://github.com/motis-project/docker/blob/master/Dockerfile) manually. This installs all dependencies. You need to download the [binaries](https://github.com/motis-project/docker/tree/master/blob) manually.

  - `git clone git@github.com:motis-project/motis.git`
  - `cd motis`
  - `mkdir build && cd build`
  - `cmake -DCMAKE_BUILD_TYPE=Release -GNinja ..`
  - `ninja`

This builds the MOTIS binary.

*Node: Unix Makefiles are not working. Please use Ninja to build.*