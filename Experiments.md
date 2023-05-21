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

### Results

variant | total_hits | zero_hit_rate | recall | ndcg | ndcg'
-- | -- | -- | -- | -- | --
title,brand | 48 | 0.4281 | 0.2822 | 0.2621 | 0.3051
title,description | 246 | 0.369 | 0.2762 | 0.2502 | 0.3027
title,bullet_point | 289 | 0.3765 | 0.2805 | 0.2475 | 0.3034
title,color | 47 | 0.4367 | 0.2605 | 0.2437 | 0.285
title | 47 | 0.456 | 0.2593 | 0.2425 | 0.2834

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

variant | total_hits | zero_hit_rate | recall | ndcg | ndcg'
-- | -- | -- | -- | -- | --
title^10,bullet_point^1 | 289 | 0.3765 | 0.2897 | 0.2639 | 0.3137
title^5,bullet_point^1 | 289 | 0.3765 | 0.2887 | 0.2616 | 0.3123
title^2,bullet_point^1 | 289 | 0.3765 | 0.2855 | 0.2563 | 0.3086
title^1,bullet_point^1 | 289 | 0.3765 | 0.2805 | 0.2475 | 0.3034
title | 47 | 0.456 | 0.2593 | 0.2425 | 0.2834

## Synonym Expansion

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | fields | enable_synonym_expansion | top_k
-- | -- | -- | --
title | product_title | FALSE | 100
title,description | product_title,product_description | FALSE | 100
title,bullet_point | product_title,product_bullet_point | FALSE | 100
title,brand | product_title,product_brand | FALSE | 100
title,color | product_title,product_color_name | FALSE | 100
query expansion + title | product_title | TRUE | 100
query expansion + title,description | product_title,product_description | TRUE | 100
query expansion + title,bullet_point | product_title,product_bullet_point | TRUE | 100
query expansion + title,brand | product_title,product_brand | TRUE | 100
query expansion + title,color | product_title,product_color_name | TRUE | 100

### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
query expansion + title,brand | 6637 | 0.0458 | 0.4916 | 0.4823 | 0.6719
query expansion + title,color | 6629 | 0.0434 | 0.4823 | 0.4828 | 0.6727
query expansion + title | 6620 | 0.0512 | 0.4823 | 0.4823 | 0.6719
query expansion + title,description | 7017 | 0.049 | 0.4762 | 0.4598 | 0.6539
query expansion + title,bullet_point | 7112 | 0.0494 | 0.4761 | 0.4603 | 0.6546
title,brand | 6552 | 0.0608 | 0.4753 | 0.4888 | 0.6749
title,color | 6545 | 0.0566 | 0.4644 | 0.49 | 0.676
title | 6534 | 0.0676 | 0.4643 | 0.4892 | 0.6747
title,description | 6940 | 0.064 | 0.4587 | 0.4698 | 0.6604
title,bullet_point | 7035 | 0.064 | 0.4584 | 0.4693 | 0.6603

## Keyword Extraction

### Experimental Setup

- 50,000 docs
- 5,000 queries

name | fields | top_k
-- | -- | --
title | product_title | 100
title,description,bullet_point | product_title,product_description,product_bullet_point | 100
title,yake(description+bullet_point) | product_title,product_description_yake | 100
title,position_rank(description+bullet_point) | product_title,product_description_position_rank | 100
title,multipartite_rank(description+bullet_point) | product_title,product_description_multipartite_rank | 100

### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
title | 3946 | 0.1068 | 0.1146 | 0.5851 | 0.7288
title,multipartite_rank(description+bullet_point) | 4727 | 0.1036 | 0.1135 | 0.5738 | 0.7202
title,position_rank(description+bullet_point) | 4883 | 0.1048 | 0.1138 | 0.5677 | 0.7162
title,description,bullet_point | 5904 | 0.099 | 0.1156 | 0.557 | 0.7102
title,yake(description+bullet_point) | 4646 | 0.1026 | 0.1132 | 0.5521 | 0.7054

## Sparse vs. Dense

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | fields | dense_boost | top_k
-- | -- | -- | --
sparse | product_title | 1.0 | 100
dense | product_vector | 1.0 | 100
hybrid (sparse * 1.0 + dense * 1.0) | product_title,product_vector | 1.0 | 100
hybrid (sparse * 1.0 + dense * 5.0) | product_title,product_vector | 5.0 | 100
hybrid (sparse * 1.0 + dense * 10.0) | product_title,product_vector | 10.0 | 100
hybrid (sparse * 1.0 + dense * 20.0) | product_title,product_vector | 20.0 | 100

### Results

variant | total_hits | zero_hit_rate | recall | ndcg | ndcg'
-- | -- | -- | -- | -- | --
sparse | 47 | 0.456 | 0.2593 | 0.8082 | 0.9592
hybrid (sparse * 1.0 + dense * 5.0) | 141 | 0 | 0.4435 | 0.66 | 0.9422
hybrid (sparse * 1.0 + dense * 1.0) | 141 | 0 | 0.4433 | 0.6596 | 0.9419
hybrid (sparse * 1.0 + dense * 10.0) | 141 | 0 | 0.4402 | 0.6594 | 0.9423
hybrid (sparse * 1.0 + dense * 20.0) | 141 | 0 | 0.3943 | 0.6539 | 0.9438
dense | 100 | 0 | 0.3354 | 0.5511 | 0.9391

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