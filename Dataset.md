# Overview

In this project, we are experimenting with a product search dataset provided by Amazon. You can download the dataset from [here](https://www.aicrowd.com/challenges/esci-challenge-for-improving-product-search/dataset_files). [Shopping Queries Dataset: A Large-Scale ESCI Benchmark for Improving Product Search](https://arxiv.org/abs/2206.06588) elaborates on the dataset.

# Product Catalog

# Judgements

## Degree of Relevance

> The notion of binary relevance limits the customer experience. Specifically, classifying each product shown in response to a user query as being relevant or not typically yields detrimental results on user experience. For example, for the query “iPhone“, would an iPhone charger be relevant, irrelevant, or somewhere in between?

## Noise in annotation

## Label Distribution

The dataset contains many pairs labeled “exact“ as shown below.

![](https://user-images.githubusercontent.com/883148/198867553-1f55c0b1-a48f-4c89-8a5c-6020d485cfc0.png)

I computed NDCG on the shuffled dataset and it was 0.7478.

![](https://user-images.githubusercontent.com/883148/198869106-c12ec5da-3236-4c81-9aa6-c4fdda7941ac.png)

_"ウエストバッグ (NDCG: 0.9999)"_