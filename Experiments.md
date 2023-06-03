# Retrieval

## Different Fields

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | fields | top_k
-- | -- | --
title | product_title | 100
title,description | product_title,product_description | 100
title,bullet_point | product_title,product_bullet_point | 100
title,brand | product_title,product_brand | 100
title,color | product_title,product_color_name | 100
all | product_title,product_description,product_bullet_point,product_brand,product_color_name | 100

### Results

| variant            |   total_hits |   zero_hit_rate |   P@10 |   P@100 |   R@10 |   R@100 |   NDCG@10 |   NDCG@100 |
|:-------------------|-------------:|----------------:|-------:|--------:|-------:|--------:|----------:|-----------:|
| all                |          374 |          0.307  | 0.2557 |  0.209  | 0.1789 |  0.3114 |    0.1964 |     0.271  |
| title,brand        |           48 |          0.4281 | 0.2982 |  0.2805 | 0.1842 |  0.2822 |    0.2039 |     0.2622 |
| title,description  |          246 |          0.369  | 0.2451 |  0.2039 | 0.1705 |  0.2762 |    0.189  |     0.2501 |
| title,bullet_point |          289 |          0.3765 | 0.2382 |  0.1991 | 0.1661 |  0.2805 |    0.1828 |     0.2476 |
| title,color        |           47 |          0.4367 | 0.2835 |  0.2676 | 0.1706 |  0.2604 |    0.1906 |     0.2437 |
| title              |           47 |          0.456  | 0.2787 |  0.2621 | 0.1701 |  0.2593 |    0.1897 |     0.2425 |

## Different Weights

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | fields | top_k
-- | -- | --
title | product_title | 100
title^1,bullet_point^1 | product_title^1,product_bullet_point^1 | 100
title^2,bullet_point^1 | product_title^2,product_bullet_point^1 | 100
title^5,bullet_point^1 | product_title^5,product_bullet_point^1 | 100
title^10,bullet_point^1 | product_title^10,product_bullet_point^1 | 100

### Results

| variant                 |   total_hits |   zero_hit_rate |   P@10 |   P@100 |   R@10 |   R@100 |   NDCG@10 |   NDCG@100 |
|:------------------------|-------------:|----------------:|-------:|--------:|-------:|--------:|----------:|-----------:|
| title^10,bullet_point^1 |          289 |          0.3765 | 0.2542 |  0.2005 | 0.1805 |  0.2896 |    0.2001 |     0.2639 |
| title^5,bullet_point^1  |          289 |          0.3765 | 0.2526 |  0.2004 | 0.1792 |  0.2887 |    0.1978 |     0.2615 |
| title^2,bullet_point^1  |          289 |          0.3765 | 0.2468 |  0.1999 | 0.174  |  0.2855 |    0.1922 |     0.2564 |
| title^1,bullet_point^1  |          289 |          0.3765 | 0.2382 |  0.1991 | 0.1661 |  0.2805 |    0.1828 |     0.2476 |
| title                   |           47 |          0.456  | 0.2787 |  0.2621 | 0.1701 |  0.2593 |    0.1897 |     0.2425 |

## Synonym Expansion

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | fields | enable_synonym_expansion | top_k
-- | -- | -- | --
title | product_title | FALSE | 100
title,brand,color | product_title,product_description | FALSE | 100
title + query expansion | product_title,product_bullet_point | TRUE | 100
title,brand,color + query expansion | product_title,product_brand | TRUE | 100

### Results

variant | total_hits | zero_hit_rate | recall | ndcg | ndcg'
-- | -- | -- | -- | -- | --
title,brand,color + query expansion | 154 | 0.3345 | 0.3061 | 0.2763 | 0.3299
title,brand,color | 49 | 0.4101 | 0.2835 | 0.2636 | 0.3069
title + query expansion | 150 | 0.3829 | 0.2822 | 0.2554 | 0.3068
title | 47 | 0.456 | 0.2593 | 0.2425 | 0.2834

## Sparse vs. Dense

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | fields | top_k
-- | -- | --
sparse | product_title | 100
dense | product_vector | 100
hybrid (sparse * 1.0 + dense * 1.0) | product_title^1,product_vector^1 | 100
hybrid (sparse * 1.0 + dense * 5.0) | product_title^1,product_vector^5 | 100
hybrid (sparse * 1.0 + dense * 10.0) | product_title^1,product_vector^10 | 100
hybrid (sparse * 1.0 + dense * 20.0) | product_title^1,product_vector^20 | 100

### Results

| variant                              |   total_hits |   zero_hit_rate |   P@10 |   P@100 |   R@10 |   R@100 |   NDCG@10 |   NDCG@100 |
|:-------------------------------------|-------------:|----------------:|---------------:|----------------:|------------:|-------------:|----------:|-----------:|
| sparse * 1.0 + dense * 5.0  |          464 |           0     |         0.269  |          0.0651 |      0.2465 |       0.4807 |    0.2667 |     0.3923 |
| sparse * 1.0 + dense * 10.0 |          464 |           0     |         0.2693 |          0.0649 |      0.2471 |       0.4793 |    0.2672 |     0.3921 |
| sparse * 1.0 + dense * 1.0  |          464 |           0     |         0.2633 |          0.0648 |      0.2412 |       0.478  |    0.2599 |     0.3863 |
| sparse * 1.0 + dense * 20.0 |          464 |           0     |         0.2613 |          0.0608 |      0.239  |       0.4519 |    0.2605 |     0.3749 |
| dense only |          100 |           0     |         0.1807 |          0.0491 |      0.1688 |       0.3704 |    0.1843 |     0.2864 |
| sparse only |          374 |           0.307 |         0.2557 |          0.209  |      0.1789 |       0.3114 |    0.1964 |     0.271  |

# Reranking

## Different Rerankers

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | fields | enable_synonym_expansion | top_k | reranker
-- | -- | -- | -- | --
title | product_title | FALSE | 100 | NoOpReranker
title,bullet_point | product_title,product_description | FALSE | 100 | NoOpReranker
title + random reranker | product_title | FALSE | 100 | RandomReranker
title,bullet_point + random reranker | product_title,product_description | FALSE | 100 | RandomReranker

### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
title | 6652 | 0.0654 | 0.4676 | 0.494 | 0.6786
title,bullet_point | 7066 | 0.0638 | 0.4631 | 0.4724 | 0.6619
title + random reranker | 6652 | 0.0654 | 0.4676 | 0.1845 | 0.4485
title,bullet_point + random reranker | 7066 | 0.0638 | 0.4631 | 0.1758 | 0.4392