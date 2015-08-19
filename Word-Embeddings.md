_Word embeddings_ provide a dense vector representation of syntactic/semantic aspects of a word, which can be learned from unannotated plain text.

For example you can use the plain text extracted from a Wikipedia dump using [WikiExtractor](https://github.com/attardi/wikiextractor).

`DeepNL` provides two methods for creating word embeddings:

1. Collobert&Weston ([[1|1]]), through the script `dl-words.py`
2. Hellinger PCA ([[2|2]]), through the script `dl-words-pca.py`

# Usage

See the corresponding pages:

* [C&W](Neural Language Model)
* [Hellinger PCA](Hellinger PCA)

# References

Lebret, Rémi, and Ronan Collobert. "Word Embeddings through Hellinger PCA." EAC\
L 2014 (2014): 482.


