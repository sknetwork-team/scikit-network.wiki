## Installation

To install the current sknetwork package (i.e. the one being developed on your machine and not yet released), move to your local folder for scikit-network and run `pip install .`. Note that this installs scikit-network as you would from PyPI and thus replaces any previous install. You can always remove that version using `pip uninstall scikit-network`.


## Cython compilation with linux

Make sure you have the g++ package installed : `sudo apt-get install g++`.

## Setting up your environment

To have a clean setup, you might want to setup a virtual environment for the package. In PyCharm, go to the Preferences/Parameters > Project Interpreter > click on the wheel > Add > create an env (Python 3.6 and up). Remember to install the requirements afterwards (`pip install -r requirements_dev.txt`).