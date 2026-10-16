Our algorithms typically take as entry the adjacency matrix of a graph in the sparse [CSR format](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csr_matrix.html) of Scipy.

It is useful to understand how this format works in order to code basic graph routines:

Assume you have instanciated a csr_matrix A representing the adjacency of the graph G = (V, E) with the usual triplet of _np.ndarray_:
* `row = np.array([...])` of length |E|,
* `col = np.array([...])` of length |E|,
* `data = np.array([...])` of length |E|,

such that for any _k_ `A[row[k], col[k]] = data[k]`.

The csr_matrix has instanciated three main attributes:
* `indptr = np.array([...])` of length |V|+1,
* `indices = np.array([...])` of length |E|,
* `data = np.array([...])` of length |E|.

_indices_ and _data_ have the same elements as the arguments _col_ and _data_ but sorted such that:
* `indices[indptr[i]:indptr[i+1]]` are the neighbors of node _i_,
* `data[indptr[i]:indptr[i+1]]` are the weights of the corresponding edges.