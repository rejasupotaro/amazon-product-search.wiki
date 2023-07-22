# Overview

Nearest Neighbor Search is a common problem in computer science that involves finding data points that have the smallest distance or similarity measure to a given query point within a dataset.

# Distance Measures of Vectors

https://github.com/rejasupotaro/amazon-product-search/wiki/Vector-and-Tensor-Operations#distance-measures-for-vectors

# Brute-Forch KNN Search

<img src="https://github.com/rejasupotaro/amazon-product-search/assets/883148/102062f5-5f1b-42fb-aa4c-ca6c92cdda8c" width="480">

https://www.youtube.com/watch?v=rI2EBUEMfTk

```python
import heapq

def k_closest(query: list[float], docs: list[list[float]], k: int) -> list[list[int]]:
    dists = [(euclidean_distance(query, doc), doc) for doc in docs]        
    heapq.heapify(dists)
    return [heapq.heappop(dists)[1] for _ in range(k)]

k_closest(
    query=[0.5, 0.5],
    docs=[[0.8, 0.8], [0.4, 0.4], [-1.0, -1.0]],
    k=2,
)
# => [[0.4, 0.4], [0.8, 0.8]]
```

This cannot be faster than O(N) because `distance(query, doc)` is called N times, where N is the number of docs (We have 15,000,000 docs in the `items` index).

# ANN Search

If it is fast enough, we allow returning approximate neighbors instead of exact neighbors.

The objective is to construct a data structure that enables us to find the nearest points to any query point in sublinear time. There are various types of methods available, including hash-based, tree-based, graph-based, and product quantization approaches.

## Hash-based

## Tree-based

## Graph-based

#### Product Quantization