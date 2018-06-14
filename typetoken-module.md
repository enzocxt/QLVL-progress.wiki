#### TokVecManager
`make_token_vector()`  
This method makes token vectors based on a second order collocate matrix and a token context weight matrix.  
1. The method first checks the Matrix types of these two matrices. The socc matrix should be a WCMatrix object. And the tc weight matrix should be a TCMatrix object.
2. Check the word list consistency of the featureDict of tc weight matrix and the wordDict of socc matrix.