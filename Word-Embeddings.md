_Word embeddings_ provide a dense vector representation of syntactic/semantic aspects of a word, which can be learned from unannotated plain text.

For example you can use the plain text extracted from a Wikipedia dump using [WikiExtractor](https://github.com/attardi/wikiextractor).

`DeepNL` provides three methods for creating word embeddings:

1. Collobert&Weston [1], through the script `dl-words.py`
2. Hellinger PCA [2], through the script `dl-words-pca.py`
3. Sentiment Specific Word Embeddings, through the script `dl-sentiwords.py`

# Usage

See the corresponding pages:

* [[C&W|Neural-Language-Model]]
* [[Hellinger PCA|Hellinger-PCA]]
* [[Sentiment Specific Word Embeddings|Sentiment-Specific-Word-Embeddings]]

# References

1. Collobert, R., Weston, J., Bottou, L., Karlen, M., Kavukcuoglu, K., & Kuksa, P. (2011). [Natural language processing (almost) from scratch](http://jmlr.csail.mit.edu/papers/volume12/collobert11a/collobert11a.pdf). The Journal of Machine Learning Research, 12, 2493-2537.
2. Lebret, Rémi, and Ronan Collobert. (2014). Word Embeddings through Hellinger PCA. EACL 2014: 482.
3. Attardi, Giuseppe. (2015). [Representation of Word Sentiment, Idioms and Senses](http://ceur-ws.org/Vol-1404/paper_21.pdf). Proc. of 6th Italian Information Retrieval Workshop (IIR 2015). Cagliari.


