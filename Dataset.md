# Overview

In this project, I'm experimenting with the product search dataset introduced in [Shopping Queries Dataset: A Large-Scale ESCI Benchmark for Improving Product Search](https://arxiv.org/abs/2206.06588) published by Amazon. You can download the dataset from https://github.com/amazon-science/esci-data. It contains the three files below:

- `shopping_queries_dataset_products.parquet` (Product Catalogue)
- `shopping_queries_dataset_examples.parquet` (Relevance Judgements)
- `shopping_queries_dataset_sources.csv` (Query Sampling Source)

In the following sections, we walk through how they look. Because I'm primarily working on Japanese search systems, the following analysis is based on the Japanese data where `product_locale == "jp"`.

# Product Catalogue

It contains 339,061 rows. While almost all products have titles, 56% of the items appear to have no description.

| column               | dtype   |   nan_rate |   mean_length |
|:---------------------|:--------|------------:|--------------:|
| product_id           | object  | 0           |      10       |
| product_title        | object  | 5.89864e-06 |      61.9468  |
| product_description  | object  | 0.559306    |     154.465   |
| product_bullet_point | object  | 0.260617    |     192.079   |
| product_brand        | object  | 0.172243    |       8.21589 |
| product_color        | object  | 0.545067    |       2.68352 |
| product_locale       | object  | 0           |       2       |

I exclude products with no description from the analysis.

<details>

<summary>Products with no description</summary>

| product_id | product_title | product_description | product_bullet_point | product_brand | product_color | product_locale |
|--|--|--|--|--|--|--|
| B087P61VVL | nan | nan | nan | MINI-LOVE | nan | jp |
| B082VPGY96 | nan | nan | nan | メイドインたんたん | nan | jp |

</details>

I checked the distribution of text lengths. It turns out that the titles are longer than I expected. The longest was 400 characters, which seems to be the upper limit set by the platform. The color field also looks strange. It is possible that they are more like sentences than just common color names, such as "赤" (1 character), "群青" (2 characters), etc.

|       |   title_length |   description_length |    brand_length |   color_length |
|:------|------------:|------------------:|-------------:|-----------------:|
| count | 339059      |        149422     | 280660       |     154250       |
| mean  |     61.9471 |           350.505 |      9.92549 |          5.89872 |
| std   |     39.4298 |           329.388 |      5.98189 |          4.774   |
| min   |      1      |             1     |      1       |          1       |
| 25%   |     33      |           110     |      6       |          4       |
| 50%   |     53      |           248     |      8       |          4       |
| 75%   |     81      |           497     |     13       |          7       |
| max   |    400      |          3940     |     91       |        100       |

The paper provides the definition of each field.

> - product_title: the title of the product as it appears on the amazon.com site
> - product_description: the product description field as it appears in the amazon.com site
> - product_bullet_point: the bullet point descriptions of the product as it appears on the amazon.com site
> - product_brand: string representing the brand of the product
> - product_color: string representing the color of the product, if applicable

Let's look into each field in detail.

## Title

Titles usually seem to consist of the product name and their attributes as shown below.

> 携帯スーツケース ドール専用収納箱 防災用ボックス リアルドール用多機能備品箱 大容量収納ケース140センチ

> Duduma 偏光 レンズ メンズスポーツサングラス 超軽量 UV400 紫外線をカット ／ 自転車／釣り／野球／テニス／ゴルフ／レース／ランニング／ドライブ T90 (ブラックマットフレーム/ブラックレンズ)

> スマホケース iPhone XS MAX ケース フカップル おしゃれ iPhoneケース 携帯ケース 耐衝撃 すり傷防止 ワイヤレス充電対応 TPU素材 IMDプロセス 耐摩耗性、色あせなどの耐光性に優れています ブラック (iPhone XS MAX, she)

Examples of products with short titles are as follows. I wonder if they are valid products sold on Amazon.

