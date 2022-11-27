This wiki is the place to share work on product search. The list of projects are as follows:

- [[Dataset]] describes the dataset introduced by Amazon and performs exploratory data analysis.
- [[Evaluation]] discusses how to evaluate search features using the dataset.
- [[Experiments]] shares the results of various experiments implemented in this repository.
- [[Indexing]] explains how products are indexed in this repository.
- [[Synonym Expansion]] discusses the vocabulary mismatch problem and possible solutions.
- [[Keyword Extraction]] introduces techniques for extracting keywords from text.
- [[Keyword Generation]] introduces techniques for generating keywords from text.
- Attribute Value Extraction
- Dense Retrieval
- Re-Ranking

Each search component is connected as shown in the figure below.

```mermaid
flowchart TD
    subgraph Dataset
        Products[Products]
        Judgements[Relevance Judgements]
        Sources[Query Sources]
    end

    subgraph Indexing
        KE[Keyword Extraction]
        KG[Keyword Generation]
        TE[Text Encoder]
        AVE[Attribute Value Extraction]
    end

    subgraph Retrieval
        Reranker
    end

    subgraph Requester
        Evaluation --> Experiments
    end

    subgraph Elasticsearch
        SR[Sparse Retrieval]
        DR[Dense Retrieval]
    end

    Products --> Synonyms
    Judgements --> Synonyms
    Products --> Indexing --> Elasticsearch
    Requester --> Retrieval --> Elasticsearch
    Judgements --> Evaluation
    Sources --> Evaluation
    Synonyms --> Retrieval
```