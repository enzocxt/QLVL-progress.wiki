#### results
time cost of saving large numpy ndarray (_.npy_ file): `20,000 X 20,000 matrix (3.0G): 8.5s`.  
time cost of packaging _npy_file and json meta data file: `3.0G npy file: 8.1s`.  
time cost of zipping (compressing) _npy_ file and json meta data file: `3.0G npy file: 200s`.  
So, time complexities of saving a large numpy matrix and zipping a large numpy matrix are the same. It is possible to zip xxx.matrix.npy and xxx.matrix.meta into one zip file, for simplicity.  
