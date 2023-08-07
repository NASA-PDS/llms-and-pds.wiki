**GPT2 (Generative Pre-Trained Transformer)**

GPT-2 is a large transformer-based model that is trained on a dataset of 8 million web pages. This successor to GPT was tasked with a simple objective, to predict the next word. GPT2 is able to form text generation and works well with semantic understanding. Semantic understanding guarantees that similar word or phrases will have similar vector representations. This better informed us when finding the semantic similarity between search terms and PDS4 labels. 

Examples of English string (words) produced from PDS created tokenizer:

['lidreference', 'urn', 'nasa', 'pds', 'context', 'instrument', 'referencetype', 'name', 'saturn', 'type', 'planet', 'internal reference', 'objectlength']

After the words were embedded, the researcher was able to find the semantic similarity between the two PDS4 Labels and Search Terms, directly dealing with Cassini and Insight missions. The results were the following:

| Search Terms     |   Cassini |   Insight |
|:-----------------|----------:|----------:|
| soccer           |  0.356832 |  0.343131 |
| saturn           |  1        |  0.325393 |
| cassini          |  1        |  0.348648 |
| casinni          |  0.365017 |  0.332456 |
| huygens          |  0.525434 |  0.526125 |
| orbiter          |  1        |  0.493483 |
| rss              |  1        |  1        |
| ionospheric      |  1        |  0.385774 |
| ionosphere       |  1        |  0.385774 |
| electron density |  1        |  0.439092 |
| insight          |  0.472192 |  1        |
| context camera   |  0.682067 |  1        |
| camera           |  0.364133 |  1        |
| mars             |  0.376055 |  1        |
| image            |  0.383977 |  1        |

**Analysis**
The results were promising from the GPT2 model. For the Cassini label, the terms 'ionospheric' and 'ionosphere' have a similarity score of [1.000000] for both words indicating that the two terms are exactly similar to the reference point of 1. The term "casinni' a misspelled version of 'cassini' had a similarity score from the Cassini label of [0.365017], while this score isn't great, it is more promising than the pre-trained embedding models we've worked with previously. In the Insight label, both the terms 'context camera' and 'camera' both have a similarity score of [1.000000]. This is very promising and something we have not seen in previous pre-trained embedding models. 

***

**References**

Radford, A., Wu, J., Luan, D., Amodei, D., &amp; Sutskever, I. (2019). Language models are unsupervised multitask learners. https://api.semanticscholar.org/CorpusID:160025533