| product_id | product_title | product_description | product_bullet_point | product_brand | product_color |
|--|--|--|--|--|--|
| B07FCTYPZN | R | nan | nan | nan | nan |
| B085ZPT4LZ | 靴 | nan | nan | CosyInSofa | nan |
| B077KKDTZ5 | 光 | nan | nan | nan | nan |
| B082NZYM8Y | 点 | nan | nan | nan | nan |
| B00SF9OGM6 | 暁 | nan | nan | フロンティア ワークス | nan |
| B000BV7SSU | Z | nan | nan | バップ | nan |
| B087D7QXRT | 8 | nan | nan | nan | nan |
| B07YYNTVVB | 雨 | nan | nan | nan | nan |
| B01J4A49S0 | 謎 | nan | nan | nan | nan |
| B0191S7MH0 | 1 | nan | nan | nan | nan |

Products with long titles are more interesting; they stuff a lot of keywords (model names?) into one line.

> Achim+Home+Furnishings+%e3%83%90%e3%83%83%e3%83%95%e3%82%a1%e3%83%ad%e3%83%bc%e3%83%81%e3%82%a7%e3%83%83%e3%82%af+%e3%82%ae%e3%83%a3%e3%82%b6%e3%83%bc+%e3%82%b9%e3%83%af%e3%83%83%e3%82%b0+%e3%82%a6%e3%82%a3%e3%83%b3%e3%83%89%e3%82%a6%e3%82%ab%e3%83%bc%e3%83%86%e3%83%b3+%e3%83%9a%e3%82%a2+72%e3%82%a4%e3%83%b3%e3%83%81+x+63%e3%82%a4%e3%83%b3%e3%83%81+%e3%83%8d%e3%82%a4%e3%83%93%e3%83%bc%26%e3%82%a2% (400 characters)

> 対応交換用電池 Sokkia and GRX1 GPS receivers CX CX-101 CX-103 DX series total stations ES NET1200 OS FX PS SDL30M 10 SDL30M 30R SET2 30RK SET2 30RK3 SET210 SET230R SET230R3 SET230RK SET230RK3 SET3 30RK3 SET30R SET30R3 SET310 SET330 SET330R SET330R3 SET330RK SET330RK3 SET5 30RK SET5 30RK3 SET510 SET530R SET530R3 SET530RK SET530RK3 SET6 30RK SET610 SET630R SET630R3 SET630RK SETX total station (386 characters)

> LCL Brother用 ブラザー用 LC3111-4PK LC3111 LC3111BK LC3111C LC3111M LC3111Y （4色セット ブラック シアン マゼンタ イエロー） 互換インクカートリッジ 対応機種： DCP-J978N-W/DCP- DCP-J982N-W/DCP-J982N-B/DCP-J582N/ MFC-J903N/DCP-J978N-B/DCP-J978N-W/ DCP-J973N/DCP-J972N/DCP-J587N/DCP-J577N/DCP-J572N/MFC-J898N/MFC-J893N/MFC-J998DN /MFC-J998DWN/MFC-J738DN/MFC-J73 (314 characters)

## Description

Information that is not useful to searchers may be included in the description field.

```
<b><br>商品紹介<br></b><br><b>1、Dudumaの特別なところのを発見</b><br><br> 超軽量TR90フレーム：あなたはサングラスを着けていることをほとんど感じません！<br><br> TR90フレームは、最も快適なフィット感と比類を見ない耐久性を提供します。<br><br> 素晴らしいファッションの限定スポーツサングラスはスキー、ゴルフ、サイクリング、ランニング、釣り、ドライブ、クリケットや全てのアウトドアのスポーツに適しています。<br><br><b>2、特点と利点</b><br><br> カラフルなラインと美的な外観<br><br> クールなファッションスタイルはユニセックスです。<br><br> 偏光のブラックレンズサングラスは本当の色を復元するのに役立ちます。<br><br> 偏光レンズは光の反射と分散を軽減するのに役立ちます。<br><br> 女性、男の子と女の子のためのクールなサングラスをデザインします。<br><b><br>付属品<br></b><br> 1* ハード保護ケース<br><br> 1* クリーニングクロス<br><br> 1* ソフトサングラスポーチ<br><b><br>注意<br></b><br> 損傷を避けるために、ペーパータオルや衣服で拭かず、家庭用洗剤と石鹸の使用を避けてください。<br><br> いくつかの優しい石鹸はレンズを傷つけないが、市販されている商品の中にはレンズコーティングを徐々に損傷する強力な石鹸があります。<br>

ソフト ＆ ハード ケース はランダムとなります。<br> また、弊社都合により 付属品 メガネケース は変更させて頂く場合が御座います。ご了承下さい。<br> 素人寸法の為、多少の誤差はご了承くださいませ。<br> 商品写真は、撮影条件などのの影響により、実物とは色味に多少の差異がみられる場合が御座います。<br> あらかじめご了承いただきますようお願い申し上げます。<br> <br>
```

