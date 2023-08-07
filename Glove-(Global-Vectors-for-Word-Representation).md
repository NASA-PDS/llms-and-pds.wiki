**Glove (Global Vectors for Word Representation)**

Glove is designed to learn distributed representations (embeddings) of words in a continuous vector space. Glove embeddings have been widely used in a range of NLP applications including text classification, information retrieval, sentiment analysis, and machine translation. Glove leverages the global word co-occurrence statistics from a large corpus to learn word embeddings. This allows Glove to capture semantic relationships between words based on their co-occurrence patterns, such as synonymous words appearing in similar contexts. 


***

After the words were embedded, the researcher was able to find the semantic similarity between the two PDS4 Labels and Search Terms, directly dealing with Cassini and Insight missions. The results were the following:

| Search Terms     | Cassini    | Insight    |
|:-----------------|:-----------|:-----------|
| soccer           | 0.27177536 | 0.31705478 |
| saturn           | 0.99999994 | 0.44722846 |
| cassini          | 1.0        | 0.40635788 |
| casinni          | NIM        | NIM        |
| huygens          | 0.5465561  | 0.33602884 |
| orbiter          | 1.0000001  | 0.7565523  |
| rss              | 1.0000001  | 0.44784412 |
| ionospheric      | 1.0        | 0.3515733  |
| ionosphere       | 1.0000001  | 0.42929316 |
| electron density | 1.0000001  | 0.5338855  |
| insight          | 0.49628216 | 1.0        |
| context camera   | 1.0        | 1.0000001  |
| camera           | 0.5080684  | 1.0000001  |
| mars             | 0.3275746  | 0.99999994 |
| image            | 0.4615137  | 0.99999994 |

**Analysis**


***

**References**

Manning, C., Socher, R., Pennington, J. (2014). GloVe: Global Vectors for Word Representation. Association for Computational Linguistics. https://aclanthology.org/D14-1162.pdf