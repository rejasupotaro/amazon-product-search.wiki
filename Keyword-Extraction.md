[[Dataset]] and [[Experiments]] shows that indexing descriptions and bullet points along with titles increases total hits but in return increases the noise in SERPs, negatively impacting user experience. Therefore, a solution is needed to extract a set of representative keywords from a document.

There are various methods but in general, this task can be broken down into two stages:

- **Candidate Generation** generates a set of candidates from the given text.
  - Usually, words in the same window of arbitrary size (unigram, bigram, trigram, ...) will be a candidate.
  - The number of candidates can easily explode. POS tagging can be employed to filter out uninformative candidates before the next phase.
- **Candidate Weighting** scores each candidate in an arbitrary way.
  - Usually, this process, which may use a large complex model, is computationally intensive.
  - Then return the top N candidates with the highest scores.

The following sections elabroate on each method.

### Statistics-based Methods

This type of method incorporates statistical heuristics (TF, IDF, position, etc) as well as context-aware statistics such as word-word co-occurrence information.

YAKE ([Campos et al., 2018b](https://link.springer.com/chapter/10.1007/978-3-319-76941-7_80)) splits the text into individual terms. Then, a set of 5 features is calculated for each individual term:

- Casing ( $W_{case}$ gives importance to acronyms or words starting with a capital letter)
- Word Position ( $W_{Position}$ values words occurring at the beginning of the document)
- Word Frequency ( $W_{Freq}$)
- Word Relatedness to Context ( $W_{Rel}$ computes the number of different terms that occur to the left/right side of the candidate word)
- Word DifSentence ( $W_{DifSentence}$ gives importance to words that occurs in multiple sentences)

The score $S(w)$ of each term is then calculated by the following formula.

$$
S(w)=\frac{W_{\text {Rel }} * W_{\text {Position }}}{W_{\text {case }}+\frac{W_{\text {Frea }}}{W_{\text {Rel }}}+\frac{W_{\text {Difsentence }}}{W_{\text {Rel }}}}
$$

Finally, a contiguous sequence of 1, 2, and 3-gram candidate keywords is generated using a sliding window of 3 grams. For each candidate keyword the following score is assigned:

$$
S(kw)=\frac{\prod_{w \in kw} S(w)}{TF(kw) *\left(1+\sum_{w \in kw} S(w)\right)}
$$

The smaller the score the more meaningful the keyword will be.

### Graph-based Ranking Methods

This method constructs a graph where nodes are candidate phrases and each edge connects related phrases. The goal is to rank the nodes using a graph-based ranking method such as Google's PageRank ([Brin and Page, 1998](http://ilpubs.stanford.edu:8090/422/)).

PositionRank is an extension of SingleRank ([Wan and Xiao, 2008](https://www.aaai.org/Papers/AAAI/2008/AAAI08-136.pdf)), which is an extension TextRank ([Mihalcea and Tarau, 2004](https://aclanthology.org/W04-3252.pdf)).

### Topic-based Methods

Topic-based methods attempt to extract keywords that are representative of the document in terms of the topics. Such methods usually apply clustering techniques or Latent Dirichlet Allocation to detect the main topics discussed.

MultipartiteRank ([Boudin, 2018](https://arxiv.org/abs/1803.08721)) first extracts candidate phrases. Then, the candidate phrases are grouped into separate topics by clustering. In the next stage, a graph of topics is constructed whose edges are weighted and adjusted based on a measure that considers phrases' offset positions in the text. Then, rank the topics and one keyword candidate is selected from each of the N most important topics.

### Embedding-based Methods

KeyBERT ([Sharma and Li, 2018](https://github.com/MaartenGr/KeyBERT)) is based on the premise that representative keywords should be close to the whole text in the latent space. It converts the given text and candidate keywords into embeddings using BERT and their cosine similarity is used as the score.

## Implementation

```python
import pke
from keybert import KeyBERT

from amazon_product_search.constants import HF


class KeywordExtractor:
    def __init__(self):
        self._yake = pke.unsupervised.YAKE()
        self._position_rank = pke.unsupervised.PositionRank()
        self._multipartite_rank = pke.unsupervised.MultipartiteRank()
        self._keybert = KeyBERT(HF.JA_SBERT)

    def apply_yake(self, text: str) -> list[tuple[str, float]]:
        self._yake.load_document(input=text)
        self._yake.candidate_selection()
        self._yake.candidate_weighting()
        return self._yake.get_n_best(n=10)

    def apply_position_rank(self, text: str) -> list[tuple[str, float]]:
        self._position_rank.load_document(input=text)
        self._position_rank.candidate_selection()
        self._position_rank.candidate_weighting()
        return self._position_rank.get_n_best(n=10)

    def apply_multipartite_rank(self, text: str) -> list[tuple[str, float]]:
        self._multipartite_rank.load_document(input=text)
        self._multipartite_rank.candidate_selection(pos={"NOUN", "PROPN", "ADJ", "NUM"})
        self._multipartite_rank.candidate_weighting()
        return self._multipartite_rank.get_n_best(n=10)

    def apply_keybert(self, text: str) -> list[tuple[str, float]]:
        return self._keybert.extract_keywords(text, top_n=10)
```

![](https://user-images.githubusercontent.com/883148/230747688-54540699-61ea-4374-abd2-e77404960700.png)

yake | position_rank | multipartite_rank | keybert
:--|:--|:--|:--
にくい アクリル レンズ (0.001) | ます メガネ の (0.1204) | メルトン (0.2785) | 素材 (0.4344)
にくい アクリル (0.0078) | エイト の (0.0812) | ソフト ケース 男女 (0.2511) | 繊維 (0.412)
アクリル レンズ (0.0081) | て い ます (0.081) | 先端 繊維 オリジナル (0.1729) | メガネ (0.4048)
フレーム (0.0196) | すすめ point 紫外 (0.079) | メガネ メーカー (0.0967) | 眼鏡 (0.3522)
すすめ point (0.0289) | uv カット 率 (0.0645) | デザイン (0.0944) | レンズ (0.3416)
ソフト ケース (0.0289) | 肌 を お (0.0632) | ニッケル (0.0562) | フレーム (0.3363)
eight tokyo (0.0457) | 共 に 日本 (0.0551) | すすめ point 紫外 (0.0501) | デザイン (0.3176)

![](https://user-images.githubusercontent.com/883148/230747696-01d040a3-918e-4fd6-9568-6e618d6e4960.png)

## References

- [A Review of Keyphrase Extraction](https://arxiv.org/abs/1905.05044)