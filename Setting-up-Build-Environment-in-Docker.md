## Introduction
Docker is an open source containerization platform. It enables developers to package applications into containers—standardized executable components combining application source code with the operating system (OS) libraries and dependencies required to run that code in any environment.

## Obtaining Docker images
There are now official Docker images that can be used to compile the firmware, available in the [am-buildtools](https://github.com/Asuswrt-Merlin/am-buildtools) repository, alongside various utility scripts to make it easier to use.  You can build your own images from the provided Dockerfile, or pull prebuilt images from https://github.com/Asuswrt-Merlin/am-buildtools/pkgs/container/fw-build.

Note that there are two separate images: 20.04, and 22.04.  Firmwares based on SDK 6.2.0 and newer (like the RT-BE92U starting with 3006.102.10) need the Ubuntu 22.04 version, while all other firmwares on SDK 5.02/5.04 need the Ubuntu 20.04 version.

For more details, consult the documentation on how to set it up and use it is available in that repository.
