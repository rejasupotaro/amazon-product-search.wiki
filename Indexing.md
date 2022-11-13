- https://beam.apache.org/
- https://cloud.google.com/blog/products/data-analytics/ml-inference-in-dataflow-pipelines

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