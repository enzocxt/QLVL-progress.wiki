[Word2Vec](https://radimrehurek.com/gensim/models/word2vec.html#gensim.models.word2vec.Word2Vec)

[KeyedVectors/Word2VecKeyedVectors](https://radimrehurek.com/gensim/models/keyedvectors.html#gensim.models.keyedvectors.KeyedVectors)

## any2utf8 & any2unicode
[any2utf8()](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/utils.py)  
Convert a unicode or bytes string in the given encoding into a utf8 bytestring.

[any2unicode](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/utils.py)  
Convert `text` (bytestring in given encoding or unicode) to unicode.

## class Word2VecKeyedVectors(vector_size)
### add(entities, weights, replace=False)
Append entities and theirs vectors in a manual way. If some entity is already in the vocabulary, the old vector is kept unless replace flag is True.

Parameters:	
* entities (list of str) – Entities specified by string ids.
* weights ({list of numpy.ndarray, numpy.ndarray}) – List of 1D np.array vectors or a 2D np.array of vectors.
* replace (bool, optional) – Flag indicating whether to replace vectors for entities which already exist in the vocabulary, if True - replace vectors, otherwise - keep old vectors.
### cosine_similarities(vector_1, vectors_all)
Compute cosine similarities between one vector and a set of other vectors.

Parameters:	
* vector_1 (numpy.ndarray) – Vector from which similarities are to be computed, expected shape (dim,).
* vectors_all (numpy.ndarray) – For each row in vectors_all, distance from vector_1 is computed, expected shape (num_vectors, dim).
### distance(w1, w2)
Compute cosine distance between two words. Calculate 1 - similarity().

Parameters:	
* w1 (str) – Input word.
* w2 (str) – Input word.

Returns: Distance between w1 and w2.  
Return type: float  
## distances(word_or_vector, other_words=())
Compute cosine distances from given word or vector to all words in other_words. If other_words is empty, return distance between word_or_vectors and all words in vocab.

Parameters:	
* word_or_vector ({str, numpy.ndarray}) – Word or vector from which distances are to be computed.
* other_words (iterable of str) – For each word in other_words distance from word_or_vector is computed. If None or empty, distance of word_or_vector from all words in vocab is computed (including itself).

Returns: Array containing distances to all words in other_words from input word_or_vector.  

Return type: numpy.array  
Raises:	KeyError – If either word_or_vector or any word in other_words is absent from vocab.  
### get_vector(word)
### index2entity
### most_similar(positive=None, negative=None, topn=10, restrict_vocab=None, indexer=None)
Find the top-N most similar words. Positive words contribute positively towards the similarity, negative words negatively.

This method computes cosine similarity between a simple mean of the projection weight vectors of the given words and the vectors for each word in the model. The method corresponds to the word-analogy and distance scripts in the original word2vec implementation.

Parameters:	
* positive (list of str, optional) – List of words that contribute positively.
* negative (list of str, optional) – List of words that contribute negatively.
* topn (int, optional) – Number of top-N similar words to return.
* restrict_vocab (int, optional) – Optional integer which limits the range of vectors which are searched for most-similar values. For example, restrict_vocab=10000 would only check the first 10000 word vectors in the vocabulary order. (This may be meaningful if you’ve sorted the vocabulary by descending frequency.)

Returns: Sequence of (word, similarity).  

Return type: list of (str, float)  
### n_similarity(ws1, ws2)
Compute cosine similarity between two sets of words.

Parameters:	
ws1 (list of str) – Sequence of words.
ws2 (list of str) – Sequence of words.

Returns: Similarities between ws1 and ws2.  

Return type: numpy.ndarray  
### rank(entity1, entity2)
Rank of the distance of entity2 from entity1, in relation to distances of all entities from entity1.
### similar_by_vector(vector, topn=10, restrict_vocab=None)
Find the top-N most similar words by vector.

Parameters:	
* vector (numpy.array) – Vector from which similarities are to be computed.
* topn ({int, False}, optional) – Number of top-N similar words to return. If topn is False, similar_by_vector returns the vector of similarity scores.
* restrict_vocab (int, optional) – Optional integer which limits the range of vectors which are searched for most-similar values. For example, restrict_vocab=10000 would only check the first 10000 word vectors in the vocabulary order. (This may be meaningful if you’ve sorted the vocabulary by descending frequency.)

Returns: Sequence of (word, similarity).

Return type: list of (str, float)
### similar_by_word(word, topn=10, restrict_vocab=None)
Find the top-N most similar words.

Parameters:	
* word (str) – Word
* topn ({int, False}, optional) – Number of top-N similar words to return. If topn is False, similar_by_word returns the vector of similarity scores.
* restrict_vocab (int, optional) – Optional integer which limits the range of vectors which are searched for most-similar values. For example, restrict_vocab=10000 would only check the first 10000 word vectors in the vocabulary order. (This may be meaningful if you’ve sorted the vocabulary by descending frequency.)

Returns: Sequence of (word, similarity).

Return type: list of (str, float)

### similarity(w1, w2)
Compute cosine similarity between two words.

Parameters:	
* w1 (str) – Input word.
* w2 (str) – Input word.

Returns: Cosine similarity between w1 and w2.

Return type: float

### similarity_matrix(dictionary, tfidf=None, threshold=0.0, exponent=2.0, nonzero_limit=100, dtype=<type 'numpy.float32'>)
Construct a term similarity matrix for computing Soft Cosine Measure.

This creates a sparse term similarity matrix in the scipy.sparse.csc_matrix format for computing Soft Cosine Measure between documents.

Parameters:	
* dictionary (Dictionary) – A dictionary that specifies a mapping between words and the indices of rows and columns of the resulting term similarity matrix.
* tfidf (gensim.models.tfidfmodel.TfidfModel, optional) – A model that specifies the relative importance of the terms in the dictionary. The rows of the term similarity matrix will be build in a decreasing order of importance of terms, or in the order of term identifiers if None.
* threshold (float, optional) – Only pairs of words whose embeddings are more similar than threshold are considered when building the sparse term similarity matrix.
* exponent (float, optional) – The exponent applied to the similarity between two word embeddings when building the term similarity matrix.
* nonzero_limit (int, optional) – The maximum number of non-zero elements outside the diagonal in a single row or column of the term similarity matrix. Setting nonzero_limit to a constant ensures that the time complexity of computing the Soft Cosine Measure will be linear in the document length rather than quadratic.
dtype (numpy.dtype, optional) – Data-type of the term similarity matrix.

Returns: Term similarity matrix.

Return type: scipy.sparse.csc_matrix

