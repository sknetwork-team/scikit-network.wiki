Because the package depends on Cython which generates C++ files that need, in turn, to be compiled before used; the wheels (pre-compiled distribution of the package) become dependent on the platform (essentially which OS and which CPU) and the Python version.

In order to provide wheels to as many users as possible (so as to avoid the need to compile C++ or run Cython before using the package), they need to be built with each desired specifications.

* For Linux platforms, we use [Manylinux](https://github.com/pypa/manylinux) which provides Docker images for building wheels compatible with most Linux distros. The script specifying these builds is found at `./travis/build-wheels.sh`.