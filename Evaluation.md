## Evaluation

[On information retrieval metrics designed for evaluation with incomplete relevance assessments](https://link.springer.com/article/10.1007/s10791-008-9059-7)

## Experiments

### Different Fields

#### Experimental Setup

- 339,059 docs
- 5,000 queries

name | is_sparse_enabled | is_dense_enabled | fields | top_k
-- | -- | -- | -- | --
title | TRUE | FALSE | product_title | 100
title,description | TRUE | FALSE | product_title,product_description | 100
title,bullet_point | TRUE | FALSE | product_title,product_bullet_point | 100
title,brand | TRUE | FALSE | product_title,product_brand | 100
title,color | TRUE | FALSE | product_title,product_color_name | 100

#### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
title,brand | 6641 | 0.0614 | 0.4805 | 0.4873 | 0.676
title,color | 6633 | 0.06 | 0.4678 | 0.4866 | 0.6752
title | 6624 | 0.068 | 0.4685 | 0.4859 | 0.6746
title,bullet_point | 7117 | 0.066 | 0.4633 | 0.469 | 0.6619
title,description | 7027 | 0.0664 | 0.4628 | 0.4666 | 0.6601