**Universal Sentence Encoder**

The Universal Sentence Encoder (USE) is used for sentence similarity and sentence classification tasks. The encoder contains unsupervised training data from a variety of web sources including: Wikipedia, Web News, Web question-answer pages and discussion forums. There are two models for encoding sentences into embedding vectors: Transformer and DAN (Deep Averaging Networking). The Universal Sentence Encoder uses both to generate embeddings, the transformer-based architecture is used for encoding sentences at different levels of granularity and DAN creates fixed-length vectors that represent the entire sentence. The models take English strings and produce an output as a fixed dimensional embedding representation of the string. 

Examples of English string (Sentence) produced from PDS created tokenizer:

* version_id title Saturn Ionosphere Observations
* Science_Facets domain Atmosphere
* Investigation_Area name Cassini


***


After the sentences were embedded, the researcher was able to find the semantic similarity between the two PDS4 Labels and Search Terms, directly dealing with Cassini and Insight missions. The results were the following:

* +----+------------------+-------------+------------+
* |    | Search Terms     |     Cassini |    Insight |
* +====+==================+=============+============+
* |  0 | soccer           | -0.0134929  | -0.0107354 |
* +----+------------------+-------------+------------+
* |  1 | saturn           |  0.156703   |  0.110419  |
* +----+------------------+-------------+------------+
* |  2 | cassini          |  0.189309   |  0.165795  |
* +----+------------------+-------------+------------+
* |  3 | casinni          |  0.189309   |  0.165795  |
* +----+------------------+-------------+------------+
* |  4 | huygens          |  0.127242   |  0.107787  |
* +----+------------------+-------------+------------+
* |  5 | orbiter          |  0.143762   |  0.0889248 |
* +----+------------------+-------------+------------+
* |  6 | rss              |  0.104261   |  0.0728061 |
* +----+------------------+-------------+------------+
* |  7 | ionospheric      |  0.0735975  |  0.0941657 |
* +----+------------------+-------------+------------+
* |  8 | ionosphere       |  0.135671   |  0.0794421 |
* +----+------------------+-------------+------------+
* |  9 | electron density |  0.128955   |  0.0534527 |
* +----+------------------+-------------+------------+
* | 10 | insight          | -0.00679089 |  0.0317583 |
* +----+------------------+-------------+------------+
* | 11 | context camera   | -0.0481171  |  0.0110051 |
* +----+------------------+-------------+------------+
* | 12 | camera           | -0.0609254  | -0.045114  |
* +----+------------------+-------------+------------+
* | 13 | mars             |  0.0665653  |  0.10484   |
* +----+------------------+-------------+------------+
* | 14 | image            |  0.0357007  |  0.0662554 |
* +----+------------------+-------------+------------+



**Analysis**
If we were to take the search term Saturn for the Cassini label, we have a similarity of 0.15670271. Since the value is positive, but less than 1, it indicates that the Cassini label and the term are somewhat similar, but not close in meaning. However, as Cassini was used to study Saturn, the rings and moons, the similarity should be closer to 1.

**Note:**
The purpose of the Universal Sentence Encoder is to get the Cosine Similarity between two sentences, however, PDS is using this encoder to find the semantic similarity between PDS4 XML labels and search terms.
***

**References**

Cer, D., Yang, Y., Kong, S., Hua, N., Limtiaco, N., John, R. St., Constant, N., Guajardo-Cespedes, M., Yuan, S., Tar, C., Sung, Y.-H., Strope, B., &amp; Kurzweil, R. (2018, April 12). Universal sentence encoder. Computation and Language. 1-7. https://doi.org/10.48550/arXiv.1803.11175



<br class="Apple-interchange-newline" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">


