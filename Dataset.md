# Overview

In this project, we are experimenting with a product search dataset provided by Amazon. You can download the dataset from [here](https://www.aicrowd.com/challenges/esci-challenge-for-improving-product-search/dataset_files). [Shopping Queries Dataset: A Large-Scale ESCI Benchmark for Improving Product Search](https://arxiv.org/abs/2206.06588) elaborates on the dataset.

# Product Catalog

## Title

## Description

## Bullet Point

## Brand

There are 58,417 unique brands.

- "ウォルト・ディズニー・ジャパン株式会社", "コナミ株式会社", ...
- "プレイステーション", "かっぱえびせん", ...
- "ソニー(SONY)", "SONY(ソニー)", 
- "山善(YAMAZEN)", "SALONIA(サロニア)", "adidas(アディダス)", ...

## Color

There are 41,730 unique colors.

- "黒", "黑", "黒色", "漆黒", "クロ", "くろ", "Black", "BLACK", "black", "ブラック", "メタルブラック", ...
- "ブラック/ライトブルー", "赤、青、緑、黄", "色とりどり", "多様な色", ...
- "ホワイト（APP連携・音声でコントロール・遠距離操作可）", "半袖-猫の顔-ホワイト", ...
- "お買い得限定品", "歯みがきジェル いちご味", "11.1V 1200mAh 三本型", ...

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