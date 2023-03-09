## Norm

On the $n$-dimentional Euclidean space $\mathbb{R}^n$, the $l_p$-norm is defined as follows:

$$
\|\mathbf{x}\|_p=\left(\left|x_1\right|^p+\left|x_2\right|^p+\cdots+\left|x_n\right|^p\right)^{1 / p}
$$

For $p = 1$ we get the Manhattan norm (Manhattan distance, L1 norm), for $p = 2$ we get the Euclidean norm (Euclidean distance, L2 norm). In Machine Learning, the norm (usually L2 norm) is used to normalize vectors to compute the similaritiy of two vectors or for regularization that add constraints to parameters to avoid the risk of overfitting.

In Python, L2 norm can be computed using build-in operations or a NumPy function.

```python
x = np.array([1, 2])

sum(x**2)**0.5    #=> 2.236...
np.linalg.norm(x) #=> 2.236...
```

## Normalization

To normalize a vector, divide it by the norm of the vector.

```python
def normalize(v: np.array) -> np.array:
    l2_norm = np.linalg.norm(v)
    return v / l2_norm
```

As the norm of a vector is the distance from the origin,　the above formula converts a vector to a unit vector whose distance from the origin (length) is 1 as illustrated below ( $p = 2$ ).

<img width="480" src="https://user-images.githubusercontent.com/883148/208326075-0c007c7f-a8eb-429f-8032-f0603d26d767.png">

## Distance Measures for Vectors

In machine learning, we usually care two vectors are similar. There are several measures and their relationship is as follows.

- Euclidean Distance
  - 0 means that two vectors are identical
  - Euclidean Distance(u, v) = (2 - (2 * (1 - Cosine Similarity(u, v)))**2
- Cosine Similarity
  - 1 means that two vectors are identical
  - Cosine Distance = 1 - Cosine Similarity
  - Cosine Similarity(u, v) = 1 - ((Euclidean Distance(u, v)**2) / 2.0)
- Dot Product
  - Dot Product ∈ Inner Product
  - Cosine Similarity = Dot Product of Normalized Vectors

They can be implemented as shown below.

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

NumPy provides several ways to calculate Cosine Similarity.

```python
u = np.array([[1.0, 1.0], [-1.0, -1.0]])
v = np.array([[1.0, 1.0], [1.0, -1.0]])

u /= np.linalg.norm(v, axis=1)
v /= np.linalg.norm(v, axis=1)

print(np.dot(u, v.T))    #=> [[1.00000000e+00, -2.23711432e-17], [-1.00000000e+00  2.23711432e-17]]
print(np.matmul(u, v.T)) #=> [[1.00000000e+00, -2.23711432e-17], [-1.00000000e+00  2.23711432e-17]]
print(u @ v.T)           #=> [[1.00000000e+00, -2.23711432e-17], [-1.00000000e+00  2.23711432e-17]]

print(np.einsum("ij,kj->ik", u, v)) #=> [[1., 0.], [-1. 0.]]
print((u * v).sum(1))               #=> [1., 0.]
print(np.einsum("ij,ij->i", u, v))  #=> [1., 0.]
```

### PyTorch

PyTorch provides similar methods to NumPy.

```python
u = torch.tensor([[1.0, 1.0], [-1.0, -1.0]])
v = torch.tensor([[1.0, 1.0], [1.0, -1.0]])

u = torch.nn.functional.normalize(u)
v = torch.nn.functional.normalize(v)

# Dot Product of vectors
print(torch.dot(u[0], v[0]))               #=> tensor(1.0000)
print(torch.tensordot(u[0], v[0], dims=1)) #=> tensor(1.0000)

# Matrix multiplication
print(torch.mv(u, v[0].T))             #=> tensor([ 1.0000, -1.0000])
print(torch.mm(u, v.T))                #=> tensor([[ 1.0000,  0.0000], [-1.0000,  0.0000]])
print(torch.matmul(u, v.T))            #=> tensor([[ 1.0000,  0.0000], [-1.0000,  0.0000]])
print(u @ v.T)                         #=> tensor([[ 1.0000,  0.0000], [-1.0000,  0.0000]])
print(torch.einsum("ij,kj->ik", u, v)) #=> tensor([[ 1.0000,  0.0000], [-1.0000,  0.0000]])

# Element-wise matrix multiplication, then
print((u * v).sum(1, keepdim=True))                         #=> tensor([[1.0000], [0.0000]])
# Matrix multiplication in batches
print(torch.bmm(u.unsqueeze(1), v.unsqueeze(2)).squeeze(2)) #=> tensor([[1.0000], [0.0000]])
# einsum can also be used
print(torch.einsum("ij,ij->i", u, v))                       #=> tensor([1.0000, 0.0000])

# Cosine Similarity of two vectors
print(torch.nn.CosineSimilarity()(u, v))           #=> tensor([1.0000, 0.0000])
print(torch.nn.functional.cosine_similarity(u, v)) #=> tensor([1.0000, 0.0000])
```