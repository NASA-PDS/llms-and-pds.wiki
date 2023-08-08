Wiki2Vec is a natural language processing technique for distributed representations of words. Wiki2Vec builds on the popular Word2Vec which is a popular embedding model for learning word embeddings from a large text corpora. It is also based on the Word2Vec skip-gram model that learns to predict neighboring words given each word in corpora. Wiki2Vec is a vector space, it is a model that captures relationships and similarities between words and entities. The embeddings are used for various tasks such as entity linking, named entity recognition, entity relatedness, and question answering.

Examples of words produced from PDS created tokenizer to be fed into Wiki2Vec:

['pds', 'context', 'instrument', 'referencetype', 'earth', 'sun', objectlength']



***


| Search Terms     | Cassini    | Insight    |
|:-----------------|:-----------|:-----------|
| soccer           | 0.37784123 | 0.4508011  |
| saturn           | 1.0        | 0.67866164 |
| cassini          | 1.0        | 0.6619328  |
| casinni          | NIM        | NIM        |
| huygens          | 0.6537399  | 0.6411508  |
| orbiter          | 1.0        | 0.86500156 |
| rss              | 1.0000001  | 0.5660705  |
| ionospheric      | 1.0        | 0.6641813  |
| ionosphere       | 0.99999994 | 0.6911686  |
| electron density | 1.0000001  | 0.7045567  |
| insight          | 0.58462083 | 0.99999994 |
| context camera   | 0.99999994 | 0.99999994 |
| camera           | 0.5541305  | 0.99999994 |
| mars             | 0.7524765  | 1.0        |
| image            | 0.5674547  | 1.0        |


**Analysis**

***

**References**

Yamada, I., Asai, A., Sakuma, J., Shindo, H., Takeda, H., Takefuji, Y., &amp; Matsumoto, Y. (2020). Wikipedia2Vec: An efficient toolkit for learning and visualizing the embeddings of words and entities from Wikipedia. Computation and Language. https://doi.org/10.48550/arXiv.1812.06280
