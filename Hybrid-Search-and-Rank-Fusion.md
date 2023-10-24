# Overview

This page discusses several approaches to combine search results from multiple search systems.

# Motivation

Lexical Search has limitations in the following scenarios:

- Partial matching ("ポメラ" != "ポメラニアン")
- Spelling variation, transliteration ("じてんしゃ" = "自転車")
- Synonymy ("椅子" = "チェア")
- Hyponymy, hypernymy ("汗拭きシート" = "GATSBY ボディペーパー")
- Polysemy (Company "Apple" != Fruite "Apple")
- Non-compositionality ("白鳥の湖")
- Typo ("電車タバコ")

Although Semantic Search can address some of these limitations, it may not perform as well as Lexical Search for certain straightforward queries.
Considering this, it is reasonable to assume that overall performance can be enhanced if these methods complement each other, which is where Hybrid Search comes into play.

# Directions


Assume that we have products "1", "2", "3", ... and two search systems. Each search system returned the following products for a given query:

- System A: `[{"1": 150}, {"2": 89}, {"3": 87}]`
- System B: `[{"3": 0.98}, {"4": 0.96}, {"2": 0.90}]`

To make it easier to imagine the scenario, let's assume that System A is the existing Lexical Search system (with unbounded scores) currently in operation (and hence, scores are unbounded) and System B is a new Semantic Search system (with scores ranging from 0 to 1) that will soon be introduced into production.

Note that

- A = {"1", "2", "3"}
- A ∪ B = {"1", "2", "3", "4"}
- A ∩ B = {"2", "3"}

This suggests that Hybrid Search has the potential to improve recall, as A ∪ B includes more products than System A alone. Additionally, precision could also improve because some products are found in both System A and B, indicating that they match both lexically and semantically. Displaying these products in higher positions makes SERPs more accurate.


## Approach 1: Append

We can simply append the second list (semantic results) to the first one (lexical results).

```
[{"1": 150}, {"2": 89}, {"3": 87}] + [{"3": 0.98}, {"4": 0.96}, {"2": 0.90}]
```

Since products "2" and "3" are already present in the first list, they can be eliminated, resulting in the final list below.

```
[{"1": 150}, {"2": 89}, {"3": 87}, {"4": 0.96}]
```

This approach can be seen as a a defensive strategy since it always displays the products retrieved from System A first, which has been in operation and continually improved for years. In contrast, System B may carry the risk of returning random items for specific queries.

## Approach 2: Combine

We can map search results into the following table.

| Product | Score A | Score B | Final Score |
|:---|:---|:---|:---|
| "1" | 150 | - | ? |
| "2" | 89 | 0.90 | ? |
| "3" | 87 | 0.98 | ? |
| "4" | - | 0.96 | ? |

The objective now is to recompute the scores so that the final ranked list will be optimal.
This approach is more ideal than Approach 1 because SERPs will be more accurate since the top-ranked items are likely to be relevant from both lexical and semantic perspectives.
The question is how we can effectively combine these scores.

# Rank Fusion

- Reranking (ML/non-ML) models
- Reciprocal Rank Fusion (RRF)
- Linear (Convex) Combination

## Reranking

Feasibility aside, the optimal solution would be to feed all the retrieved results to a reranker and let the model determine the ranks.

## RRF

It disregards the original scores and reassigns scores based on their ranks. The formula is score = 1 / (k + rank), where k is a hyperparameter.

When k = 0, the scores become as follows.

#### System A

| Product | Rank | Original Score | RRF Score |
|:---|:---|:---|:---|
| "1" | 1 | 150 | 1 / 1 |
| "2" | 2 | 89 | 1 / 2 |
| "3" | 3 | 87 | 1 / 3 |

#### System B

| Product | Rank | Original Score | RRF Score |
|:---|:---|:---|:---|
| "3" | 1 | 0.98 | 1 / 1 |
| "4" | 2 | 0.96 | 1 / 2 |
| "2" | 3 | 0.90 | 1 / 3 |

As k increases, the influence of each system becomes weaker as illustrated as follows.

<img width="640" src="https://github.com/rejasupotaro/amazon-product-search/assets/883148/456557a3-bc2d-4556-8bfe-9d6f0c2823d5">

This method may be suboptimal because

- RRF ignores the intervals between scores
- RRF itself does not take into account the performance differences between each system

## Linear Combination

In this method, the final score is denoted as follows:

```
lexical_score * w1 + semantic_score * w2
```

Since each search system has a different score range, it can be beneficial to perform normalization in advance to facilitate optimization.

<img width="480" src="https://github.com/rejasupotaro/amazon-product-search/assets/883148/22ce7f23-c435-4576-9992-21ac260a14af">

