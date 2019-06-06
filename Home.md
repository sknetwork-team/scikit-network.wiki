Scikit-Network is an open-source python package created at [LINCS](https://www.lincs.fr/).

You are very welcome to participate and add your own graph algorithms.

We just ask you to follow some guidelines:

### Getting Started
[A toy package](https://my-toy-package.readthedocs.io/en/latest/) by François Durand

### Allowed external dependencies
* [NumPy](http://www.numpy.org/)
* [SciPy](https://www.scipy.org/)
* [Numba](https://numba.pydata.org/) 

### Coding style
* Object oriented programming with [Scikit-learn](https://scikit-learn.org/stable/index.html) style: an algorithm is a class with a *fit* method.
* [PEP8](https://www.python.org/dev/peps/pep-0008/) coding style (it is recommended to use [Pycharm Community](https://www.jetbrains.com/pycharm/) as an IDE)
* Explicit variable names: *graph*, *node*, *edge*, *adjacency_matrix* or *adj_matrix*, *source*, *target*, *edge_weights*...
* [NumPy docstring](https://numpydoc.readthedocs.io/en/latest/format.html)

Function or class description should begin with a imperative form or a noun.

> Cluster nodes of the graph.<br>
> node_weights: np.ndarray(dtype=float)<br>
> vector of node weights

* Reference style: [APA](https://en.wikipedia.org/wiki/APA_style)

> Blondel, V. D., Guillaume, J. L., Lambiotte, R., & Lefebvre, E. (2008). Fast unfolding of communities in large networks. Journal of statistical mechanics: theory and experiment.