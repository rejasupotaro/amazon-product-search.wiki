## Different Fields

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | is_sparse_enabled | is_dense_enabled | fields | top_k
-- | -- | -- | -- | --
title | TRUE | FALSE | product_title | 100
title,description | TRUE | FALSE | product_title,product_description | 100
title,bullet_point | TRUE | FALSE | product_title,product_bullet_point | 100
title,brand | TRUE | FALSE | product_title,product_brand | 100
title,color | TRUE | FALSE | product_title,product_color_name | 100

### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
title,brand | 6641 | 0.0614 | 0.4805 | 0.4873 | 0.676
title,color | 6633 | 0.06 | 0.4678 | 0.4866 | 0.6752
title | 6624 | 0.068 | 0.4685 | 0.4859 | 0.6746
title,bullet_point | 7117 | 0.066 | 0.4633 | 0.469 | 0.6619
title,description | 7027 | 0.0664 | 0.4628 | 0.4666 | 0.6601

## Different Weights

### Experimental Setup

- 339,059 docs
- 5,000 queries

name | is_sparse_enabled | is_dense_enabled | fields | top_k
-- | -- | -- | -- | --
title | TRUE | FALSE | product_title | 100
title^1,bullet_point^1 | TRUE | FALSE | product_title^1,product_bullet_point^1 | 100
title^2,bullet_point^1 | TRUE | FALSE | product_title^2,product_bullet_point^1 | 100
title^5,bullet_point^1 | TRUE | FALSE | product_title^5,product_bullet_point^1 | 100
title^10,bullet_point^1 | TRUE | FALSE | product_title^10,product_bullet_point^1 | 100

### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
title | 6601 | 0.071 | 0.4684 | 0.4905 | 0.6775
title^5,bullet_point^1 | 7079 | 0.0682 | 0.4703 | 0.4897 | 0.6772
title^10,bullet_point^1 | 7079 | 0.0682 | 0.4703 | 0.4897 | 0.6772
title^2,bullet_point^1 | 7079 | 0.0682 | 0.4721 | 0.4884 | 0.6764
title^1,bullet_point^1 | 7079 | 0.0682 | 0.4632 | 0.4689 | 0.6618



## Keyword Extraction

### Experimental Setup

- 10,000 docs
- 5,000 queries

name | is_sparse_enabled | is_dense_enabled | fields | top_k
-- | -- | -- | -- | --
title | TRUE | FALSE | product_title | 100
title,description,bullet_point | TRUE | FALSE | product_title,product_description,product_bullet_point | 100
title,yake(description+bullet_point) | TRUE | FALSE | product_title,product_description_yake | 100
title,position_rank(description+bullet_point) | TRUE | FALSE | product_title,product_description_position_rank | 100
title,multipartite_rank(description+bullet_point) | TRUE | FALSE | product_title,product_description_multipartite_rank | 100

### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
title | 824 | 0.161 | 0.0241 | 0.6041 | 0.7405
title,position_rank(description+bullet_point) | 1916 | 0.1568 | 0.0239 | 0.5883 | 0.7266
title,multipartite_rank(description+bullet_point) | 1562 | 0.1552 | 0.024 | 0.5819 | 0.7201
title,description,bullet_point | 2932 | 0.1486 | 0.0243 | 0.5678 | 0.7105
title,yake(description+bullet_point) | 1449 | 0.1538 | 0.0239 | 0.5569 | 0.7032

## Sparse vs. Dense

### Experimental Setup

- 10,000 docs
- 5,000 queries

name | is_sparse_enabled | is_dense_enabled | fields | top_k
-- | -- | -- | -- | --
sparse | TRUE | FALSE | product_title | 100
dense | FALSE | TRUE | product_title | 100
hybrid | TRUE | TRUE | product_title | 100

### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
sparse | 819 | 0.1598 | 0.0238 | 0.5916 | 0.7314
hybrid | 891 | 0 | 0.0258 | 0.5638 | 0.7142
dense | 100 | 0 | 0.0193 | 0.3738 | 0.5747

