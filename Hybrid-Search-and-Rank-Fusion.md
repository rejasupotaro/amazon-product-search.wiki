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

# References

- [Semantic product search - Amazon Science](https://www.amazon.science/publications/semantic-product-search)
- [Web-scale semantic product search with large language models - Amazon Science](https://www.amazon.science/publications/web-scale-semantic-product-search-with-large-language-models)
- [Reciprocal rank fusion outperforms condorcet and individual rank learning methods – Google Research](https://research.google/pubs/pub36196/)
- [To Interpolate or not to Interpolate PRF, Dense and Sparse Retrievers - Arxiv-2205.00235](https://arxiv.org/abs/2205.00235)