[An Analysis of Fusion Functions for Hybrid Retrieval](https://arxiv.org/abs/2210.11934) (2023) compares various normalization methods alongside RRF.

# Performance Comparison

In the literature, it is said

- RRF is sensitive to its parameter (k)
- Convex Combination (CC) outperforms RRF in in-domain and out-of-domain settings
- CC is agnostic to be the choice of score normalization
- CC is sample efficient, requiring only a small set of examples to tune its parameters

I examined if it is applicable to Product Search. The results are below.

<details>
<summary>products_jp</summary>

| variant                     |   total_hits |   zero_hit_rate |   P@10 |   P@100 |   R@10 |   R@100 |   NDCG@10 |   NDCG@100 |
|:----------------------------|-------------:|----------------:|-------:|--------:|-------:|--------:|----------:|-----------:|
| sparse * 1.0 + dense * 20.0 |          342 |            0    | 0.2625 |  0.0633 | 0.28   |  0.5443 |    0.5683 |     0.5706 |
| sparse * 1.0 + dense * 10.0 |          342 |            0    | 0.2579 |  0.0642 | 0.2772 |  0.5518 |    0.5651 |     0.5671 |
| sparse * 1.0 + dense * 5.0  |          342 |            0    | 0.2571 |  0.064  | 0.2751 |  0.5505 |    0.5593 |     0.563  |
| RRF (60)                    |          328 |            0    | 0.259  |  0.0636 | 0.2759 |  0.5505 |    0.5648 |     0.563  |
| Min-Max Normalization       |          328 |            0    | 0.2472 |  0.0569 | 0.2596 |  0.4937 |    0.5638 |     0.5611 |
| RRF (10)                    |          328 |            0    | 0.2503 |  0.0636 | 0.2691 |  0.5505 |    0.5637 |     0.5603 |
| sparse * 1.0 + dense * 1.0  |          342 |            0    | 0.2473 |  0.0628 | 0.2671 |  0.5436 |    0.5471 |     0.5527 |
| append semantic results     |          316 |            0    | 0.2402 |  0.0616 | 0.26   |  0.5361 |    0.5375 |     0.5421 |
| sparse only                 |          255 |            0.17 | 0.2629 |  0.21   | 0.2012 |  0.3408 |    0.469  |     0.4824 |
| dense only                  |          100 |            0    | 0.1925 |  0.0539 | 0.2018 |  0.4591 |    0.4707 |     0.4815 |

</details>

<details>
<summary>products_us</summary>

| variant                     |   total_hits |   zero_hit_rate |   P@10 |   P@100 |   R@10 |   R@100 |   NDCG@10 |   NDCG@100 |
|:----------------------------|-------------:|----------------:|-------:|--------:|-------:|--------:|----------:|-----------:|
| sparse * 1.0 + dense * 20.0 |          342 |            0    | 0.2625 |  0.0633 | 0.28   |  0.5443 |    0.5683 |     0.5706 |
| sparse * 1.0 + dense * 10.0 |          342 |            0    | 0.2579 |  0.0642 | 0.2772 |  0.5518 |    0.5651 |     0.5671 |
| sparse * 1.0 + dense * 5.0  |          342 |            0    | 0.2571 |  0.064  | 0.2751 |  0.5505 |    0.5593 |     0.563  |
| RRF (60)                    |          328 |            0    | 0.259  |  0.0636 | 0.2759 |  0.5505 |    0.5648 |     0.563  |
| Min-Max Normalization       |          328 |            0    | 0.2472 |  0.0569 | 0.2596 |  0.4937 |    0.5638 |     0.5611 |
| RRF (10)                    |          328 |            0    | 0.2503 |  0.0636 | 0.2691 |  0.5505 |    0.5637 |     0.5603 |
| sparse * 1.0 + dense * 1.0  |          342 |            0    | 0.2473 |  0.0628 | 0.2671 |  0.5436 |    0.5471 |     0.5527 |
| append semantic results     |          316 |            0    | 0.2402 |  0.0616 | 0.26   |  0.5361 |    0.5375 |     0.5421 |
| sparse only                 |          255 |            0.17 | 0.2629 |  0.21   | 0.2012 |  0.3408 |    0.469  |     0.4824 |
| dense only                  |          100 |            0    | 0.1925 |  0.0539 | 0.2018 |  0.4591 |    0.4707 |     0.4815 |

</details>

# Implementation

In practice, we need to consider how to implement Hybrid Search. The design completely differs depending on the choice of the search engine.

## Rank Fusion on Search Engine

The first approach is to use a search engine capable of performing both Lexical Search and Semantic Search such as Elasticsearch or Vespa. Rank Fusion is performed within each node, and we do not have to consider the actual implementation. However, a drawback of this approach is that available Rank Fusion methods are limited to the search engine you use.

<img width="400" src="https://github.com/rejasupotaro/amazon-product-search/assets/883148/2f773785-d5a8-41d0-9be6-d12bb9e504de">

## Rank Fusion on Search Engine"s"

The second approach is to use two separate search engines, one dedicated to Lexical Search and the other to Semantic Search, respectively.

In this approach, the retrieval application needs to perform Rank Fusion on its own. This offers flexibility in choosing the Rank Fusion method.

<img width="500" src="https://github.com/rejasupotaro/amazon-product-search/assets/883148/9483638a-50b9-416f-81a6-9b32d65d187e">

In other words, it can be said that you need to implement Rank Fusion yourself, and implementing pagination could be somewhat challenging.

<img width="400" src="https://github.com/rejasupotaro/amazon-product-search/assets/883148/07eea899-cb5d-4903-b39f-3d3d49ec8c6f">

# References

- [Semantic product search - Amazon Science](https://www.amazon.science/publications/semantic-product-search)
- [Web-scale semantic product search with large language models - Amazon Science](https://www.amazon.science/publications/web-scale-semantic-product-search-with-large-language-models)
- [Reciprocal rank fusion outperforms condorcet and individual rank learning methods – Google Research](https://research.google/pubs/pub36196/)
- [To Interpolate or not to Interpolate PRF, Dense and Sparse Retrievers - Arxiv-2205.00235](https://arxiv.org/abs/2205.00235)