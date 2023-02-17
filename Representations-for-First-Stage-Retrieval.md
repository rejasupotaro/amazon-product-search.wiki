# References

- [The History of Information Retrieval Research](https://ieeexplore.ieee.org/abstract/document/6182576)
- Context-Aware Sentence/Passage Term Importance Estimation For First Stage Retrieval ([Dai and Callan, 2019](https://arxiv.org/abs/1910.10687))
- Context-Aware Document Term Weighting for Ad-Hoc Search ([Dai and Callan, 2020](https://dl.acm.org/doi/abs/10.1145/3366423.3380258))
- Learning Passage Impacts for Inverted Indexes ([Mallia et al., 2021](https://arxiv.org/abs/2104.12016))
- SparTerm: Learning Term-based Sparse Representation for Fast Text Retrieval ([Bai et al., 2020](https://arxiv.org/abs/2010.00768))
  - [SparTerm: Learning Term-based Sparse Representation for Fast Text Retrieva (Slides)](https://liuquncn.github.io/talks/20210602-BAAI-IR-Forum/SparTerm%20Learning%20Term-based%20Sparse%20Representation.pdf)
- ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT ([Khattab et al., 2020](https://arxiv.org/abs/2004.12832))
- COIL: Revisit Exact Lexical Match in Information Retrieval with Contextualized Inverted List ([Gao et al., 2021](https://arxiv.org/abs/2104.07186))
- SPLADE v2: Sparse Lexical and Expansion Model for Information Retrieval ([Formal et al., 2021](https://arxiv.org/abs/2109.10086))
- A Few Brief Notes on DeepImpact, COIL, and a Conceptual Framework for Information Retrieval Techniques ([Lin and Ma, 2021](https://arxiv.org/abs/2106.14807))
- ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction ([Santhanam et al., 2021](https://arxiv.org/abs/2112.01488))
- Wacky Weights in Learned Sparse Representations and the Revenge of Score-at-a-Time Query Evaluation ([Mackenzie et al., 2021](https://arxiv.org/abs/2110.11540))
- Introducing Neural Bag of Whole-Words with ColBERTer: Contextualized Late Interactions using Enhanced Reduction ([Hofstätter et al., 2022](https://arxiv.org/abs/2203.13088))
- SpaDE: Improving Sparse Representations using a Dual Document Encoder for First-stage Retrieval ([Choi et al., 2022](https://arxiv.org/abs/2209.05917))
- [A Dense Representation Framework for Lexical and Semantic Matching](https://arxiv.org/abs/2206.09912)
- [castorini/dhr: Dense hybrid representations for text retrieval](https://github.com/castorini/dhr)

# Overview

Search systems typically consist of two stages: Retrieval and Re-ranking. In the first-stage retrieval, documents are converted into a (Bag-of-Words) sparse representation and retrieved via exact lexical matching. The quality of the first-stage retrieval greatly affects the overall performance since it determines what to re-rank. However, conventional sparse representations suffer from the vocabulary mismatch problem. Various methods have been proposed to mitigate the issue. On this page, we will see just part of it.

# Text Representations

In order for computers to process natural language, texts need to be converted into some numerical form. Assume that we have the following corpus.

```
ナイキの靴
アディダスの靴
ユニクロの靴
シャープの加湿器
```

A vocabulary consisting of pairs of unique tokens and IDs can be constructed.

```
{"ナイキ": 0, "の": 1, "アディダス": 2, "ユニクロ": 3, "靴": 4, "服": 5, "シャープ": 6, "加湿器": 7}
```

With this vocabulary, text can be converted into a sequence of token IDs. We can build inverted indices from them but to make it more computer-friendly, we encode them into vectors.

| | text | tokens | token_ids | sparse | dense |
|:---|:---|:---|:---|:---|:---|
| query | "ナイキ" | ["ナイキ"] | [0] | [1, 0, 0, 0, 0, 0, 0, 0] | [0.9, 0.2] |
| doc_1 | "ナイキの靴" | ["ナイキ", "の", "靴"] | [0, 1, 4] | [1, 1, 0, 0, 1, 0, 0, 0] | [0.9, 0.1] |
| doc_2 | "アディダスの靴" | ["アディダス", "の", "靴"] | [2, 1, 4] | [0, 1, 1, 0, 1, 0, 0, 0] | [0.8, 0.3] |
| doc_3 | "ユニクロの服" | ["ユニクロ", "の", "服"] | [3, 1, 5] | [0, 1, 0, 1, 0, 1, 0, 0] | [0.6, 0.5] |
| doc_4 | "シャープの加湿器" | ["シャープ", "の", "加湿器"] | [6, 1, 7] | [0, 1, 0, 0, 0, 0, 1, 1] | [-0.6, -0.7] |

```mermaid
flowchart LR

TX[Text]
TID[Token IDs]
PL[Posting List]
SR[Sparse Representation]
DR[Dense Representation]

TX -- Tokenizer --> TID
TID --> PL
TID -- One-Hot Encoder --> SR
TID -- Some Encoder --> DR
```

In One-Hot Encoding, vectors have the same length as the size of the vocabulary and each element of the vector corresponds to a word in the vocabulary. The vector is all zeros except for the index that corresponds to the word, which is set to one. The resulting sparse vector is so-called sparse representation.

While the length of vectors in sparse representations can be very large (depending on how many words you have), vectors (the number of dimensions) are much shorter and their elements are in floating point in dense representations.

# Scoring

Typical first-stage retrievers first extract lexically matching documents and then calculate the score on each query-document pair. The scoring function is usually represented as the sum of pairs of query terms and documents.

$$
score = \sum_i^n f(q_i, D)
$$

The most common scoring function nowadays is BM25. The formula is as follows.

$$
score = \sum_i^n I D F\left(q_i\right) \frac{f\left(q_i, D\right) *(k 1+1)}{f\left(q_i, D\right)+k 1 *\left(1-b+b * \frac{\text { fieldLen }}{\text { avgFieldLen }}\right)}
$$

While BM25 is relatively more complex, a simpler approach where documents and queries were viewed as vectors within an N-dimensional space and the relevancy is represented as the similarity was proposed in the 1960s.

$$
score = \textbf{q} \cdot \textbf{d} = \sum_{i=1}^n q_i d_i
$$

It is easy to compute in any programming language.

```python
query = [1, 0, 0, 0, 0, 0, 0, 0]       # "ナイキ" (sparse)
doc   = [1, 1, 0, 0, 1, 0, 0, 0]       # "ナイキの靴" (sparse)
sum(q * d for q, d in zip(query, doc)) # => 1 (dot product)

query = [0.9, 0.2]                     # "ナイキ" (dense)
doc   = [0.9, 0.1]                     # "ナイキの靴" (dense)
sum(q * d for q, d in zip(query, doc)) # => 0.83 (dot product)
```

| query-doc | Dot Product (sparse) | Dot Product (dense) |
|:---|:---|:---|
| "ナイキ"-"ナイキの靴" | 1 | 0.83 |
| "ナイキ"-"アディダスの靴" | 0 | 0.78 |
| "ナイキ"-"ユニクロの服" | 0 | 0.64 |
| "ナイキ"-"シャープの加湿器" | 0 | -0.68 |

Note that the score is simply the number of lexically matching words in sparse representation.

As you can see, the score can change greatly depending on how it is converted into a vector representation. There are many ways to do this, but it is becoming more common to utilize Transformers.

# Transformers

I'm not going to explain what the Transformer is as there are many good resources out there. Or rather, at this time we do not need to know the internals of Transformers. Transformers can be used in many ways.

_Figure goes here_

In the context of information retrieval, pre-trained language model-based methods can be categorized into three approaches depending on query-document matching paradigms as illustrated below.

![](https://user-images.githubusercontent.com/883148/211225250-bfa1b276-e21f-40fd-9963-56003f1a7e0c.png)

_From [SpaDE: Improving Sparse Representations using a Dual Document Encoder for First-stage Retrieval](https://arxiv.org/abs/2209.05917)_

- Cross-Encoder: Learn all-to-all interactions across query and document terms
  - `score = f(encode("[CLS] query [SEP] doc [SEP]"))`
  - Index Time: There is nothing we can do
  - Query Time: Run a computationally expensive PLM (Optimized for effectiveness)
- Bi-Encoder: Encode a query and a document separately and learn the interaction between them
  - `score = f(encode(query), encode(doc))`
  - Index Time: Encode docs (PLM)
  - Query Time: Encode query using a PLM (Hybrid)
- Uni-Encoder: Unlike the above encoders, uni-encoder models do not run expensive transformers at query time. Queries are just tokenized to retrieve documents from an inverted index and then, simple vector operations are applied to rank them.
  - `score = f(one_hot_encode(query), encode(doc))`
  - Encode query without using a PLM, run a few matrix operations (Optimized for efficiency)

Existing methods are categorized as shown below.

| | Sparse Representations | Dense Representations |
:--|:--|:--
| Cross-encoder | - | monoBERT, duoBERT |
Bi-encoder | SparTerm, uniCOIL, SPLADE | Sentence-BERT, ANCE, ColBERT
Uni-encoder | docT5query, DeepCT, DeepImpact, SPLADE-doc | -

<img width="1000" alt="Screen Shot 2023-02-05 at 7 03 06" src="https://user-images.githubusercontent.com/883148/216791389-0d3b55e6-39e6-445f-b387-ec11711ffda1.png">

_[COIL: Revisit Exact Lexical Match in Information Retrieval with Contextualized Inverted List](https://arxiv.org/abs/2104.07186)_

In the following sections, we will see a few of the models.

# Matrix Operations

## Max Pooling

```
“ナイキの靴”
=> [“ナイキ”, “の”, “靴”]
=> [
    [1, 0, 0, 0, 0, 0, 0, 0],
    [0, 1, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 1, 0, 0, 0]
] (2d)
=> [1, 1, 0, 0, 1, 0, 0, 0] (1d)
```

Max Pooling ~= `OR`

[Don't Settle for Average, Go for the Max: Fuzzy Sets and Max-Pooled Word Vectors](https://arxiv.org/abs/1904.13264)

## Dot Product

```
Query: "ナイキ", Doc: "ナイキの靴"
=> Query: [1, 0, 0, 0, 0, 0, 0, 0], Doc: [1, 1, 0, 0, 1, 0, 0, 0]
=> 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 = 1
```

# ColBERT(er)

![](https://user-images.githubusercontent.com/883148/212504398-f6dfa9b4-4644-42a3-a9b4-9c069bc924b1.png)

_From [Introducing Neural Bag of Whole-Words with ColBERTer: Contextualized Late Interactions using Enhanced Reduction](https://arxiv.org/abs/2203.13088)_

$$
s = s_{CLS} * w + s_{token} * (1 - w)
$$

$$
s_{CLS} = q_{CLS} \cdot d_{CLS}
$$

$$
s_{token} = \sum \max q_i \cdot d_j
$$

## Reranking

```python
reranker.rerank(
    query="ナイキの靴",
    products=["ナイキの靴", "アディダスの靴", "ユニクロの服", "シャープの加湿器"],
)
```

| query-doc | Score |
|:---|:---|
| "ナイキ"-"ナイキの靴" | 0.1185 |
| "ナイキ"-"アディダスの靴" | 0.116 |
| "ナイキ"-"ユニクロの服" | 0.1107 |
| "ナイキ"-"シャープの加湿器" | 0.0852 |

## Retrieval

```mermaid
flowchart LR

DOTS[...]
DOTS2[...]
TV[token vecs]
SI[stopwords importance]
MM[MatMul]
TV2[token vecs]

DOTS --> TV -- StopwordReducer --> SI
SI --> MM
TV --> MM
MM --> TV2 --> DOTS2
```

```python
term_importance_estimator.estimate(
    "Duduma 偏光 レンズ メンズスポーツサングラス 超軽量 UV400 紫外線をカット ／ 自転車／釣り／野球／テニス／ゴルフ／レース／ランニング／ドライブ T90 (ブラックマットフレーム/ブラックレンズ)"
)
```

![](https://user-images.githubusercontent.com/883148/212607837-7b463238-d4d7-466c-9e81-c599bc9e0a8d.png)

# SPLADE

<img src="https://user-images.githubusercontent.com/883148/212504635-51fd750a-1a8b-48a4-a2d0-9a84d1604f2c.png" width="540">

From _https://github.com/naver/splade_

```mermaid
flowchart LR

OV[one-hot vector]
SV[sparse vector]
DP[Dot Product]

Query -- Tokenizer --> OV --> DP
Doc -- BERT --> SV --> DP
DP --> Score
```

$$
s = q \cdot d
$$

where $q$ is a BoW representation with $|V|$ dimensions and $d$ is the logits of the Masked Language Model (MLM) layer.

## Reranking

```python
reranker.rerank(
    query="ナイキの靴",
    products=["ナイキの靴", "アディダスの靴", "ユニクロの服", "シャープの加湿器"],
)
```

## Retrieval


```mermaid
flowchart LR

S[Source]
F[Filter]
GT[Generated Tokens]
L[logits]
SE[Search Engine]

subgraph Indexing
    direction LR
    Doc -- BERT --> L --> F --> GT
end

S --> Doc
GT --> SE
```

```python
token_generator.generate(
    "[ナイキ] メンズ ランニングシューズ スニーカー エアマックスSC 通気性 クッション性 カジュアル デイリー スポーツ ウォーキング AIR MAX SC CW4555"
)
```

<img width="800" src="https://user-images.githubusercontent.com/883148/213895868-cd5ccad2-3ff9-49d0-87da-5ecb9024f510.png">
