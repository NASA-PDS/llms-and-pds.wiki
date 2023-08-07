**Glove (Global Vectors for Word Representation)**

Glove is designed to learn distributed representations (embeddings) of words in a continuous vector space. Glove embeddings have been widely used in a range of NLP applications including text classification, information retrieval, sentiment analysis, and machine translation. Glove leverages the global word co-occurrence statistics from a large corpus to learn word embeddings. This allows Glove to capture semantic relationships between words based on their co-occurrence patterns, such as synonymous words appearing in similar contexts. 


***

After the words were embedded, the researcher was able to find the semantic similarity between the two PDS4 Labels and Search Terms, directly dealing with Cassini and Insight missions. The results were the following:

| Search Terms     |   Cassini |   Insight |
|:-----------------|----------:|----------:|
| soccer           | 0.271775  | 0.317055  |
| saturn           | 0.999999  | 0.447228  |
| cassini          | 1         | 0.406358  |
| casinni          | NIM       | NIM       |
| huygens          | nan       | nan       |
| orbiter          | 0.546556  | 0.336029  |
| rss              | 1         | 0.756552  |
| ionospheric      | 1         | 0.447844  |
| ionosphere       | 1         | 0.351573  |
| electron density | 1         | 0.429293  |
| insight          | 1         | 0.533885  |
| context camera   | 0.496282  | 1         |
| camera           | 1         | 1         |
| mars             | 0.508068  | 1         |
| image            | 0.327575  | 0.999999  |


**Analysis**


***

**References**

Manning, C., Socher, R., Pennington, J. (2014). GloVe: Global Vectors for Word Representation. Association for Computational Linguistics. https://aclanthology.org/D14-1162.pdf