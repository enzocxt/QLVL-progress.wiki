## Compute distance
### sklearn.metrics.pairwise_distances
Although sklearn method is faster, there is more details in scipy method ([reference](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.cdist.html#scipy.spatial.distance.cdist)).

For a 1000 X 10000 dimensions (ppmi) sparse matrix, it is faster if the input is a numpy.ndarray.
```
# ppmimx.toarray()
40.2 ms ± 421 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
# use numpy.ndarray as input
723 ms ± 80.3 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
# use sparse.csr_matrix as input
1.96 s ± 59.8 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```
For a 10000 X 10000 dimensions (ppmi) sparse matrix:
```
# ppmimx.toarray()
375 ms ± 25.7 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
# use numpy.ndarray as input
1min 14s ± 1.1 s per loop (mean ± std. dev. of 7 runs, 1 loop each)
```
Since the column size is the same, 10000, the second time cost is about 10 * 10 times of the first time cost.