**Universal Sentence Encoder**

The Universal Sentence Encoder (USE) is used for sentence similarity and sentence classification tasks. The encoder contains unsupervised training data from a variety of web sources including: Wikipedia, Web News, Web question-answer pages and discussion forums. There are two models for encoding sentences into embedding vectors: Transformer and DAN (Deep Averaging Networking). The Universal Sentence Encoder uses both to generate embeddings, the transformer-based architecture is used for encoding sentences at different levels of granularity and DAN creates fixed-length vectors that represent the entire sentence. The models take English strings and produce an output as a fixed dimensional embedding representation of the string. 

Examples of English string (Sentence) produced from PDS created tokenizer:

version_id title Saturn Ionosphere Observations
Science_Facets domain Atmosphere
Investigation_Area name Cassini


***


After the sentences were embedded, the researcher was able to find the semantic similarity between the two PDS4 Labels and Search Terms, directly dealing with Cassini and Insight missions. The results were the following:

**Term** **Cassini** **Insight**
* soccer [-0.01349291] [-0.01073542]



`saturn [0.15670271] [0.11041924]`
`cassini [0.18930894] [0.16579549]`
`cassini [0.18930894] [0.16579549]`
`huygens [0.12724182] [0.10778695]`
`orbiter [0.14376238] [0.08892477]`
`rss [0.10426055] [0.07280611]`
`ionospheric [0.07359751] [0.09416573]`
`ionosphere [0.1356713] [0.07944214]`
`electron density [0.12895527] [0.05345267]`
`insight  [-0.00679089] [0.03175829]`
`context camera [-0.04811715] [0.01100513]`
`camera [-0.06092544] [-0.04511401]`
`mars  [0.06656528] [0.10484012]`
`image [0.03570073] [0.06625535]`

**References**

***
