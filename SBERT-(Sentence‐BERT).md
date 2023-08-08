**SBERT**

Sentence-BERT or SBERT is a variant of BERT, a powerful natural language processing NLP model developed by Google. SBERT is specifically designed for generating sentence-level embeddings. This pre-trained embedding model captures the semantic meaning of sentences, which is useful for tasks like semantic similarity, sentence classification, clustering, and information retrieval. SBERT is known for its high-quality sentence embeddings, making it useful for understanding sentence-level semantics that would be used for search engines and question answering systems.

Examples of English string (Sentence) produced from PDS created tokenizer:

version_id title Saturn Ionosphere Observations
Science_Facets domain Atmosphere
Investigation_Area name Cassini


***

After the sentences were embedded, the researcher was able to find the semantic similarity between the two PDS4 Labels and Search Terms, directly dealing with Cassini and Insight missions. The results were the following:

| Search Terms     |   Cassini |   Insight |
|:-----------------|----------:|----------:|
| soccer           |  0.184591 |  0.240795 |
| saturn           |  0.67166  |  0.50738  |
| cassini          |  0.67979  |  0.284549 |
| casinni          |  0.280373 |  0.184423 |
| huygens          |  0.304686 |  0.203581 |
| orbiter          |  0.486794 |  0.486794 |
| rss              |  0.495281 |  0.257901 |
| ionospheric      |  0.595622 |  0.389304 |
| ionosphere       |  0.628993 |  0.365496 |
| electron density |  0.851518 |  0.203465 |
| insight          |  0.177525 |  0.461001 |
| context camera   |  0.217207 |  0.59606  |
| camera           |  0.213946 |  0.488795 |
| mars             |  0.444122 |  0.628137 |
| image            |  0.269062 |  0.425271 |

For this model, we were also able to embed tokenized words (instead of sentences) and the researcher found the cosine similarity between the PDS4 labels and search terms the results were:

Examples of word produced from PDS created tokenizer to be fed into Glove:

['pds', 'context', 'instrument', 'referencetype', 'earth', 'sun', object length']

 Search Terms     |   Cassini |   Insight |
|:-----------------|----------:|----------:|
| soccer           |  0.431257 |  0.431257 |
| saturn           |  1        |  0.628034 |
| cassini          |  1        |  0.38663  |
| casinni          |  0.486425 |  0.433576 |
| huygens          |  0.320076 |  0.320076 |
| orbiter          |  1        |  0.605067 |
| rss              |  1        |  0.399924 |
| ionospheric      |  1        |  0.475595 |
| ionosphere       |  1        |  0.471623 |
| electron density |  0.704401 |  0.327628 |
| insight          |  0.464271 |  1        |
| context camera   |  0.554566 |  0.640904 |
| camera           |  0.438336 |  1        |
| mars             |  0.690526 |  1        |
| image            |  0.492716 |  1        |

**Analysis**
Researchers were able to embed both sentences and words with the SBERT model. From the data, it was gathered that embedded and tokenized words found higher semantic similarity than the embedded and tokenized sentences. In the future, we would need to focus on the tokenization and embedding of sentences due to context being lost when words are just tokenized. The semantic similarity of the sentences made no good results. In the future, PDS would need to find a better tokenization standard for tokenizing XML data into sentences. As it stands, the user would not be able to find any good results when entering search terms attempting to quickly find PDS data. The words were able to come with good results at no surprise. In the future, a combination of tokenized words, sentences, and phrases may be necessary to get a desired result. 

***

**References**

Reimers, N., Gurevych, I. (2019). Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks. Computation and Language. https://doi.org /10.48550/arXiv.1908.10084



 