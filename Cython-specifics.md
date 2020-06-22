# Cython usage

[Cython](https://cython.readthedocs.io/en/latest/) makes it possible to generate C/C++ code from Python-like syntax (in `.pyx` files). It is thus not necessary for the user to have Cython on their machine as long as their platform has wheels available for it (ie. skn can be pip installed). In case no wheel is available (and for developers), installing from source code requires Cython and a C/C++ compiler.

## Cython compilation with Linux

Make sure you have the g++ package installed : `sudo apt-get install g++`.

## Cython compilation with Windows

Make sure you have the Visual Studio Tools installed (the link is given in the error if it is not present).

# Generating C code with Cython and compiling it

When writing changes to any `.pyx` files, running Cython and compiling the obtained C++ files is required.

To do this, type `python setup.py build_ext --inplace` in a terminal from the root of the package.

Compilation requires to have a compiler installed on your machine (GCC/G++ on Linux/OSX and Visual Studio Tools on Windows).

# Parallelization

Cython-based parallelisation relies on [OpenMP](https://www.openmp.org). Most Linux installations ship with compatible compilers. MacOS requires additional installations (see relevant links [here](https://stackoverflow.com/questions/43555410/enable-openmp-support-in-clang-in-mac-os-x-sierra-mojave?rq=1) and [here](https://stackoverflow.com/questions/41292059/compiling-cython-with-openmp-support-on-osx)). Windows seems a bit trickier as no free OpenMP-compatible compiler is available at the moment.

# Standard libraries from C/C++

Some elements of the standard libraries can be found in Cython, see [this](https://github.com/cython/cython/tree/master/Cython/Includes/libc) and [this](https://github.com/cython/cython/tree/master/Cython/Includes/libcpp).