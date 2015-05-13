As input a network expects a feature vector representation of the data.
Feature vectors are produced by a list of feature extractors.
A feature extractor is defined by a class that inherits from the abstract class ``Extractor`` with the following interface:

    class Extractor(object):
       def extract(self, tokens)
       def lookup(self, feature)
       def save(self, file)
       def load(self, file)

Method ``extract``, applied to a list of tokens, extracts features from each token and returns a list of IDs for those features. The argument is a list of tokens rather than a single token, since features might depend on consecutive tokens. For instance a gazetteer extractor needs to look at a sequence of tokens to determine whether they are mentioned in its dictionary.
Method ``lookup`` returns the vector of weights for a given feature.
Methods ``save``/``load`` allow saving and reloading the ``Extractor`` data to/from disk.

Currently available Extractors include:
* ``Embeddings`` extractor, returns the word embedding for the tokens
* ``CapsExtractor``, extracts capitalization features from tokens
* ``PrefixExtractor``, adds a feature representing whether the token prefix is present in a common list of prefixes
* ``SuffixExtractor``, extract a feature representing whether the token has a suffix present in a list of common suffixes
* ``GazetteerExtractor``, extractor for dealing with the gazetteers typically used in a NER.


