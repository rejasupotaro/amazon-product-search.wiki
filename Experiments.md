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

name | fields | top_k
-- | -- | --
title | product_title | 100
title^1,bullet_point^1 | product_title^1,product_bullet_point^1 | 100
title^2,bullet_point^1 | product_title^2,product_bullet_point^1 | 100
title^5,bullet_point^1 | product_title^5,product_bullet_point^1 | 100
title^10,bullet_point^1 | product_title^10,product_bullet_point^1 | 100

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

- 10,000 docs
- 5,000 queries

name | fields | top_k
-- | -- | --
sparse | product_title | 100
dense | product_title | 100
hybrid | product_title | 100

### Results

variant | total_hits | zero_hit_rate | recall | map | ndcg
-- | -- | -- | -- | -- | --
sparse | 819 | 0.1598 | 0.0238 | 0.5916 | 0.7314
hybrid | 891 | 0 | 0.0258 | 0.5638 | 0.7142
dense | 100 | 0 | 0.0193 | 0.3738 | 0.5747

