When writing changes to any `.pyx` files, running Cython and compiling the obtained C++ files is required.

To do this, type `python setup.py build_ext --inplace` in a terminal from the root of the package.

Compilation requires to have a compiler installed on your machine(GCC/G++ on Linux/OSX and Visual Studio Tools on Windows).