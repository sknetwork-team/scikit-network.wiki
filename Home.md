Scikit-Network is an open-source python package created at [LINCS](https://www.lincs.fr/).

You are very welcome to participate and add your own graph algorithms.

We just ask you to follow some guidelines:

### Allowed external dependencies
* [NumPy](http://www.numpy.org/)
* [SciPy](https://www.scipy.org/)
* [Cython](https://cython.org/) 

### Coding style
* Object oriented programming with [Scikit-learn](https://scikit-learn.org/stable/index.html) style: an algorithm is a class with a *fit* method.
* [PEP8](https://www.python.org/dev/peps/pep-0008/) coding style (it is recommended to use [Pycharm Community](https://www.jetbrains.com/pycharm/) as an IDE)
* Explicit variables (e.g., *adjacency*, *biadjacency*, *labels*) except number of nodes (*n*) and node indices (*i,j*)

### Documentation
* [NumPy docstring](https://numpydoc.readthedocs.io/en/latest/format.html)

> labels: np.ndarray

* The **description** of each function or class should begin with a verb (imperative form) or a noun.

> Cluster nodes of the graph.

* The description of each function or class should include an **example**, in the following form:

> imports<br>
> algo<br>
> data<br>
> output

* Reference style: [APA](https://en.wikipedia.org/wiki/APA_style)

> Blondel, V. D., Guillaume, J. L., Lambiotte, R., & Lefebvre, E. (2008). Fast unfolding of communities in large networks. Journal of statistical mechanics: theory and experiment.

### Tests

* Each function or class must be tested.

### Tutorials

* The main modules should be illustrated by a **Jupyter notebook**.

### Notice

Note that throughout the Wiki, some commands use `python` and `pip` but, depending on your machine's configuration, you might have to use `python3` and `pip3`.