It appears that sellers can put HTML tags such as `<b>`, `<br>`, `<p>`, `<ul>`, etc.

## Bullet Point

The bullet point field appears to list attributes related to the product.

```
偏光レンズ:99%のUV400保護コーティング、有害な紫外線を100％ブロック、乱反射をカットして心地良い光を取り込むことで目への負担を軽減してくれます。レンズは7枚4層です。1枚目の層は、偏光層です。 2，3枚目の層は、耐久性を増すために、層を結合しています。4，5枚目の層は、紫外線を吸収するUV保護層です。 6，7枚目の層は、飛散防止層です。
真のRVレンズ：我々は使用した材料がすべて最高だと自負しています。当社のレンズは高品質のレンズで製造され、眩しさのない世界をあなたは見ることができます。様々なアウトドア活動で傷つけられないあなたの目を保護して、目の疲労を軽減します。同時に、私たちのメガネは、衝撃に強く傷つきにくいです。
耐久性に優れた柔軟で快適なフレーム：私たちのサングラスフレームは、最高品質のTR90素材で製造されています。そして超軽量、耐衝撃です。弾力性のあるフレームが顔に快適であり、これは屋外の自転車、釣り、野球、テニス、ゴルフ、スキー、ランニング、ドライブや他のさまざまなスポーツ活動に従事しているとき、理想的な選択です。
ファッションの設計：ファッションの設計は主に全体的なラインと多彩なレンズに反映されています。様々なスタイルにあってかけて快適に感じます。ユニセックスの理想的な選択です。
ベストギフトの選択：あなたの家族、恋人や友人がアウトドア愛好家、釣り人、ドライバー、スポーツ選手であれば、Dudumaサングラスが最良の選択です。そして誕生日、クリスマス、バレンタインデー、母の日、父の日、感謝祭の日や記念日などの高品質な贈り物に最良の選択です。
```

```
【 セット内容 】 ： オリジナルバンブーメガネケース・マイクロファイバークロスケース・商品保証書
【 カラーレンズ 】 ： ライトグレー/ブラック ライトイエロー/ブラック ライトブルー/ブラック ライトグリーン/レオパード ライトピンク/ブラック \u200bライトブルー/マッドブラック ライトグレー/スモーククリア・ガン ライトブルー/ミルキーグレー・ガン ライトブラウン/ミルキーベージュ・ゴールド グリーン/シャンパンゴールドクリア・ゴールド ライトブラウン×ブル
【 クリアレンズ 】 ： クリア/ブラック クリア/レオパード クリア/マッドブラック クリア/ブラウン クリア/マッドレオパード クリア/ブラック・ゴールド クリア/レオパード・ゴールド 【 ミラーレンズ 】 ： ブルー(ミラー)/マッドブラック ピンク(ミラー)/マッドブラック シルバー(ミラー)/マッドブラック シルバー(ミラー)/マッドレオパード
【 ダブルカラーレンズ 】 ： ライトスモーク×イエロー/マッドブラック ライトパープル×グリーン/マッドブラック ライトスモーク×ピンク/ブラック ライトブラウン×イエロー/ブラック ライトオレンジ×スモーク/レオパード ライトブルー×イエロー/マッドブラック
【 NEWカラー 】 ： クリア/スモーククリア クリア/ミルキーグレー クリア/ミルキーベージュ・ゴールド
```

We can see that this field contains newlines.

