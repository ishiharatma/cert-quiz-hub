---
layout: default
title: AWS Certified Machine Learning Engineer - Associate (MLA-C01) 学習ガイド
---

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#074f4f'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# AWS Certified Machine Learning Engineer - Associate (MLA-C01) 学習ガイド

> 本ドキュメントは、AWS 公式の試験ガイド「AWS Certified Machine Learning Engineer - Associate (MLA-C01)」と認定の公式ページ、Amazon SageMaker AI などの AWS ドキュメントをもとに、日本語で受験する方向けに学習用としてまとめた非公式資料です。記載の誤りが含まれる可能性があるため、最新・正確な情報は必ず公式サイトをご確認ください。

> **注記**：SageMaker AI の Clarify・Model Monitor・Ground Truth・Augmented AI（A2I）は、2026-06-30 にメンテナンス状態（新規顧客は利用開始できず、既存顧客のみ継続利用可）が発表されました。本ガイドは現行の MLA-C01 試験ガイドに沿ってこれらのサービスを扱っています。詳細は [メンテナンス状態の AWS サービス](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) を参照してください。

## 目次

- [試験概要](#試験概要)
  - [試験のバージョン移行（MLA-C01 から更新版へ）](#試験のバージョン移行mla-c01-から更新版へ)
  - [対象となる受験者](#対象となる受験者)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 8 か条](#この試験の解き方判断原則-8-か条)
- [第 1 分野：機械学習（ML）のためのデータ準備（28%）](#第-1-分野機械学習mlのためのデータ準備28)
- [第 2 分野：ML モデルの開発（26%）](#第-2-分野ml-モデルの開発26)
- [第 3 分野：ML ワークフローのデプロイとオーケストレーション（22%）](#第-3-分野ml-ワークフローのデプロイとオーケストレーション22)
- [第 4 分野：ML ソリューションのモニタリング、保守、セキュリティ（24%）](#第-4-分野ml-ソリューションのモニタリング保守セキュリティ24)
- [よく出る「紛らわしいサービス」対比表](#よく出る紛らわしいサービス対比表)
- [参考資料](#参考資料)

---

## 試験概要

| 項目 | 内容 |
|---|---|
| 試験コード | MLA-C01 |
| レベル | アソシエイト |
| 問題数 | 65 問（採点対象 50 問＋採点対象外 15 問。採点対象外の問題はどれか明示されない） |
| 試験時間 | 130 分 |
| 出題形式 | 多肢選択（正解 1 つ・誤答 3 つ）、複数応答（5 つ以上の選択肢から 2 つ以上を選ぶ）。試験ガイドには並べ替え（3〜5 項目を正しい順序に並べる）と組み合わせ（3〜7 項目を対応付ける）の形式も記載されている |
| スコア | 100〜1,000 のスケールスコア |
| 合格点 | 720 |
| 採点モデル | 補整型（compensatory）。分野ごとの合格は不要で、試験全体で合格点に達すればよい |
| 未解答 | 不正解扱い。推測による解答にペナルティはない（＝必ず全問マークする） |
| 受験料 | 150 USD |
| 言語 | 英語、日本語、韓国語、簡体字中国語 |
| 受験方法 | ピアソン VUE のテストセンター、またはオンライン監督付き試験 |

> 並べ替え・組み合わせの問題は部分点がなく、すべての組を正しく答える必要があります。本サイトの想定問題集は 4 択形式のみです。

### 試験のバージョン移行（MLA-C01 から更新版へ）

公式の認定ページでは、この認定に更新版の試験（MLA-C02）が案内されています（ページ内の表では更新版が「ME1-C02」と表記されている箇所もあります）。公式ページで確認できた日付は次のとおりです。

| 日付 | 内容 |
|---|---|
| 2026 年 9 月 1 日 | 更新版の試験（ベータ）の登録受付開始 |
| 2026 年 9 月 28 日 | 英語で MLA-C01 を受験できる最終日 |
| 2026 年 9 月 29 日 | 更新版のベータ試験の配信開始（ベータ期間中は英語のみ） |
| 2027 年 1 月 13 日 | MLA-C01 を受験できる最終日（すべての言語） |
| 未定（TBD） | 更新版の一般提供（GA）の登録・配信開始。日本語・韓国語・簡体字中国語は GA 時に提供予定 |

- 公式ページの記載では、ベータ版の更新版は 170 分・85 問、受験料はベータ価格の 75 USD です。
- **日本語で受験する場合、2027 年 1 月 13 日までは MLA-C01 を受験できます**。本ガイドと想定問題集は MLA-C01 の試験ガイドに沿って作成しています。
- 公式ページの英語の最終日（9 月 28 日）と全言語の最終日（1 月 13 日）は別の記載です。受験予約の前に、必ず公式ページで最新の日程を確認してください。

### 対象となる受験者

- （本ガイドによる整理）SageMaker AI などの AWS サービスを使い、**ML ソリューションの構築・デプロイ・運用**を担う ML エンジニア、MLOps エンジニア、データエンジニア、DevOps エンジニア、バックエンド開発者
- データの取り込みから学習、デプロイ、監視までの**ライフサイクル全体**を、AWS のマネージドサービスで設計・実装・運用できること
- ML アルゴリズムの理論より、**「どのサービスや機能を、どの要件のときに使うか」**を判断できることが問われる

---

## 出題範囲と配点

| 分野 | 名称 | 配点 | タスク |
|---|---|---|---|
| 第 1 分野 | 機械学習（ML）のためのデータ準備 | **28%** | 1.1 データの取り込みと保存／1.2 データの変換と特徴量エンジニアリング／1.3 データの整合性確保とモデリング用の準備 |
| 第 2 分野 | ML モデルの開発 | 26% | 2.1 モデリングアプローチの選択／2.2 モデルのトレーニングと改良／2.3 モデルのパフォーマンス分析 |
| 第 3 分野 | ML ワークフローのデプロイとオーケストレーション | 22% | 3.1 既存アーキテクチャと要件に基づくデプロイインフラの選択／3.2 既存アーキテクチャと要件に基づくインフラの作成とスクリプト化／3.3 自動オーケストレーションツールによる CI/CD パイプラインの構築 |
| 第 4 分野 | ML ソリューションのモニタリング、保守、セキュリティ | 24% | 4.1 モデル推論のモニタリング／4.2 インフラとコストのモニタリングと最適化／4.3 AWS リソースの保護 |

配点は採点対象の問題に占める割合です。第 1 分野（データ準備）が最も重く、**データ準備＋モデル開発で半分以上**を占めます。一方で第 3・第 4 分野（デプロイと運用）も合わせて 46% あり、SageMaker の推論方式や監視機能の違いを正確に覚えることが合格の鍵になります。

---

## この試験の「解き方」：判断原則 8 か条

シナリオ問題では、要件の言葉からサービスや機能を絞り込むのが基本です。迷ったら次の観点で選択肢を比較してください。

1. **「運用負荷を最小に」ならマネージドサービス**：EC2 の自前運用やカスタムコードより、SageMaker、Glue、Firehose などのマネージドな選択肢を優先する。
2. **推論方式はトラフィックの形で決まる**：常時・低レイテンシ＝リアルタイム、散発的＝サーバーレス、大きなペイロード・長時間＝非同期、データセット一括＝バッチ変換。
3. **「コードをほとんど書かずに」ならローコード機能**：Data Wrangler、Canvas、Autopilot、JumpStart など。
4. **事前学習済み AI サービスで足りるならそれを選ぶ**：感情分析＝Comprehend、画像分析＝Rekognition、文書の文字抽出＝Textract、生成 AI＝Bedrock。
5. **バイアスと説明可能性は Clarify、学習中の問題は Debugger、本番の監視は Model Monitor**：時点（学習前・学習中・本番）で切り分ける。
6. **不均衡データでは正解率を信用しない**：見逃しが痛いなら再現率、誤検知が痛いなら適合率、しきい値に依存しない比較は AUC。
7. **セキュリティは最小権限・暗号化・閉域化の 3 点セット**：実行ロールの権限を絞る、KMS カスタマーマネージドキー、VPC エンドポイントとネットワーク分離。
8. **コスト削減は「止める・割り引く・合わせる」**：アイドル資源の停止、スポットや Savings Plans、適正なインスタンス選定（Inference Recommender、Inferentia）。

---

## 第 1 分野：機械学習（ML）のためのデータ準備（28%）

### 1.1 データの取り込みと保存

**主なキーワード**：Amazon S3、Amazon Data Firehose、Amazon Kinesis Data Streams、AWS DataSync、Amazon FSx for Lustre、Amazon EFS、Amazon EBS、SageMaker Feature Store、データ形式（Parquet、CSV、JSON、RecordIO）

#### データ形式の選び方

| 形式 | 特徴 | 向いている用途 |
|---|---|---|
| Apache Parquet / ORC | 列指向・高圧縮。必要な列だけを読める | Athena などでの分析、大規模な表形式データ |
| CSV | 行指向・人が読みやすい。圧縮効率は低い | 小規模データ、組み込みアルゴリズムの入力 |
| JSON / JSON Lines | 柔軟な構造を表せる | 半構造化データ、ログ |
| RecordIO / TFRecord | 学習フレームワーク向けのバイナリ | 画像などの高速な読み込み |

- 「一部の列だけを読む」「スキャン量を減らす」と出たら**列指向（Parquet）**。

#### 取り込みサービスの使い分け

| 要件 | 選ぶサービス |
|---|---|
| ストリーミングデータを S3 などへ**コードなしで配信** | Amazon Data Firehose |
| ストリーミングデータを**複数のコンシューマで独自処理** | Amazon Kinesis Data Streams |
| オンプレミスの NFS／SMB から**ファイルを移行・定期同期** | AWS DataSync |
| 大規模な ETL（Spark） | AWS Glue、Amazon EMR |

#### SageMaker のトレーニング入力モード

| モード | 動作 | 判断ポイント |
|---|---|---|
| File モード | 学習開始前にデータ全体をインスタンスのストレージにダウンロード | 既定のモード。大規模データでは開始までの待ち時間が長い |
| FastFile モード | S3 のオブジェクトをファイルとして見せ、読み込み時にストリーミング | 「全量ダウンロードを待たずに」「コード変更を最小限に」 |
| Pipe モード | S3 からデータをストリームで送る | ストリーム読み込みに対応したアルゴリズムやコードが必要 |

- 多数のインスタンスで**同じデータを高スループットで共有**する分散学習では、S3 とリンクした **Amazon FSx for Lustre** が定番。
- EBS は基本的に 1 インスタンスに接続するブロックストレージで、共有用途には向かない。

#### SageMaker Feature Store

- **オンラインストア**：最新の特徴量を低レイテンシで取得（推論時）。
- **オフラインストア**：特徴量の履歴を S3 に保持（学習時・バッチ処理）。
- 複数チームでの特徴量の**再利用**と、学習と推論の**特徴量の一貫性**が狙い。

**ひっかけ**：「Kinesis Data Streams＋自作コンシューマ」は実現できるが運用負荷が大きい。「運用負荷を最小に」なら Firehose。

### 1.2 データの変換と特徴量エンジニアリング

**主なキーワード**：SageMaker Data Wrangler、SageMaker Canvas、AWS Glue、AWS Glue DataBrew、Amazon EMR、SageMaker Processing、SageMaker Ground Truth、エンコーディング、スケーリング、変換

#### 前処理ツールの使い分け

| ツール | 特徴 |
|---|---|
| SageMaker Data Wrangler | 画面操作で組み込み変換を適用、データ品質と分析情報のレポート、処理ジョブなどへのエクスポート |
| AWS Glue（ETL ジョブ） | サーバーレスで Spark を実行、Data Catalog と連携 |
| AWS Glue DataBrew | ノーコードのデータクリーニング（レシピ） |
| Amazon EMR | Spark などのクラスターを柔軟に構成したい場合 |
| SageMaker Processing | 独自の前処理・評価スクリプトをマネージドなジョブとして実行 |

#### 特徴量エンジニアリングの定番

| 状況 | 手法 | 注意点 |
|---|---|---|
| 順序のないカテゴリ変数 | ワンホットエンコーディング | カテゴリ数が非常に多いと列が増えすぎる |
| 順序のあるカテゴリ変数（小・中・大） | 順序（ラベル）エンコーディング | 順序のないものに使うと誤った大小関係を学習する |
| 数値のスケールが大きく異なる | 標準化（平均 0・分散 1）、最小最大正規化 | 勾配降下法や距離ベースの手法で特に重要 |
| 右に裾を引いた分布 | 対数変換 | 予測後に指数で元に戻す |
| 連続値をグループ化したい | ビニング（区間分け） | 区間の決め方で情報量が変わる |
| テキスト | トークン化、TF-IDF、埋め込み | |

- 決定木系（XGBoost など）はスケーリングの影響を受けにくいが、線形モデル・ニューラルネットワーク・k-means などは影響を受けやすい。

#### データのラベル付け

- **SageMaker Ground Truth**：ラベリングジョブと作業者（プライベート、外部）を管理。自動データラベリングで人手の量を減らせる。
- **Amazon Augmented AI（A2I）**：推論結果の人によるレビューのワークフロー（ラベル付けではなく、推論後の確認）。

### 1.3 データの整合性確保とモデリング用の準備

**主なキーワード**：SageMaker Clarify（学習前バイアス）、AWS Glue Data Quality、Amazon Macie、クラス不均衡、データ分割、リーケージ、暗号化、匿名化

#### データ品質とバイアス

- **AWS Glue Data Quality**：DQDL でルール（一意性、完全性、値の範囲など）を定義して評価。パイプラインに組み込んで不合格時に停止できる。
- **SageMaker Clarify（学習前）**：クラスの不均衡（CI）、ラベル比率の差（DPL）など、属性ごとの偏りを数値で確認。
- **Amazon Macie**：S3 内の個人情報などの機密データを検出。検出後はマスキングや除外で対応する。

#### クラス不均衡への対処

| 手法 | 内容 |
|---|---|
| オーバーサンプリング | 少数クラスを複製・合成（SMOTE など）して増やす |
| アンダーサンプリング | 多数クラスを間引く（情報が減る点に注意） |
| クラスの重み付け | 損失関数で少数クラスの誤りを重くする（XGBoost の scale_pos_weight など） |
| 評価指標の見直し | 正解率ではなく再現率・適合率・F1・AUC を使う |

#### データ分割とリーケージ

- 学習・検証・テストに分け、**テストデータはモデル選択に使わない**。
- **時系列データはランダムに分割しない**。古い期間で学習し、新しい期間で検証する。
- 目的変数から作られた特徴量や、予測時点では得られない情報を特徴量に入れると**リーケージ**が起こり、検証スコアが過大評価される。

**ひっかけ**：検証スコアが「不自然に高い」のに本番で悪い、という設問はリーケージや分割方法の問題を疑う。

---

## 第 2 分野：ML モデルの開発（26%）

### 2.1 モデリングアプローチの選択

**主なキーワード**：AWS の AI サービス、Amazon Bedrock、SageMaker JumpStart、SageMaker 組み込みアルゴリズム、SageMaker Autopilot、SageMaker Canvas、独自スクリプト・独自コンテナ

#### 選択の順序（開発コストの小さい順）

1. **事前学習済みの AI サービス**で解決できるか（Comprehend、Rekognition、Textract、Transcribe、Translate、Personalize など）
2. **基盤モデル**を使うか（Bedrock で API 利用、JumpStart で SageMaker 上にデプロイ・ファインチューニング）
3. **AutoML／ローコード**（Autopilot、Canvas）
4. **組み込みアルゴリズム**（XGBoost、Linear Learner など）
5. **独自スクリプト（スクリプトモード）／独自コンテナ**

#### 代表的な組み込みアルゴリズム

| 課題 | アルゴリズム |
|---|---|
| 表形式の分類・回帰 | XGBoost、Linear Learner、k-NN |
| 時系列予測 | DeepAR |
| 異常検出 | Random Cut Forest、IP Insights |
| クラスタリング | k-means |
| 次元削減 | PCA |
| トピックモデル | LDA、NTM |
| テキスト分類・単語埋め込み | BlazingText |
| 推薦（疎なデータ） | Factorization Machines |
| 画像 | Image Classification、Object Detection、Semantic Segmentation |

**ひっかけ**：教師なし（k-means、PCA）はラベルの予測には使えない。「確率的な予測」「関連する多数の時系列」と出たら DeepAR。

### 2.2 モデルのトレーニングと改良

**主なキーワード**：SageMaker トレーニングジョブ、自動モデルチューニング（AMT）、過学習・未学習、正則化、早期停止、マネージドスポットトレーニング、チェックポイント、分散学習（データ並列・モデル並列）、SageMaker Debugger、ファインチューニング、転移学習

#### 過学習と未学習

| 状態 | 兆候 | 対処 |
|---|---|---|
| 過学習 | 学習損失は低いが検証損失が高い・上昇 | 正則化（L1/L2）、ドロップアウト、早期停止、データの追加、特徴量の削減 |
| 未学習 | 学習損失も検証損失も高い | モデルの表現力を上げる、特徴量の追加、学習の延長、正則化を弱める |

#### 主なハイパーパラメータの影響

- **学習率**：大きすぎると損失が振動・発散、小さすぎると収束が遅い。
- **バッチサイズ**：大きいとメモリ使用量が増える。
- **エポック数**：多すぎると過学習しやすい（早期停止と組み合わせる）。

#### 自動モデルチューニング（AMT）

| 戦略 | 特徴 |
|---|---|
| ベイズ最適化 | 過去の試行結果から次を選ぶ。少ない試行で良い値を見つけやすい |
| ランダム検索 | 並列実行しやすい |
| グリッド検索 | 全組み合わせを試す（カテゴリ型のパラメータ向け） |
| Hyperband | 見込みの低い試行を早期に打ち切る |

#### 学習のコストと規模

- **マネージドスポットトレーニング**：スポットインスタンスで学習コストを削減。中断に備えて**チェックポイント**を S3 に保存する。
- **データ並列**：モデル全体を各 GPU に複製し、データを分けて処理する（学習を速くしたい場合）。
- **モデル並列**：モデルを複数の GPU に分割する（**1 GPU のメモリに収まらない**場合）。

#### SageMaker Debugger

- 学習中のテンソル（勾配、重みなど）を収集し、**勾配消失・損失が下がらない・過学習**などを組み込みルールで検出。
- システムのリソース使用状況のプロファイリングにも使える。

### 2.3 モデルのパフォーマンス分析

**主なキーワード**：混同行列、正解率、適合率、再現率、F1、AUC-ROC、RMSE、MAE、SageMaker Clarify（説明可能性）、SageMaker Experiments、ベースライン、A/B 比較

#### 分類の指標

| 指標 | 意味 | 重視する場面 |
|---|---|---|
| 正解率 | 全体のうち当たった割合 | クラスが均衡しているとき |
| 適合率（Precision） | 陽性と予測したうち本当に陽性の割合 | 誤検知のコストが高い（例：スパム判定で正常メールを隔離したくない） |
| 再現率（Recall） | 本当の陽性のうち検出できた割合 | 見逃しのコストが高い（例：不正検出、病気の検出） |
| F1 スコア | 適合率と再現率の調和平均 | 両方のバランスを見たい |
| AUC-ROC | しきい値を変えたときの識別能力 | しきい値に依存せずモデルを比較したい |

#### 回帰の指標

| 指標 | 特徴 |
|---|---|
| RMSE | 誤差を二乗するため大きな誤差を強く罰する |
| MAE | 誤差の絶対値の平均。外れ値の影響を受けにくい |
| R²（決定係数） | モデルが分散をどれだけ説明できるか |

#### 説明可能性と実験管理

- **SageMaker Clarify**：SHAP による特徴量の寄与度（個々の予測、モデル全体）、学習後のバイアスメトリクス。
- **SageMaker Experiments**：試行ごとのパラメータ、指標、成果物を記録して比較。SageMaker では MLflow のマネージド環境も利用できる。

**ひっかけ**：不均衡データで「正解率 99%」は良いモデルとは限らない。

---

## 第 3 分野：ML ワークフローのデプロイとオーケストレーション（22%）

### 3.1 既存アーキテクチャと要件に基づくデプロイインフラの選択

**主なキーワード**：リアルタイム推論、Serverless Inference、非同期推論、バッチ変換、マルチモデルエンドポイント、マルチコンテナエンドポイント、推論パイプライン、Inference Recommender、エッジへのデプロイ

#### 推論方式の使い分け（最頻出）

| 方式 | 向いている要件 | 判断のキーワード |
|---|---|---|
| リアルタイム推論 | 継続的なトラフィック、低レイテンシの同期応答 | 「ミリ秒単位」「常時」 |
| Serverless Inference | 散発的なトラフィック、アイドル時間が長い | 「コールドスタートを許容」「使った分だけ」 |
| 非同期推論 | 大きなペイロード、長い処理時間、キューイング | 「数百 MB」「数十分」「結果は後で」「0 台までスケールイン」 |
| バッチ変換 | データセット全体の一括推論 | 「毎晩」「エンドポイント不要」 |

#### ホスティングの効率化

- **マルチモデルエンドポイント**：同じフレームワークの多数のモデルを 1 つのエンドポイントで共有し、必要に応じて S3 から読み込む。呼び出し頻度の低いモデルが大量にある場合に有効。
- **マルチコンテナエンドポイント**：異なるフレームワークのコンテナを 1 つのエンドポイントに配置。
- **推論パイプライン**：前処理・推論・後処理のコンテナを直列につなぐ。
- **SageMaker Inference Recommender**：インスタンスタイプなどの候補で負荷テストを行い、レイテンシ・スループット・コストを比較する。

**ひっかけ**：「十数分かかる処理」にリアルタイムやサーバーレスを選ばない。「毎晩一括」に常時稼働エンドポイントを選ばない。

### 3.2 既存アーキテクチャと要件に基づくインフラの作成とスクリプト化

**主なキーワード**：AWS CloudFormation、AWS CDK、SageMaker Python SDK、Amazon ECR、独自コンテナ（BYOC）、Application Auto Scaling、VPC、VPC エンドポイント

- **IaC**：CloudFormation や CDK で SageMaker のモデル、エンドポイント設定、エンドポイントを定義し、複数環境に同じ構成をデプロイする。
- **独自コンテナ**：イメージを **Amazon ECR** にプッシュし、モデル作成時にイメージ URI を指定する。モデルアーティファクトは S3 に置く。
- **自動スケーリング**：**Application Auto Scaling** で本番バリアントのインスタンス数を制御する。代表的な指標は **SageMakerVariantInvocationsPerInstance**（インスタンスあたりの呼び出し数）を使った目標追跡。スケジュールに基づくスケーリングも可能。
- **VPC での実行**：トレーニングジョブやエンドポイントを VPC のプライベートサブネットで実行できる。S3 へのアクセスには **S3 の VPC エンドポイント（ゲートウェイ型）**、SageMaker API やランタイムの呼び出しには **インターフェイス型 VPC エンドポイント（PrivateLink）** を使う。

**ひっかけ**：SageMaker エンドポイントのインスタンスは EC2 Auto Scaling グループでは管理しない。

### 3.3 自動オーケストレーションツールによる CI/CD パイプラインの構築

**主なキーワード**：SageMaker Pipelines、SageMaker Model Registry、SageMaker Projects、AWS CodePipeline、AWS CodeBuild、Amazon EventBridge、AWS Step Functions、Amazon MWAA、デプロイガードレール

#### オーケストレーション

| サービス | 特徴 |
|---|---|
| SageMaker Pipelines | ML ワークフローを処理・学習・評価・登録などのステップで定義。**条件ステップ**で評価結果に応じて分岐 |
| AWS Step Functions | AWS サービス全般をまたぐ汎用のワークフロー |
| Amazon MWAA | Apache Airflow のマネージド環境。既存の Airflow 資産を使う場合 |

#### モデルの管理とデプロイの自動化

- **SageMaker Model Registry**：モデルパッケージグループでバージョンを管理し、**承認ステータス**を記録する。
- **Amazon EventBridge**：Model Registry の状態変更イベントを検知して、CodePipeline や Lambda によるデプロイを起動する。
- **CodePipeline／CodeBuild**：ソースの変更をきっかけに、テスト、パイプラインの更新、デプロイを自動化する。

#### 安全なデプロイ（デプロイガードレール）

| 方式 | 内容 |
|---|---|
| ブルー/グリーン（一括） | 新しいフリートに全トラフィックを切り替える |
| カナリア | まず一部のトラフィックを移し、問題がなければ残りを移す |
| 線形 | 一定の割合ずつ段階的に移す |
| 自動ロールバック | 指定した CloudWatch アラームが発生すると元の構成に戻す |

**ひっかけ**：「承認後にだけデプロイ」は Model Registry の承認ステータス、「承認されたら自動で」は EventBridge。

---

## 第 4 分野：ML ソリューションのモニタリング、保守、セキュリティ（24%）

### 4.1 モデル推論のモニタリング

**主なキーワード**：SageMaker Model Monitor、データキャプチャ、ベースライン、データドリフト、モデル品質、バイアスドリフト、特徴量の寄与度のドリフト、A/B テスト、シャドウテスト

#### Model Monitor の 4 種類の監視

| 監視の種類 | 何を見るか | 必要なもの |
|---|---|---|
| データ品質 | 入力データの統計量・制約からの逸脱（ドリフト） | ベースライン、データキャプチャ |
| モデル品質 | 精度、RMSE などの予測性能 | データキャプチャ＋**グラウンドトゥルースのラベル** |
| バイアスドリフト | 属性ごとの予測の偏りの変化（Clarify と連携） | ベースライン、データキャプチャ |
| 特徴量の寄与度のドリフト | SHAP 値による寄与の変化（Clarify と連携） | ベースライン、データキャプチャ |

- 監視の前提として、エンドポイント設定で**データキャプチャ**を有効にし、リクエストとレスポンスを S3 に記録する。
- 監視結果は CloudWatch に出力でき、アラームで通知や再学習の起動につなげられる。

#### 新しいモデルの検証

- **A/B テスト**：本番バリアントの重みでトラフィックを分け、新モデルの応答も利用者に返る。
- **シャドウテスト**：本番リクエストの複製を新モデルにも送り、**利用者には既存モデルの応答だけを返す**。

### 4.2 インフラとコストのモニタリングと最適化

**主なキーワード**：Amazon CloudWatch（ModelLatency、OverheadLatency、Invocations）、AWS Cost Explorer、コスト配分タグ、SageMaker Savings Plans、スポットインスタンス、AWS Inferentia、AWS Trainium、Inference Recommender、アイドル停止

#### 主な CloudWatch メトリクス（エンドポイント）

| メトリクス | 意味 |
|---|---|
| Invocations | 呼び出し回数 |
| ModelLatency | モデルコンテナが応答に要した時間 |
| OverheadLatency | SageMaker 側のオーバーヘッドの時間 |
| Invocation4XXErrors / 5XXErrors | クライアント／サーバーエラー |
| CPUUtilization、GPUUtilization など | インスタンスのリソース使用率 |

#### コスト最適化の手段

| 手段 | 内容 |
|---|---|
| SageMaker Savings Plans | 一定の利用額を確約して割引。インスタンスタイプやリージョンが変わっても適用 |
| マネージドスポットトレーニング | 学習ジョブのコスト削減（チェックポイント必須） |
| AWS Inferentia（Inf2 など） | 推論向けのアクセラレーターで推論あたりのコストを下げる |
| AWS Trainium（Trn1 など） | 学習向けのアクセラレーター |
| 適正なインスタンス選定 | Inference Recommender、CloudWatch のリソース使用率で過剰なサイズを見直す |
| アイドル資源の停止 | Studio やノートブックのライフサイクル設定で自動停止、不要なエンドポイントの削除 |
| コスト配分タグ | プロジェクトやチームごとにコストを可視化 |

**ひっかけ**：Inferentia は推論、Trainium は学習。Graviton は汎用 CPU。

### 4.3 AWS リソースの保護

**主なキーワード**：IAM 実行ロール、最小権限、SageMaker Role Manager、AWS KMS、ネットワーク分離、VPC、VPC エンドポイント、AWS CloudTrail、Amazon Macie、S3 バケットポリシー

- **IAM**：SageMaker のジョブやエンドポイントには**実行ロール**を渡す。ポリシーは必要なバケットやプレフィックスなどに限定する。アクセスキーをコードに埋め込まない。
- **暗号化**：S3 のデータ、学習用ストレージボリューム、モデルアーティファクトを **AWS KMS のカスタマーマネージドキー**で暗号化できる。分散学習ではコンテナ間通信の暗号化も設定できる。
- **ネットワーク**：
  - VPC のプライベートサブネットで実行し、VPC エンドポイントで AWS サービスに閉域でアクセスする。
  - **ネットワーク分離**を有効にすると、学習コンテナやモデルコンテナから外部への通信ができなくなる。
- **監査**：**AWS CloudTrail** で SageMaker の API 呼び出し（誰が、いつ、何を）を記録する。
- **機密データ**：Amazon Macie で S3 内の機密データを検出する。

**ひっかけ**：「誰が削除したか」は CloudTrail（CloudWatch ではない）。「外部への通信を一切させない」はネットワーク分離。

---

## よく出る「紛らわしいサービス」対比表

| 迷いやすい組み合わせ | 見分け方 |
|---|---|
| Clarify と Debugger と Model Monitor | バイアス・説明可能性＝Clarify／学習中のテンソル＝Debugger／本番の推論の監視＝Model Monitor |
| Autopilot と JumpStart と Canvas | AutoML でモデル候補を自動生成＝Autopilot／事前学習済みモデルやソリューションの利用＝JumpStart／ビジネス利用者向けのノーコード＝Canvas |
| Data Wrangler と Glue と DataBrew | ML 向けの画面操作による前処理＝Data Wrangler／サーバーレス Spark の ETL＝Glue／ノーコードのクリーニング＝DataBrew |
| Firehose と Kinesis Data Streams | コードなしで配信＝Firehose／独自のコンシューマで処理＝Data Streams |
| 非同期推論とバッチ変換 | 個々のリクエストをキューで処理＝非同期推論／データセット全体を一括処理＝バッチ変換 |
| マルチモデルとマルチコンテナ | 同じフレームワークの多数のモデル＝マルチモデル／異なるコンテナを 1 エンドポイントに＝マルチコンテナ |
| A/B テストとシャドウテスト | 新モデルの応答が利用者に返る＝A/B／利用者には返らない＝シャドウ |
| CloudTrail と CloudWatch | API の操作履歴（誰が）＝CloudTrail／メトリクスとログ（性能）＝CloudWatch |
| Ground Truth と A2I | 学習データのラベル付け＝Ground Truth／推論結果の人によるレビュー＝A2I |

---

## 参考資料

**試験情報（公式）**
- AWS Certified Machine Learning Engineer - Associate 認定ページ：https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/
- MLA-C01 試験ガイド（AWS ドキュメント）：https://docs.aws.amazon.com/aws-certification/latest/examguides/machine-learning-engineer-associate-01.html
- MLA-C01 試験ガイド（PDF）：https://docs.aws.amazon.com/pdfs/aws-certification/latest/machine-learning-engineer-associate-01/machine-learning-engineer-associate-01.pdf
- 試験の対象外サービス：https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-01/mla-01-out-of-scope-services.html
- 試験ガイドの一覧：https://docs.aws.amazon.com/aws-certification/latest/examguides/aws-certification-exam-guides.html

**サービスのドキュメント**
- Amazon SageMaker AI 開発者ガイド：https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html
- SageMaker 組み込みアルゴリズムの選択：https://docs.aws.amazon.com/sagemaker/latest/dg/algorithms-choose.html
- SageMaker Model Monitor：https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html

<button id="scroll-top-btn" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="ページトップに戻る" title="ページトップに戻る" style="position:fixed;bottom:24px;right:24px;width:44px;height:44px;border-radius:50%;background:#0b6e6e;color:#fff;border:none;cursor:pointer;font-size:1.1rem;line-height:1;opacity:0;visibility:hidden;transition:opacity 0.25s,visibility 0.25s;z-index:900;box-shadow:0 2px 8px rgba(0,0,0,0.2);">↑</button>

<script>
(function(){
  var btn = document.getElementById('scroll-top-btn');
  window.addEventListener('scroll', function(){
    if (window.scrollY > 300) { btn.style.opacity = '1'; btn.style.visibility = 'visible'; }
    else { btn.style.opacity = '0'; btn.style.visibility = 'hidden'; }
  }, { passive: true });
})();
</script>
