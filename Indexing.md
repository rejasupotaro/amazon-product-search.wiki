The document indexing pipeline is built on top of [Apache Beam](https://beam.apache.org/). It follows the machine learning patterns described in [Machine learning patterns with Apache Beam and the Dataflow Runner, part I](https://cloud.google.com/blog/products/data-analytics/ml-inference-in-dataflow-pipelines). The pipeline processes and indexes products as illustrated below.

```mermaid
graph TD
    Source(Product catalogue)
    Filter[Filter products]
    Analyze[Analyze products]
    Merge[Merge outputs]
    Extract[Extract keywords]
    Encode[Encode text]
    Index[Index products]
    ES(Elasticsearch)

    Source --> Filter
    Filter --> Analyze
    Analyze --> |product| Merge
    Analyze --> |description,bullet_point| Extract
    Analyze --> |title,brand| Encode
    Extract --> |keywords| Merge
    Encode --> |product_vector| Merge
    Merge --> Index
    Index --> ES
```