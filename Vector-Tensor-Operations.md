## Norm

On the $n$-dimentional Euclidean space $\mathbb{R}^n$, the $l_p$-norm is defined as follows:

$$
\|\mathbf{x}\|_p=\left(\left|x_1\right|^p+\left|x_2\right|^p+\cdots+\left|x_n\right|^p\right)^{1 / p}
$$

For $p = 1$ we get the Manhattan norm (Manhattan distance, L1 norm), for $p = 2$ we get the Euclidean norm (Euclidean distance, L2 norm). In Machine Learning, the norm (usually L2 norm) is used to normalize vectors to compute the similaritiy of two vectors or for regularization that add constraints to parameters to avoid the risk of overfitting.

In Python, the L2 norm can be computed using build-in operations or a numpy function.

```python
x = np.array([1, 2])
x_1, x_2 = x

sum(x**2)**0.5    #=> 2.236...
np.linalg.norm(x) #=> 2.236...
```

## Normalization

```python
def normalize(v: np.array) -> np.array:
    l2_norm = np.linalg.norm(v)
    return v / l2_norm
```

<img width="480" src="https://user-images.githubusercontent.com/883148/208326075-0c007c7f-a8eb-429f-8032-f0603d26d767.png">


## Distance Measures for Vectors

- Euclidean Distance
  - Distance = 0: Identical
  - Also referred to as the L2 Distance
  - Euclidean Distance(u, v) = (2 - (2 * (1 - Cosine Similarity(u, v))) ** 2
- Cosine Similarity
  - Similarity = 1: Identical
  - Cosine Distance = 1 - Cosine Similarity
  - Cosine Similarity(u, v) = 1 - ((Euclidean Distance(u, v) ** 2) / 2.0)
- Dot Product (Distance)
  - Dot Product ∈ Inner Product
  - Cosine Similarity = Dot Product of Normalized Vectors
- Manhattan Distance 
- Minkowski Distance
- Hamming Distance

```python
def euclidean_distance(u: np.array, v: np.array) -> np.array:
    u, v = normalize(u), normalize(v)
    return (sum((u[i] - v[i]) ** 2 for i in range(len(u)))) ** 2

def euclidean_distance2(u: np.array, v: np.array) -> np.array:
    return (2 - (2 * cosine_similarity(u, v))) ** 0.5

def cosine_similarity(u: np.array, v: np.array) -> np.array:
    return dot(u, v) / (norm(u) * norm(v))

def cosine_similarity2(u: np.array, v: np.array) -> np.array:
    u, v = normalize(u), normalize(v)
    return 1 - ((euclidean_distance(u, v) ** 2) / 2.0)
    
def dot_product_similarity(u: np.array, v: np.array) -> np.array:
    u, v = normalize(u), normalize(v)
    return dot(u, v)
```

## Vector/Tensor Operations

### Numpy

```python
np.dot(normalize(u), normalize(v))
normalize(u) @ normalize(v)
np.matmul(normalize(u)), normalize(v))
np.einsum("ij,ij->i", [normalize(a)], [normalize(b)])
```

### PyTorch

```python
query_embs = torch.tensor([
    [1.0, 1.0],
    [-1.0, -1.0],
])
doc_embs = torch.tensor([
    [1.0, 1.0],
    [1.0, -1.0],
])

print(torch.dot(query_embs[0], doc_embs[0])) # Dot product of two vectors
print(torch.tensordot(query_embs[0], doc_embs[0], dims=1))

print(torch.nn.functional.normalize(query_embs))

print(query_embs * doc_embs) # Element-wise matrix multiplication, then
print((query_embs * doc_embs).sum(-1).unsqueeze(1))
print((query_embs * doc_embs).sum(-1).view(-1, 1))
print((query_embs * doc_embs).sum(-1).reshape(-1, 1))
print((query_embs * doc_embs).sum(1, keepdim=True))

print(torch.matmul(query_embs, doc_embs.T)) # Matrix product of two tensors
print(query_embs @ doc_embs.T)
print(torch.mm(query_embs, doc_embs.T))
print(torch.mv(query_embs, doc_embs[0].T))
print(torch.einsum("ij,kj->ik", query_embs, doc_embs))

print(torch.bmm(query_embs.unsqueeze(1), doc_embs.unsqueeze(2)).squeeze(2))

print(torch.nn.CosineSimilarity()(query_embs, doc_embs)) # Cosine Similarity of two tensors
print(torch.nn.functional.cosine_similarity(query_embs, doc_embs))
```