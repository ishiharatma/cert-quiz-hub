---
layout: default
title: AWS Certified Data Engineer - Associate (DEA-C01) 学習ガイド
---

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#085454'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# AWS Certified Data Engineer - Associate (DEA-C01) 学習ガイド

> 本ドキュメントは、AWS 公式の試験ガイド「AWS Certified Data Engineer - Associate (DEA-C01)」と、関連する AWS ドキュメント（AWS Glue、Amazon Kinesis、Amazon Redshift、Amazon Athena、AWS Lake Formation などのユーザーガイド）をもとに、学習用にまとめた非公式資料です。記載の誤りが含まれる可能性があるため、最新・正確な情報は必ず公式サイトをご確認ください。

## 目次

- [試験の概要](#試験の概要)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 8 か条](#この試験の解き方判断原則-8-か条)
- [第 1 分野：データの取り込みと変換（34%）](#第-1-分野データの取り込みと変換34)
- [第 2 分野：データストアの管理（26%）](#第-2-分野データストアの管理26)
- [第 3 分野：データの運用とサポート（22%）](#第-3-分野データの運用とサポート22)
- [第 4 分野：データのセキュリティとガバナンス（18%）](#第-4-分野データのセキュリティとガバナンス18)
- [よく出るサービス比較早見表](#よく出るサービス比較早見表)
- [参考資料](#参考資料)

---

## 試験の概要

| 項目 | 内容 |
|---|---|
| 試験コード | DEA-C01 |
| レベル | アソシエイト |
| 問題数 | 65 問（採点対象 50 問＋採点対象外 15 問。採点対象外の問題は識別できない） |
| 出題形式 | 択一選択（正解 1 つ・誤答 3 つ）、複数選択（5 つ以上の選択肢から 2 つ以上の正解） |
| スコア | 100〜1,000 のスケールスコア |
| 合格点 | 720 |
| 採点方式 | 補償型（分野ごとの合格は不要で、試験全体で合否を判定） |

- 無回答は不正解として扱われ、推測での回答による減点はありません。すべての問題に回答しましょう。
- 試験時間・受験料・受験言語は、AWS 認定の公式試験ページで最新情報を確認してください。

---

## 出題範囲と配点

| 分野 | 名称 | 配点 | タスク |
|---|---|---|---|
| 第 1 分野 | データの取り込みと変換 | **34%** | 1.1 データの取り込みの実行／1.2 データの変換と処理／1.3 データパイプラインのオーケストレーション／1.4 プログラミングの概念の適用 |
| 第 2 分野 | データストアの管理 | 26% | 2.1 データストアの選択／2.2 データカタログシステムの理解／2.3 データのライフサイクル管理／2.4 データモデルの設計とスキーマの進化 |
| 第 3 分野 | データの運用とサポート | 22% | 3.1 AWS サービスによるデータ処理の自動化／3.2 AWS サービスによるデータ分析／3.3 データパイプラインの保守と監視／3.4 データ品質の確保 |
| 第 4 分野 | データのセキュリティとガバナンス | 18% | 4.1 認証メカニズムの適用／4.2 認可メカニズムの適用／4.3 データの暗号化とマスキング／4.4 監査用ログの準備／4.5 データプライバシーとガバナンスの理解 |

第 1 分野が全体の約 3 分の 1 を占め、最も重い分野です。第 1 分野と第 2 分野で 6 割になるため、**取り込み・変換・保存のサービス選定**が合否を左右します。なお現行の試験ガイドには、ベクトルインデックス（HNSW、IVF）、Apache Iceberg などのオープンテーブル形式、LLM を使ったデータ処理、Amazon SageMaker Unified Studio／SageMaker Catalog といった比較的新しい項目も含まれています。

---

## この試験の「解き方」：判断原則 8 か条

1. **「運用負荷を最小限に」はマネージド／サーバーレスを優先**：Glue、Athena、Data Firehose、Redshift Serverless、MWAA、Step Functions などを第一候補にする。
2. **「コードを書かずに」は専用のノーコードサービス**：SaaS 連携は AppFlow、データ準備は Glue DataBrew、可視化は QuickSight。
3. **「既存の Spark／Hadoop をそのまま」「細かく制御」は Amazon EMR**：Glue はサーバーレスで手軽、EMR は自由度が高い。
4. **「リアルタイム」と「ニアリアルタイム」を区別**：独自のリアルタイム処理は Kinesis Data Streams／MSK、バッファ配信でよいなら Data Firehose。
5. **Athena のコスト削減は「列指向＋パーティション＋圧縮」**：CSV/JSON → Parquet/ORC、よく絞り込む列でパーティション分割。
6. **15 分を超える処理に Lambda は使えない**：長時間・大規模な処理は Glue や EMR、ECS などに逃がす。
7. **きめ細かなデータアクセス制御は Lake Formation**：列・行・セルレベル、タグベース（LF タグ）。S3 のバケットポリシーでは列は制御できない。
8. **「予防」と「検出」を区別**：SCP や Object Lock は予防、AWS Config や CloudTrail、Macie は検出・記録。

---

## 第 1 分野：データの取り込みと変換（34%）

### 1.1 データの取り込みの実行

#### 試験ガイドのスキル（抜粋）

- ストリーミングソース（Kinesis、Amazon MSK、DynamoDB Streams、AWS DMS、AWS Glue、Redshift）とバッチソース（S3、Glue、EMR、DMS、Redshift、Lambda、AppFlow）からのデータ読み取り
- スケジューラー（EventBridge、Apache Airflow、時間ベース）とイベントトリガー（S3 イベント通知、EventBridge）の設定
- Kinesis からの Lambda 呼び出し、データソース接続用の IP 許可リスト
- スロットリングとレート制限（DynamoDB、RDS、Kinesis）への対処
- ストリーミング配信のファンイン／ファンアウト
- パイプラインの再実行可能性（リプレイ）、ステートフル／ステートレスなトランザクション

#### 重要サービスと判断ポイント

| サービス | 特徴 | 選ぶ場面 |
|---|---|---|
| Amazon Kinesis Data Streams | シャード単位のスループット。保持期間内なら再読み取り（リプレイ）可能。プロビジョンド／オンデマンドの容量モード | 独自のリアルタイム処理、複数コンシューマー、シャード内の順序保証 |
| Amazon Data Firehose | フルマネージドな配信。バッファリング、Lambda による変換、Parquet/ORC へのレコード形式変換 | S3、Redshift、OpenSearch Service などへの「ニアリアルタイム」配信 |
| Amazon MSK | Apache Kafka のマネージドサービス。MSK Connect でコネクタを実行 | 既存の Kafka 資産、Kafka API が必要な場合 |
| AWS DMS | 全ロード＋CDC（変更データキャプチャ）による継続的なレプリケーション | データベースからの移行・継続同期 |
| Amazon AppFlow | SaaS（Salesforce など）と AWS 間のノーコードのデータ転送 | SaaS からの定期・イベント契機の取り込み |
| AWS Transfer Family | SFTP/FTPS/FTP のマネージドサーバー。S3 や EFS に直接保存 | 取引先からのファイル受け取り |
| AWS DataSync | オンプレミスのストレージと AWS 間のファイル転送 | NFS/SMB などからの大量ファイル移行 |

#### Kinesis Data Streams のポイント

- **パーティションキー**のハッシュ値でレコードの格納先シャードが決まる。特定のキーにレコードが集中すると、そのシャードだけが上限に達する（**ホットシャード**）。カーディナリティの高いキーを選ぶのが基本。
- 書き込みの上限超過は `ProvisionedThroughputExceededException`。対策はキーの見直し、シャードの分割（リシャーディング）、オンデマンドモード、プロデューサー側のリトライ（指数バックオフ）。
- **拡張ファンアウト**：登録したコンシューマーごとにシャード単位の専用の読み取りスループットを得られ、プッシュ型（SubscribeToShard）で配信される。複数のコンシューマーが同時に読み取るときの遅延を抑える。
- Lambda のイベントソースマッピングで Kinesis から Lambda を呼び出せる。バッチサイズ、バッチウィンドウ、エラー時のバッチの二分割、失敗時の送信先などを設定できる。

#### イベント駆動とスケジュール

- **S3 イベント通知**：オブジェクト作成などで SNS、SQS、Lambda に通知。
- **S3 → EventBridge**：バケットで EventBridge 通知を有効にすると、ルールのイベントパターン（キーのプレフィックス、サイズなど）で細かく絞り込み、複数のターゲットへ配信できる。
- **EventBridge Scheduler**：cron／rate 式、タイムゾーン指定、1 回限りのスケジュール。

#### ひっかけポイント

- 「シャードを増やせば解決」は、**キーの偏り**が原因なら解決しない。同じキーは同じシャードに入る。
- 拡張ファンアウトは**読み取り側**の機能。書き込みの制限には効かない。
- DMS は DB 向け、DataSync はファイル向け、AppFlow は SaaS 向け、Transfer Family はプロトコル（SFTP など）向け。

### 1.2 データの変換と処理

#### 試験ガイドのスキル（抜粋）

- コンテナ（EKS、ECS）の利用の最適化
- JDBC／ODBC によるデータソースへの接続
- 複数ソースのデータ統合、処理コストの最適化
- 要件に応じた変換サービス（EMR、Glue、Lambda、Redshift）の選択
- 形式の変換（例：CSV から Apache Parquet）
- 変換の失敗や性能問題のトラブルシューティング
- データ API の作成、データの量・速度・種類の定義
- LLM を使ったデータ処理の統合

#### 変換サービスの選び方

| サービス | 向いている処理 | 注意点 |
|---|---|---|
| AWS Glue（Spark／Ray／Python シェル） | サーバーレスの ETL。Data Catalog と統合。ジョブブックマーク、Flex 実行クラス | 細かなクラスター制御はできない |
| Amazon EMR（EC2／EKS／Serverless） | 既存の Spark・Hadoop・Hive・Presto など。構成やバージョンを細かく制御 | EC2 上のクラスターは管理が必要 |
| AWS Lambda | 小さなファイルやイベント単位の軽量な変換 | 実行時間は最大 15 分 |
| Amazon Redshift | ロード後に SQL で変換する ELT | 大規模な非構造データの前処理には不向き |

#### AWS Glue の重要機能

- **ジョブブックマーク**：前回処理したデータの状態を保持し、新しいデータだけを処理する（増分処理）。
- **Flex 実行クラス**：緊急性のないジョブを余剰の計算資源で実行し、低い料金で処理する。開始や実行時間は変動しうる。
- **ワーカータイプ**：G.1X、G.2X などメモリ・CPU の大きさを選ぶ。メモリ不足のエラーには大きいワーカーやデータ分割の見直しで対応。
- **接続（Connection）**：VPC 内の RDS などに JDBC で接続する場合、サブネットとセキュリティグループを指定する。セキュリティグループには**自己参照のインバウンドルール（全 TCP）**が必要。
- **DynamicFrame**：スキーマが一定しないデータを扱える Glue 独自のデータ構造。Spark DataFrame と相互変換できる。

#### ファイル形式と最適化

- **Parquet／ORC**：列指向。必要な列だけ読むため Athena や Redshift Spectrum のスキャン量が減る。
- **小さなファイルが大量にある問題**：タスクのオーバーヘッドが増え性能が落ちる。結合（コンパクション）で適切なサイズにまとめる。
- **分割可能な圧縮**：gzip は分割できないため、大きな 1 ファイルは並列処理しにくい。

#### ひっかけポイント

- Lambda のタイムアウトは 15 分を超えて設定できない。メモリを増やしても上限は変わらない。
- 「全データを 1 ファイルにまとめる」は並列性を下げるので、通常は逆効果。

### 1.3 データパイプラインのオーケストレーション

#### 試験ガイドのスキル（抜粋）

- Lambda、EventBridge、Amazon MWAA、Step Functions、Glue ワークフローを使った ETL ワークフローの構築
- 性能、可用性、スケーラビリティ、回復性、耐障害性を考慮したパイプライン設計
- サーバーレスワークフローの実装と保守
- SNS、SQS によるアラートの送信

#### オーケストレーションの選び方

| サービス | 特徴 | 選ぶ場面 |
|---|---|---|
| AWS Step Functions | ステートマシンで順序・分岐・並列・Retry／Catch を宣言的に定義。実行履歴を視覚化 | AWS サービス中心のサーバーレスなワークフロー |
| Amazon MWAA | Apache Airflow のマネージドサービス。DAG を S3 に配置 | 既存の Airflow DAG、OSS の豊富なオペレーター |
| AWS Glue ワークフロー | クローラー・ジョブ・トリガーを組み合わせる | Glue だけで完結する依存関係 |
| Amazon EventBridge | イベントルール、スケジュール | イベント駆動の起動、失敗通知 |

#### Step Functions のポイント

- **Retry**：対象エラー（ErrorEquals）、初回間隔（IntervalSeconds）、最大試行回数（MaxAttempts）、BackoffRate（指数バックオフ）。
- **Catch**：再試行を使い切った後のエラーを別のステートへ遷移させる（通知、補償処理など）。
- **サービス統合パターン**：`.sync` で Glue ジョブなどの完了まで待機、`.waitForTaskToken` でコールバックを待機。
- **Standard と Express**：Standard は長時間の実行と実行履歴の保持に向き、Express は大量・短時間のイベント処理向け。

#### 失敗通知の定番構成

- Glue のジョブ状態変化イベント（`FAILED`、`TIMEOUT` など）→ **EventBridge ルール** → **SNS トピック**（メールなど）。コード変更なしで実現できる。

### 1.4 プログラミングの概念の適用

#### 試験ガイドのスキル（抜粋）

- 取り込み・変換の実行時間を短くするコードの最適化
- Lambda の同時実行数と性能の設定
- Python、SQL、Scala、R、Java、Bash、PowerShell などの利用
- バージョン管理、テスト、ロギング、モニタリングなどのソフトウェアエンジニアリングの実践
- IaC（CloudFormation、CDK、AWS SAM）によるデプロイと、パイプラインの CI/CD
- Lambda 関数へのストレージボリュームのマウント
- 分散コンピューティング、データ構造とアルゴリズム（グラフ、木構造など）

#### Lambda の同時実行の整理

| 設定 | 目的 |
|---|---|
| 予約済み同時実行数 | 関数用に同時実行数を確保し、**上限としても働く**（下流 DB の保護） |
| プロビジョニング済み同時実行数 | 実行環境を事前に初期化し、**コールドスタートを削減** |

- 下流のデータベースの接続数対策は、予約済み同時実行数による上限設定に加えて **RDS Proxy** による接続プーリングも有効。
- **ストレージ**：`/tmp`（エフェメラルストレージ）は実行環境ごと。複数の関数や実行環境で共有・永続化するなら **Amazon EFS をマウント**。

#### IaC と CI/CD

- Glue ジョブのスクリプト、Step Functions の定義、IAM ロールなどをコード化してリポジトリで管理し、CI/CD パイプラインで環境ごとに展開する。
- AWS SAM はサーバーレスアプリケーション向けの CloudFormation の拡張。CDK はプログラミング言語でインフラを定義する。

---

## 第 2 分野：データストアの管理（26%）

### 2.1 データストアの選択

#### 試験ガイドのスキル（抜粋）

- コストと性能の要件に応じたストレージサービスの実装（Redshift、EMR、Lake Formation、RDS、DynamoDB、Kinesis Data Streams、MSK など）
- アクセスパターンに応じたストレージの構成
- 適切なユースケースへの適用（Aurora PostgreSQL の HNSW インデックス、MemoryDB によるキーバリューアクセスなど）
- 移行ツールの統合（AWS Transfer Family など）
- データ移行やリモートアクセス（Redshift フェデレーテッドクエリ、マテリアライズドビュー、Redshift Spectrum）
- ロックの管理（Redshift、RDS）
- オープンテーブル形式（Apache Iceberg）の管理
- ベクトルインデックスの種類（HNSW、IVF）

#### データストアの選び方

| 要件 | 候補 |
|---|---|
| 大規模な分析（列指向、複雑な結合・集計） | Amazon Redshift（プロビジョンド／Serverless） |
| キーによる一桁ミリ秒のアクセス、大規模な読み書き | Amazon DynamoDB |
| 耐久性のあるインメモリのキーバリューアクセス | Amazon MemoryDB |
| リレーショナルなトランザクション処理 | Amazon RDS、Amazon Aurora |
| 安価で大容量のデータレイク | Amazon S3（＋Glue Data Catalog、Lake Formation） |
| ベクトル検索 | Aurora PostgreSQL（pgvector）、OpenSearch Service など |

#### Redshift のリモートアクセス機能

| 機能 | 参照先 | ポイント |
|---|---|---|
| Redshift Spectrum | S3 上のデータ | 外部テーブルとして、ロードせずにクエリ・結合 |
| フェデレーテッドクエリ | RDS／Aurora の PostgreSQL・MySQL | 運用 DB のライブデータを外部スキーマとして参照 |
| マテリアライズドビュー | Redshift 内 | 集計結果を事前計算して保存。増分リフレッシュ |
| データ共有 | 別の Redshift | データをコピーせずにライブデータを共有 |

#### オープンテーブル形式（Apache Iceberg）

- ACID トランザクション、行レベルの更新・削除、スキーマの進化、スナップショットによる**タイムトラベル**。
- Athena から `UPDATE`、`DELETE`、`MERGE INTO` を実行できる。個人データの削除要求への対応に有効。
- 小さなファイルが増えたら `OPTIMIZE` によるコンパクション、古いスナップショットは `VACUUM` で整理する。

#### ベクトルインデックス

- **HNSW**：階層的なグラフ構造。検索が高速で精度が高いが、メモリ使用量が多く構築に時間がかかる。
- **IVF**：ベクトルをクラスターに分け、近いクラスターだけを探索する。構築が速くメモリ効率がよいが、精度はパラメータに左右される。

#### ロック

- Redshift や RDS で長時間のトランザクションがロックを保持すると、他のクエリが待たされる。システムビューでロックを確認し、ブロックしているセッションを特定する。

### 2.2 データカタログシステムの理解

#### 試験ガイドのスキル（抜粋）

- データカタログを使ったデータの利用
- 技術的なデータカタログ（AWS Glue Data Catalog、Apache Hive メタストア）の構築と参照
- スキーマの検出と、Glue クローラーによるカタログへの登録
- パーティションとカタログの同期
- カタログ作成用のソース／ターゲット接続の作成
- ビジネスデータカタログ（Amazon SageMaker Catalog）の作成と管理

#### ポイント

- **AWS Glue Data Catalog**：Athena、Redshift Spectrum、EMR、Glue ETL が共通で使える技術メタデータのリポジトリ。Hive メタストア互換。
- **Glue クローラー**：データストアを走査し、分類子でデータ形式・スキーマを推定してテーブルとパーティションを作成・更新する。
- **パーティションの同期**：S3 にフォルダーを追加しただけでは Athena から見えない。`MSCK REPAIR TABLE`、`ALTER TABLE ADD PARTITION`、クローラー、または**パーティション射影**を使う。
- **パーティション射影**：テーブルのプロパティに定義した値の範囲と形式からパーティションを計算する。カタログ登録が不要になり、パーティション数が非常に多いテーブルで有効。
- **Amazon SageMaker Catalog**：ビジネス用語集やメタデータを付けたアセットを公開し、利用者が検索・購読を申請し、所有者が承認するビジネスデータカタログ。

### 2.3 データのライフサイクル管理

#### 試験ガイドのスキル（抜粋）

- S3 と Redshift 間のロード／アンロード
- S3 ライフサイクルポリシーによるストレージ階層の変更、特定の経過日数での失効
- S3 バージョニングと DynamoDB TTL の管理
- ビジネス・法的要件に応じたデータの削除
- 適切な回復性と可用性によるデータの保護

#### ポイント

- **COPY**：S3 などから Redshift へ並列ロード。入力を複数ファイルに分割すると並列性を活かせる。
- **UNLOAD**：Redshift のクエリ結果を S3 へ出力。`FORMAT AS PARQUET` で列指向形式、デフォルトで並列に複数ファイルを出力。
- **S3 ライフサイクル**：移行アクション（標準 → 標準-IA → Glacier Instant Retrieval／Flexible Retrieval／Deep Archive）と失効アクション（削除）。
- **ストレージクラスの選び方**：即時取り出しが必要なら標準-IA や Glacier Instant Retrieval、取り出しに数時間かかってよいなら Glacier Flexible Retrieval や Deep Archive。アクセスパターンが不明なら Intelligent-Tiering。
- **DynamoDB TTL**：期限切れの項目をバックグラウンドで自動削除。**書き込みキャパシティを消費しない**。削除は Streams に記録される。
- **S3 Object Lock**：WORM。**コンプライアンスモード**は誰も削除・上書きできない。**ガバナンスモード**は特別な権限があれば解除できる。リーガルホールドは期間なしの保持。
- **回復性**：S3 のレプリケーション（同一／クロスリージョン）、DynamoDB のポイントインタイムリカバリ、Redshift のスナップショット。

### 2.4 データモデルの設計とスキーマの進化

#### 試験ガイドのスキル（抜粋）

- Redshift、DynamoDB、Lake Formation のスキーマ設計
- データの特性の変化への対応
- スキーマ変換（AWS SCT、AWS DMS Schema Conversion）
- AWS ツールによるデータリネージの確立（SageMaker ML Lineage Tracking、SageMaker Catalog）
- インデックス作成、パーティション分割、圧縮などの最適化のベストプラクティス
- ベクトル化の概念（Amazon Bedrock ナレッジベースなど）

#### Redshift のテーブル設計

| 分散スタイル | 内容 | 向いているテーブル |
|---|---|---|
| AUTO | Redshift がサイズに応じて自動で選択 | 迷ったら既定 |
| EVEN | ラウンドロビンで均等に分散 | 結合しない大きなテーブル |
| KEY | 指定列の値で分散。同じ値は同じスライスへ | 大きなテーブル同士を同じ列で結合 |
| ALL | 全ノードにコピー | 小さく更新の少ないディメンション |

- **ソートキー**：範囲で絞り込む列（日付など）を指定し、ゾーンマップで不要なブロックを読み飛ばす。
- **圧縮エンコーディング**：列ごとに圧縮し、I/O を減らす。

#### DynamoDB の設計

- パーティションキーは**カーディナリティが高く**、アクセスが均等に分散するものを選ぶ。
- 別のアクセスパターンには **GSI**（別のパーティションキー・ソートキー、後から追加可能）、同じパーティションキーで別の並び順には **LSI**（テーブル作成時のみ作成可能）。

#### スキーマ変換とリネージ、ベクトル化

- 異なるエンジン間の移行（Oracle → Aurora PostgreSQL など）は **AWS SCT／DMS Schema Conversion** でスキーマとコードを変換し、評価レポートで手作業の箇所を把握する。データの移動は DMS のタスクで行う。
- データリネージは、データがどこから来てどう変換されたかの追跡。SageMaker Catalog などで可視化する。
- ベクトル化は、文書を分割（チャンク化）し埋め込みモデルでベクトルに変換してベクトルストアに格納すること。Amazon Bedrock ナレッジベースはこの取り込みを管理する。

---

## 第 3 分野：データの運用とサポート（22%）

### 3.1 AWS サービスによるデータ処理の自動化

#### 試験ガイドのスキル（抜粋）

- データパイプラインのオーケストレーション（MWAA、Step Functions）と、マネージドワークフローのトラブルシューティング
- SDK による AWS の機能の呼び出し
- EMR、Redshift、Glue の機能を使ったデータ処理
- データ API の利用と保守
- 変換用のデータ準備（Glue DataBrew、SageMaker Unified Studio）
- データのクエリ（Athena）
- Lambda によるデータ処理の自動化
- イベントとスケジューラーの管理（EventBridge）

#### ポイント

- **Redshift Data API**：SDK から HTTP ベースで SQL を実行。ドライバーや永続的な接続が不要で、Secrets Manager や一時的な認証情報で認証。非同期実行。Lambda や Step Functions からの利用に向く。
- **AWS Glue DataBrew**：ノーコードのデータ準備。多数の組み込み変換をレシピとして保存し、ジョブとして定期実行。プロファイルジョブで統計を確認。
- **Amazon Athena**：サーバーレスの SQL クエリ。スキャン量に応じた課金。CTAS で結果を Parquet として保存できる。ワークグループでクエリの使用量を制御。

### 3.2 AWS サービスによるデータ分析

#### 試験ガイドのスキル（抜粋）

- データの可視化（DataBrew、QuickSight）
- データの検証とクリーニング（Lambda、Athena、QuickSight、Jupyter ノートブック、SageMaker Data Wrangler）
- Redshift と Athena の SQL によるクエリとビューの作成
- Athena ノートブックと Apache Spark によるデータ探索
- プロビジョンドとサーバーレスのトレードオフ
- 集計、移動平均、グループ化、ピボットの定義

#### プロビジョンドとサーバーレス

| 観点 | プロビジョンド | サーバーレス |
|---|---|---|
| 向いている負荷 | 安定して継続的に高い | 断続的、予測しにくい |
| コスト | 稼働時間に対して課金。リザーブドで割引 | 使用した分だけ課金 |
| 管理 | 容量の計画・サイジングが必要 | 容量は自動で調整 |

#### SQL の頻出パターン

```sql
-- 直近 7 日間（当日含む）の移動平均（各日 1 行の前提）
SELECT sales_date,
       AVG(amount) OVER (ORDER BY sales_date
                         ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS ma7
FROM daily_sales;
```

- `GROUP BY` は行をまとめる、ウィンドウ関数（`OVER`）は行を残したまま集計する。
- `PARTITION BY` はウィンドウを区切る、`ORDER BY` と `ROWS BETWEEN` で範囲を決める。

#### Amazon QuickSight

- ブラウザでダッシュボードを共有できる BI サービス。**SPICE**（インメモリエンジン）に取り込むと、データソースへの負荷を抑えて高速に表示できる。

### 3.3 データパイプラインの保守と監視

#### 試験ガイドのスキル（抜粋）

- 監査用のログの抽出、監査・追跡のためのロギングとモニタリング
- 監視中のアラート通知
- 性能問題のトラブルシューティング
- CloudTrail による API 呼び出しの追跡
- パイプライン（Glue、EMR）のトラブルシューティングと保守
- CloudWatch Logs によるアプリケーションデータのログ記録
- ログの分析（Athena、EMR、OpenSearch Service、CloudWatch Logs Insights）

#### ポイント

| 知りたいこと | 使うもの |
|---|---|
| 誰が・いつ・どの API を呼んだか | AWS CloudTrail |
| アプリケーションのログを検索・集計 | CloudWatch Logs Insights |
| メトリクスのしきい値で通知 | CloudWatch アラーム → SNS |
| Spark ジョブのタスクの偏り・遅延 | Spark UI（Glue／EMR） |
| 大量のログの分析 | Athena（S3 上）、OpenSearch Service、EMR |

- **Glue ジョブの性能問題**：ジョブのメトリクスや Spark UI でステージ・タスクの所要時間を確認。一部のタスクだけが遅いならデータスキュー、全体が遅いならワーカー不足や小さなファイルを疑う。

### 3.4 データ品質の確保

#### 試験ガイドのスキル（抜粋）

- 処理中のデータ品質チェック（空のフィールドの確認など）
- データ品質ルールの定義（DataBrew など）
- データの一貫性の調査
- データサンプリングの手法
- データスキューへの対応

#### ポイント

- **AWS Glue Data Quality**：DQDL（Data Quality Definition Language）で `IsComplete`、`ColumnValues`、`Uniqueness` などのルールを定義し、Data Catalog のテーブルや ETL ジョブの中で評価する。結果に応じてジョブを止める、不合格の行を分けるなどの制御ができる。
- **DataBrew**：プロファイルジョブで欠損値、分布、重複を把握。データ品質ルールセットも定義できる。
- **サンプリング**：ランダム、層化、系統などの手法で全量を処理せずに傾向をつかむ。
- **データスキュー**：特定キーへの集中。**ソルティング**（キーにランダムな接尾辞を付けて分散）、小さい側のブロードキャスト結合、Spark の適応的クエリ実行（AQE）などで緩和する。

---

## 第 4 分野：データのセキュリティとガバナンス（18%）

### 4.1 認証メカニズムの適用

#### 試験ガイドのスキル（抜粋）

- VPC セキュリティグループの更新
- IAM グループ、ロール、エンドポイント、サービスの作成と更新
- パスワード管理のための資格情報の作成とローテーション（Secrets Manager）
- アクセス用の IAM ロールの設定（Lambda、API Gateway、AWS CLI、CloudFormation）
- ロール・エンドポイント・サービスへの IAM ポリシーの適用（S3 アクセスポイント、PrivateLink）
- マネージドサービスとアンマネージドサービスの違い
- SageMaker Unified Studio のドメイン、ドメインユニット、プロジェクトの利用

#### ポイント

- **Secrets Manager**：DB の資格情報を保存し、**自動ローテーション**。Glue の接続や Redshift Data API から参照できる。
- **Systems Manager Parameter Store**：設定値やシークレットの保存。ローテーションの仕組みは Secrets Manager の方が充実。
- **VPC エンドポイント**：S3／DynamoDB はゲートウェイ型、その他の多くのサービスはインターフェース型（PrivateLink）。**エンドポイントポリシー**でアクセス先のバケットや操作を限定できる。
- **マネージドとアンマネージド**：責任共有モデルにより、EC2 上の自前構築では OS やパッチ、認証の管理が利用者側に残る。

### 4.2 認可メカニズムの適用

#### 試験ガイドのスキル（抜粋）

- マネージドポリシーで要件を満たせない場合のカスタム IAM ポリシーの作成
- アプリケーション・DB の資格情報の保存（Secrets Manager、Parameter Store）
- DB ユーザー・グループ・ロールへの DB 内の権限付与（Redshift）
- Lake Formation による Redshift、EMR、Athena、S3 の権限管理
- RBAC、TBAC、ABAC の適用、最小権限のカスタムポリシー

#### Lake Formation のポイント

- Data Catalog のリソース（データベース、テーブル、列）に対して、**列レベル・行レベル・セルレベル**の権限を付与できる。Athena、Redshift Spectrum、EMR、Glue に適用される。
- **LF タグ（タグベースのアクセス制御）**：リソースにタグを付け、タグの条件で権限を付与。テーブルが増えてもタグ付けだけで権限が適用される。
- S3 のバケットポリシーや IAM ポリシーでは**ファイル内の列**は制御できない。

#### Redshift の権限

- `GRANT`／`REVOKE` でスキーマやテーブルに権限を付与。**ロール（RBAC）**に権限をまとめ、ユーザーにロールを付与すると入れ替わりに強い。
- 行レベルセキュリティ（RLS）や動的データマスキングと組み合わせて、きめ細かく制御できる。

### 4.3 データの暗号化とマスキング

#### 試験ガイドのスキル（抜粋）

- コンプライアンスや社内規定に沿ったデータマスキングと匿名化
- 暗号化キー（AWS KMS）による暗号化・復号
- AWS アカウントをまたいだ暗号化の設定
- 転送中の暗号化、送信前の暗号化

#### ポイント

- **SSE-S3**：S3 管理キー。**SSE-KMS**：KMS キーで、キーポリシーによる利用制御と CloudTrail での利用記録が可能。
- **クロスアカウント**：別アカウントが KMS 暗号化データを読むには、①キーを所有するアカウントの**キーポリシー**で相手のプリンシパルを許可、②相手アカウントの**IAM ポリシー**でもそのキーの使用（`kms:Decrypt` など）を許可、の両方が必要。AWS マネージドキーはキーポリシーを変更できないため、クロスアカウントにはカスタマーマネージドキーを使う。
- **デフォルト暗号化の変更**は既存オブジェクトを再暗号化しない。
- **Redshift の動的データマスキング**：マスキングポリシーをユーザー・ロールに割り当て、クエリ時に表示を変える。データのコピーは不要。
- **転送中の暗号化**：TLS の強制（S3 のバケットポリシーで `aws:SecureTransport` が false のリクエストを拒否するなど）。

### 4.4 監査用ログの準備

#### 試験ガイドのスキル（抜粋）

- CloudTrail による API 呼び出しの追跡
- CloudWatch Logs によるアプリケーションログの保存
- CloudTrail Lake による一元的なログクエリ
- Athena、CloudWatch Logs Insights、OpenSearch Service によるログ分析
- ログ記録のための AWS サービスの統合（大量のログに EMR など）

#### ポイント

- CloudTrail の**管理イベント**はデフォルトで記録されるが、S3 の GetObject などの**データイベント**はデフォルトでは記録されない。監査に必要なら明示的に有効にする（追加料金）。
- **CloudTrail Lake**：イベントを集約して保存し、SQL で直接クエリできる。Organizations の組織全体のイベントを 1 つのイベントデータストアに集約できる。なお、CloudTrail Lake は 2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始できない。
- 証跡のログを S3 に出力し、Athena でクエリする構成も定番。

### 4.5 データプライバシーとガバナンスの理解

#### 試験ガイドのスキル（抜粋）

- データ共有のための権限付与（Redshift データ共有）
- PII の特定（Macie と Lake Formation）
- 許可されていないリージョンへのバックアップ・レプリケーションの防止
- アカウントの構成変更の確認（AWS Config）
- データ主権の維持
- SageMaker Catalog のプロジェクトによるデータアクセス管理
- ガバナンスのフレームワークとデータ共有のパターン

#### ポイント

| 目的 | 使うもの |
|---|---|
| S3 内の個人情報の検出 | Amazon Macie |
| リージョンの利用制限（予防） | Organizations の SCP（`aws:RequestedRegion` 条件） |
| 構成変更の記録と準拠性の評価（検出） | AWS Config |
| Redshift 間でのコピーなしのデータ共有 | Redshift データ共有 |
| ビジネス部門間のデータ共有とアクセス承認 | SageMaker Catalog（公開・購読） |

- **ひっかけ**：GuardDuty は脅威検出、Inspector は脆弱性評価で、データの中の PII は検出しない。
- データ主権の要件では、**予防的な制御（SCP）**と**検出的な制御（Config）**を組み合わせる。

---

## よく出るサービス比較早見表

| 比較 | 判断の軸 |
|---|---|
| Kinesis Data Streams と Data Firehose | 独自処理・リプレイ・複数コンシューマー → Streams／配信先へのマネージド配信 → Firehose |
| Glue と EMR | サーバーレスで手軽 → Glue／既存資産・細かな制御 → EMR |
| Step Functions と MWAA | AWS ネイティブのサーバーレス → Step Functions／既存の Airflow DAG → MWAA |
| Redshift Spectrum とフェデレーテッドクエリ | S3 → Spectrum／RDS・Aurora → フェデレーテッドクエリ |
| Athena と Redshift | アドホック・サーバーレス・スキャン課金 → Athena／高頻度・複雑な BI → Redshift |
| DMS と DataSync | データベース → DMS／ファイル → DataSync |
| Object Lock のモード | 誰にも解除させない → コンプライアンス／特権者は解除可 → ガバナンス |
| 予約済みとプロビジョニング済みの同時実行 | 上限の確保・制限 → 予約済み／コールドスタート対策 → プロビジョニング済み |
| GSI と LSI | 別のパーティションキー・後から追加 → GSI／同じパーティションキー・作成時のみ → LSI |

---

## 参考資料

- [AWS Certified Data Engineer - Associate (DEA-C01) 試験ガイド](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.html)
- [Content Domain 1: Data Ingestion and Transformation](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01-domain1.html)
- [Content Domain 2: Data Store Management](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01-domain2.html)
- [Content Domain 3: Data Operations and Support](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01-domain3.html)
- [Content Domain 4: Data Security and Governance](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01-domain4.html)
- [試験の対象となる AWS サービス（In-Scope AWS Services）](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/dea-01-in-scope-services.html)
- [試験ガイド PDF（日本語）](https://docs.aws.amazon.com/ja_jp/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.pdf)