```python
> df["product_bullet_point_num_lines"] = df["product_bullet_point"].apply(lambda s: len(s.splitlines()) if isinstance(s, str) else None)
> df["product_bullet_point_num_lines"].describe()
count    250696.000000
mean          4.145451
std           1.337167
min           1.000000
25%           3.000000
50%           5.000000
75%           5.000000
max          11.000000
```

## Brand

It contains 58,417 unique brands. It appears that not normalized company/brand/product names are in this field.

- Company: "ウォルト・ディズニー・ジャパン株式会社", "コナミ株式会社", ...
- Compnay with synonym: "ソニー(SONY)", "SONY(ソニー)", "adidas(アディダス)", ...
- Product: "プレイステーション", "かっぱえびせん", ...

The most common brand is "ノーブランド品". Is it equivalent to None?

![](https://user-images.githubusercontent.com/883148/199227718-656f57c5-5642-46fa-aaef-b8fb9026c6c4.png)

## Color Name

It contains 41,730 unique colors. The distribution of color names is as follows.

![](https://user-images.githubusercontent.com/883148/199227763-93c786c5-f38d-4578-b5fa-236237f6fdb6.png)

This field contains unnormalized color names. For example, "Black" can be represented as "黒", "黑", "黒色", "漆黒", "クロ", "くろ", "Black", "BLACK", "black", "ブラック", "メタルブラック", etc. In addition, it can contain multiple colors such as "ブラック/ライトブルー", "赤、青、緑、黄", "色とりどり", and "多様な色".

I thought it was inevitable since the concept of color is subjective and color resolution can vary by category, but there are some that are no longer colors like "ホワイト（APP連携・音声でコントロール・遠距離操作可）", "半袖-猫の顔-ホワイト", "お買い得限定品", "歯みがきジェル いちご味", "11.1V 1200mAh 三本型", ...

# Relevance Judgements

`shopping_queries_dataset_examples.parquet` contains queries, product IDs, and the corresponding labels.

| example_id | query | query_id | product_id | product_locale | esci_label | small_version | large_version | split |
|--|--|--|--|--|--|--|--|--|
| 3502 | &ハニー シャンプー | 116 | B09GTY16XW | jp | S | 1 | 1 | train |
| 3503 | &ハニー シャンプー | 116 | B07WTBVY3S | jp | E | 1 | 1 | train |
| 3504 | &ハニー シャンプー | 116 | B07X4Y3WHX | jp | S | 1 | 1 | train |
| 3505 | &ハニー シャンプー | 116 | B07X8GQTCX | jp | E | 1 | 1 | train |
| 3506 | &ハニー シャンプー | 116 | B07XPBDWZ6 | jp | S | 1 | 1 | train |

It has 446,053 rows in total (train: 327,146, test: 118,907). Unlike the product catalog, there is no example with None, so there seems to be no need to filter out invalid rows.

| column       | dtype   |   nan_rate |   mean_length |
|:-------------|:--------|------------:|--------------:|
| example_id   | int64   |           0 |        nan    |
| query        | object  |           0 |         10.68 |
| product_id   | object  |           0 |         10    |
| query_locale | object  |           0 |          2    |
| esci_label   | object  |           0 |          6.9  |

## Query

It is said that most frequent queries are easy to solve with standard state-of-the-art search engine techniques. For this reason, they used a variety of sampling strategies to extract more _interesting_ or _challenging_ queries. The following lists the sampling strategies used for the dataset.

- **Behavioral**: Extract queries with untypical click distribution.
- **Price Pattern**: Extract queries with untypical price distribution.
- **Negations**: Extract queries with negations such as "2つ折り財布 小銭入れなし", "3人がけソファーカバー肘なし", and "26インチ 自転車 変速なし".
- **Parse Pattern**: Extract queries with some linguistic complexity.
  - Queries containing adjectives such as "安いヘッドセット" and "バッテリー 軽い".
  - Queries containing quantities such as "1.5倍巻き トイレットペーパー", "28センチ クッション", and "2歳 机 椅子".
- **Other**: Extract queries randomly and remove those that result in perfect or near-perfect results.

Note that this made the retrieval/ranking task more interesting, but also biased the sampled queries.

It contains 12,687 unique queries. Example queries are below.

- "30cm シフトノブ" and "30ｍｍビジネスバックル" (normalization is needed)
- "adidas スニーカー" and "ジャージ 半ズボン アディダス" (needs to deal with synonymy)
- "adidas紐なしスパイク", "ノースフェイスウィンドブレーカー" (no whitespace between terms)
- "a mazon" (typo: extra whitespace)
- "岸部露伴は動かない", "どうして野菜を食べなきゃいけないの" (expected to match lexically exaclty)
- "1 tb external hdd" (Non-Japanese queries)

## ESCI Label

Each query-result pair was manually annotated with Exact/Substitute/Complement/Irrelevant labels by humans trained on the task.

- **Exact**: Item satisfying all query specifications (e.g. product, material, and size)
  - Query: "単4 充電池 8本" => Product: "Amazonベーシック 充電池 単4形8個セット"
- **Substitute**: Items failing to fulfill some aspects of the query 
  - Query: "赤星 缶ビール" => Product: "サッポロラガー(赤星) 大瓶 x 6本"
- **Complement**: Items failing to fulfill the query, but could be used in combination with an exact item (e.g. track pants for "running shoes" query)
  - Query: "充電器 あいふぉん" => Product: "iPhone 充電ケーブル ライトニングケーブル"
- **Irrelevant**: Items failing to fulfill a central aspect of the query
  - Query: "風呂 ふた 溝なし" => Product: "重曹の激落ちくん 粉末タイプ 1kg"
  - Query: "カップ麺 札幌" => "九州ドライベジ 乾燥野菜 九州産 野菜&わかめ ミックス 100g 1袋 みそ汁の具 ラーメンの具 カップ麵の具 インスタントラーメン スープ 非常食"

I found the definition of judgment ambiguous. They estimated the accuracy of the human annotations by randomly sampling 100 cases and inspecting the assigned labels. While the overall agreement is 91%, the majority of the discrepancies (≈50% of them) were observed in irrelevant cases that were considered valid substitutes. A small percentage of discrepancies (about 15%) correspond to extreme cases, such as the confusion between Exact and Irrelevant, which probably is due to annotation mistakes.

### Examples of Judgements

Let's see some examples to grasp the sense of relevant signals.

### Examples of "Exact" pairs lexically matching

I extracted "Exact" pairs in which the product contained all the terms of the query.

| query | product_title |
|:---|:---|
| **プランター 木目調** | 鉢カバー **木目調** ウッドカバー １０号鉢用 インテリアカバー ウッド**プランター** |
| **人感センサー 電球** | パナソニック LED電球 E26口金 電球60形相当 電球色相当(7.8W) 一般**電球**・**人感センサー** LDA8LGKUNS |
| **バーベキューコンロ** | キャプテンスタッグ グリルマスターライト **バーベキューコンロ**(5段階調節機能付) M-6445 |
| **スパイダーマン tシャツ** | 子供服 キッズ 男の子 **スパイダーマン** **Tシャツ** ベビー 赤ちゃん 半袖 肌着 綿100% 変身Ｔシャツ ボーイズ 子供 幼児服 男児 寝間着 柔らかい 夏 お出かけ 90 100 110 120 130 140 |

It is not strange to be told that these are "Exact". You might find these examples boaring because we can retrieve those products using a lexical-based search engine without doing anything in particular. However, this is also valueable because it is not always true that products retrieved by lexical-based search engines = relevant.

So what if some of the query terms are not found in the product name?

### Examples of "Exact" pairs semantically matching

Now I extracted examples of "Exact" pairs where some of the terms in the query are not included in the product.

| query | product_title |
|:---|:---|
| **アイロン台 足なし** | アダム商会(Adamusyokai) **アイロン台** ホワイト 大 |
| **汗拭きシート** | GATSBY(ギャツビー) ギャツビー(GATSBY) **ボディペーパー** フリーズピーチ 30枚×3パック メンズ 大判 **ボディシート** |
| **紅茶いれる道具** | ヨシカワ コーヒープレス & **ティーサーバー** 750ml ゴールド ブラウニー SJ2226 |
| **ひよこちゃんのかくれんぼ** | **うずらちゃんのかくれんぼ** (幼児絵本シリーズ) |
| **アウトドアケトル** | **trangia(トランギア) ケトル** 0.9L TR324 |
| **クルマ 窓割る** | Aerser 緊急脱出用ハンマー **窓ガラスクラッシャー** 多機能 シートベルトカッター 日本語説明書付属 12ヵ月保証 カラー：黒色 |
| **水鉄砲 こども** | **スプラトゥーン2** スプラスコープ ネオングリーン |
| **スマホおとさない** | **カールコードストラップ** **コイルストラップ** 伸びる 太めタイプ ロック機能付き カラビナ リング キーチェーン **スマホ** **携帯** 定期 **落下**・盗難・紛失**防止** 太コイル ブラック 2個セット |
| **鉛筆キャップ可愛い** | [**鉛筆キャップ**]**えんぴつカバー**5本セット/Everyone’s Happy Bottle JUICE |

These were annotated by humans, so they are annotated not only with the given letterforms, but also with the knowledge that humans have. For example, "アイロン台 足なし" is implicitly transformed to [+アイロン台, -足]. "汗拭きシート" are "ボディシート" are considered to be synonyms. It seems to make advanced inferences that "ティーサーバー" is a "紅茶いれる道具". "ひよこちゃん" is a misnomer for "うずらちゃん", and "Trangia" is a brand that makes "アウトドア" products.

One major challenge for systems using Lexical-based search engines is to bridge this semantic gap between query and retrieval object.

### Examples of "Irrelevant" pairs that appear to be matching

I extracted "Irrelevant" pairs in which the product contained all the terms of the query.

| query | product_title |
| -- | -- |
| **king camp テント** | **KingCamp テント**マット エアーマット 自動膨張 2人用 枕付き 三段式構造 エアーベッド 耐水加工 防湿 防寒 キャンプ アウトドア テント泊 車中泊用 |
| **ダイニングテーブル** | 萩原 **ダイニングテーブル** ホワイト 片側ベンチタイプ 4点セット LDS-4934WH |
| **コットン** | クリーン ウォーム**コットン** オードパルファム 60ml |
| **ギターマガジン** | (CD付き) アコースティック・**ギター・マガジン** (ACOUSTIC GUITAR MAGAZINE) 2020年3月号 Vol.83 |
| **ipad12.9** | **12.9**インチ**iPad Pro**(第4世代)用Smart Keyboard Folio - 日本語 |

They look "Exact" to me as it meets all the requirements. Since labeling in any way cannot reduce noise to zero, we should probably create a noise-resistant algorithm or to heuristically remove labels that appear clearly erroneous.

### Label Distribution

The dataset contains many pairs labeled "exact" as shown below.

<img width="400" alt="Screen Shot 2022-12-11 at 8 59 55" src="https://user-images.githubusercontent.com/883148/206880120-ae39d322-7a58-494d-a578-2ab88850e6f6.png">

Some queries have a tiny number of non "exact" labels. A strategy to rationally select negatives for such queries would be necessary when training a ranking model.

| query | product_id | esci_label |
|--|--|--|
| ウエストバッグ | B089FJZPFR | E |
| ウエストバッグ | B088WQQQ5T | E |
| ウエストバッグ | B088QM3GFS | E |
| ウエストバッグ | B07TWSF1J3 | E |
| ウエストバッグ | B07MGXV69X | E |
| ウエストバッグ | B07KYGLSR1 | E |
| ウエストバッグ | B07KXPM6CV | E |
| ウエストバッグ | B07JZCJDL7 | E |
| ウエストバッグ | B07JJQZRQ3 | E |
| ウエストバッグ | B07BNKJF9S | E |
| ウエストバッグ | B078JD1MKF | E |
| ウエストバッグ | B01MZ7X0FR | E |
| ウエストバッグ | B01EKTHSEM | E |
| ウエストバッグ | B01DIP6PSO | I |
| ウエストバッグ | B004KJDGSA | E |
| ウエストバッグ | B07GS7MCCX | E |