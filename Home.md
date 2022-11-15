This wiki describes the work on the dataset and the search system.

- [[Dataset]]
- [[Evaluation]]
- [[Experiments]]
- [[Indexing]]
- [[Keyword Extraction]]
- [[Keyword Generation]]
- Attribute Value Extraction
- [[Synonym Expansion]]
- Dense Retrieval
- Re-Ranking

Each section is connected as illustrated below.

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