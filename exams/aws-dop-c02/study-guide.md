---
layout: default
title: AWS Certified DevOps Engineer - Professional (DOP-C02) 学習ガイド
---

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#07524a'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# AWS Certified DevOps Engineer - Professional (DOP-C02) 学習ガイド

> 本ドキュメントは、AWS 公式の試験ガイド「AWS Certified DevOps Engineer - Professional (DOP-C02)」と、各サービスの AWS ドキュメント（AWS CodePipeline、AWS CodeBuild、AWS CodeDeploy、AWS CloudFormation、AWS Systems Manager、Amazon CloudWatch、Amazon EventBridge など）をもとに、学習用にまとめた非公式資料です。記載の誤りが含まれる可能性があるため、最新・正確な情報は必ず公式サイトをご確認ください。

## 目次

- [試験概要](#試験概要)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 8 か条](#この試験の解き方判断原則-8-か条)
- [第 1 分野：SDLC の自動化（22%）](#第-1-分野sdlc-の自動化22)
- [第 2 分野：構成管理と IaC（17%）](#第-2-分野構成管理と-iac17)
- [第 3 分野：回復性の高いクラウドソリューション（15%）](#第-3-分野回復性の高いクラウドソリューション15)
- [第 4 分野：モニタリングとロギング（15%）](#第-4-分野モニタリングとロギング15)
- [第 5 分野：インシデントとイベントへの対応（14%）](#第-5-分野インシデントとイベントへの対応14)
- [第 6 分野：セキュリティとコンプライアンス（17%）](#第-6-分野セキュリティとコンプライアンス17)
- [よく出るサービス比較早見表](#よく出るサービス比較早見表)
- [参考資料](#参考資料)

---

## 試験概要

| 項目 | 内容 |
|---|---|
| 試験コード | DOP-C02 |
| レベル | プロフェッショナル |
| 問題数 | 75 問（採点対象 65 問＋採点対象外 10 問） |
| 出題形式 | 多肢選択（正解 1 つ／誤答 3 つ）、複数応答（5 つ以上の選択肢から 2 つ以上を選択） |
| 採点 | 100〜1,000 のスケールスコア、合格スコアは 750 |
| 合否判定 | 補償型（分野ごとの合格ラインはなく、試験全体で判定） |
| 未回答 | 不正解として扱われる（推測による減点はない） |

試験時間・受験料・受験言語は変更されることがあるため、受験前に AWS 認定の公式ページで確認してください。

想定される受験者は、AWS 環境のプロビジョニング、運用、管理の経験を 2 年以上持ち、CI/CD、IaC、監視、インシデント対応、セキュリティ自動化を組み合わせて設計・運用できるエンジニアです。

---

## 出題範囲と配点

| 分野 | 名称 | 配点 | タスク |
|---|---|---|---|
| 第 1 分野 | SDLC の自動化 | **22%** | 1.1 CI/CD パイプラインの実装／1.2 自動テストの統合／1.3 アーティファクトの構築と管理／1.4 インスタンス・コンテナ・サーバーレス環境のデプロイ戦略 |
| 第 2 分野 | 構成管理と IaC | 17% | 2.1 再利用可能な IaC によるインフラのライフサイクル管理／2.2 マルチアカウント・マルチリージョン環境のアカウント自動化／2.3 複雑なタスクと大規模環境の自動化 |
| 第 3 分野 | 回復性の高いクラウドソリューション | 15% | 3.1 高可用性ソリューションの実装／3.2 スケーラブルなソリューションの実装／3.3 RTO・RPO を満たす自動復旧プロセスの実装 |
| 第 4 分野 | モニタリングとロギング | 15% | 4.1 ログとメトリクスの収集・集約・保存／4.2 ログとメトリクスの監査・監視・分析／4.3 複雑な環境のモニタリングとイベント管理の自動化 |
| 第 5 分野 | インシデントとイベントへの対応 | 14% | 5.1 イベントソースの管理と通知・アクション／5.2 イベントに応じた構成変更の実装／5.3 システムとアプリケーションの障害のトラブルシューティング |
| 第 6 分野 | セキュリティとコンプライアンス | 17% | 6.1 大規模な ID とアクセスの管理／6.2 セキュリティ制御とデータ保護の自動化／6.3 セキュリティの監視と監査ソリューションの実装 |

第 1 分野が最も重く、CI/CD とデプロイ戦略が試験の中心です。ただし実際の問題は分野をまたぐシナリオ型が多く、「デプロイ失敗を検知して自動ロールバック」（第 1 分野＋第 4 分野）や「設定変更を検知して自動是正」（第 5 分野＋第 6 分野）のように組み合わせで問われます。

※ タスク名は試験ガイドの英語表記を日本語に要約したものです。

---

## この試験の「解き方」：判断原則 8 か条

プロフェッショナル試験では、すべての選択肢が「動く」ことがよくあります。その中から**要件をすべて満たし、運用負荷が最も小さいもの**を選ぶのが基本です。

| # | 原則 | 典型的な誤答の特徴 |
|---|---|---|
| 1 | **マネージド機能を優先する** | Lambda や EC2 で同じ仕組みを自作する |
| 2 | **手作業を残さない** | 「担当者が毎日確認する」「手動で戻す」 |
| 3 | **検知と是正をつなぐ** | 検知だけで止まる、是正が週次バッチ |
| 4 | **組織レベルで一括適用する** | アカウントごとに個別設定する |
| 5 | **長期的な認証情報を避ける** | アクセスキーの配布・ローテーションで済ませる |
| 6 | **ロールバック条件を自動化する** | デプロイ後に目視で確認する |
| 7 | **要件の数値（RTO・RPO・頻度）を満たす** | 日次バックアップで秒単位の RPO を満たそうとする |
| 8 | **過剰な構成を避ける** | 要件以上にコストがかかるアクティブ・アクティブ |

問題文の「最も運用負荷が低い」「最もコスト効率が良い」「最小限の変更で」といった修飾語が、正解を一つに絞る決め手になります。

---

## 第 1 分野：SDLC の自動化（22%）

### 1.1 CI/CD パイプラインの実装

**重要サービス**：AWS CodePipeline、AWS CodeBuild、AWS CodeDeploy、AWS CodeConnections（GitHub・GitLab・Bitbucket との接続）、Amazon EventBridge

#### CodePipeline の要点

- **ステージ**と**アクション**で構成。ステージ内のアクションが失敗するとステージが失敗し、後続へ進まない。これが「品質ゲート」になる。
- **手動承認アクション**：承認／却下されるまで停止。SNS トピックで通知できる。本番前の承認に使う。
- **V2 タイプのパイプライン**：トリガーでブランチ・Git タグ・ファイルパスのフィルターを設定できる。モノレポで特定パスの変更時だけ起動したいときに有効。パイプラインレベルの変数も使える。
- **クロスアカウントデプロイ**：
  - アーティファクトバケットを**カスタマー管理の KMS キー**で暗号化し、キーポリシーでデプロイ先アカウントのロールに復号を許可する。
  - **AWS マネージドキー（aws/s3）はキーポリシーを編集できず他アカウントへ共有できない**。ここが典型的なひっかけ。
  - デプロイ先アカウントにクロスアカウントロールを用意し、パイプラインがそれを引き受ける。
- **クロスリージョンアクション**：アクションごとにリージョンを指定でき、リージョンごとにアーティファクトストアが必要。

#### CodeBuild の要点

- ビルド手順は **buildspec.yml**（phases: install / pre_build / build / post_build）。
- 秘密情報は `env` の `secrets-manager` または `parameter-store` で取得する。`variables` に平文で書かない。
- `reports` セクションでテストレポート（JUnit XML など）やコードカバレッジを収集。
- `cache` はビルド高速化用（S3 キャッシュ／ローカルキャッシュ）。
- VPC 内リソースにアクセスするビルドは VPC 設定を行う。

### 1.2 CI/CD パイプラインへの自動テストの統合

- 単体テスト → ビルド後、結合テスト・E2E テスト → ステージングへのデプロイ後、という順序で配置する。
- 本番デプロイ**後**のテストだけでは不具合が本番に出る。並列実行で結果を待たないのも品質ゲートにならない。
- **CodeDeploy のライフサイクルフック**でデプロイ中に検証する：
  - EC2／オンプレミス：`ApplicationStop` → `DownloadBundle` → `BeforeInstall` → `Install` → `AfterInstall` → `ApplicationStart` → `ValidateService`
  - Lambda：`BeforeAllowTraffic`／`AfterAllowTraffic` の 2 つだけ
  - ECS：`BeforeInstall`／`AfterInstall`／`AfterAllowTestTraffic`／`BeforeAllowTraffic`／`AfterAllowTraffic`
- フック用 Lambda 関数は `PutLifecycleEventHookExecutionStatus` で成功／失敗を報告する。
- セキュリティテスト：Amazon Inspector による ECR イメージや Lambda のスキャン、Amazon CodeGuru Security などを組み込む。

### 1.3 アーティファクトの構築と管理

| サービス | 用途 | 判断ポイント |
|---|---|---|
| AWS CodeArtifact | npm・Maven・PyPI などのパッケージリポジトリ | 外部接続（パブリックレジストリ）を持つ上流リポジトリで社内キャッシュ。ドメインで複数アカウント共有 |
| Amazon ECR | コンテナイメージ | タグのイミュータビリティ、ライフサイクルポリシー、スキャン、クロスリージョン／クロスアカウントのレプリケーション |
| EC2 Image Builder | AMI・コンテナイメージの自動作成 | レシピ＋テスト＋スケジュール＋ディストリビューション（複数リージョン・アカウント） |
| Amazon S3 | 汎用アーティファクト | バージョニング、暗号化、クロスアカウントのバケットポリシー |

**ひっかけ**：ECR のライフサイクルポリシーは「古いイメージの削除」であって、タグの上書き防止ではない。上書き防止は**タグのイミュータビリティ**。

### 1.4 デプロイ戦略

#### EC2／オンプレミス（CodeDeploy）

- **インプレース**：既存インスタンスを更新。`CodeDeployDefault.OneAtATime`／`HalfAtATime`／`AllAtOnce`、または最小正常ホスト数を指定したカスタム設定。
- **ブルー／グリーン**：新しいインスタンス群（Auto Scaling グループのコピーなど）を用意してロードバランサーで切り替え。元の環境は一定時間保持できる。
- CloudWatch アラームをデプロイグループに関連付けると、アラーム発生時に停止・自動ロールバックできる。

#### Lambda（CodeDeploy）

- エイリアスの重み付けでトラフィックを移行。
- `Canary10Percent5Minutes`（10% → 5 分後に残り）、`Linear10PercentEvery1Minute`（1 分ごとに 10% ずつ）、`AllAtOnce` など。
- アラーム連動の自動ロールバックと `BeforeAllowTraffic` での事前検証を組み合わせる。

#### ECS

- **ローリング更新**：`minimumHealthyPercent`／`maximumPercent` で置き換えのペースを制御。**デプロイサーキットブレーカー**をロールバック付きで有効にすると、安定しないデプロイを自動で戻せる。
- **ブルー／グリーン**：CodeDeploy と ALB の本番リスナー／テストリスナーを使い、テストトラフィックで検証してから切り替える。

#### Elastic Beanstalk のデプロイポリシー

| ポリシー | 特徴 | ロールバック |
|---|---|---|
| 一括（All at once） | 最速だが停止時間あり | 再デプロイ |
| ローリング | バッチ単位で更新、処理能力が一時的に減る | 再デプロイ |
| 追加バッチ付きローリング | 追加インスタンスで処理能力を維持 | 再デプロイ |
| イミュータブル | 一時的な Auto Scaling グループに新インスタンス | 新インスタンスの終了で即時 |
| トラフィック分割 | 一部のトラフィックを新バージョンへ（カナリア） | トラフィックを戻す |
| ブルー／グリーン（環境の URL スワップ） | 別環境を作り CNAME を入れ替え | URL を戻す |

---

## 第 2 分野：構成管理と IaC（17%）

### 2.1 再利用可能な IaC によるインフラのライフサイクル管理

**重要サービス**：AWS CloudFormation、AWS CDK、AWS SAM、AWS Service Catalog

#### CloudFormation の必須知識

| 機能 | 何ができるか | ひっかけ |
|---|---|---|
| 変更セット | 更新前に追加・変更・削除・**置換**の有無を確認 | ドリフト検出と混同させる |
| ドリフト検出 | 手動変更などによるテンプレートとの差分を検出 | 変更セットでは手動変更は分からない |
| スタックポリシー | 更新時に特定リソースの変更・置換を防ぐ | 削除の保護ではない |
| DeletionPolicy | 削除時に `Retain`（残す）／`Snapshot`（スナップショット後に削除）／`Delete` | 「インスタンスは削除してよいがデータは残す」は Snapshot |
| UpdateReplacePolicy | 更新で置換されるときの旧リソースの扱い | DeletionPolicy とは別 |
| 終了保護 | スタック自体の削除を防ぐ | リソース単位ではない |
| カスタムリソース | 未サポートの処理を Lambda などで実行 | **事前署名済み URL へ必ず応答**しないとスタックが待ち続ける |
| ネストスタック／エクスポート | 再利用と値の共有 | エクスポートは同一アカウント・同一リージョン内のみ |
| ヘルパースクリプト | `cfn-init`、`cfn-signal`、`cfn-hup` | CreationPolicy と cfn-signal で起動完了を待つ |
| モジュール／マクロ | テンプレート部品の再利用・変換 | SAM は `AWS::Serverless` 変換 |

#### AWS CDK

- コードでコンストラクトを定義し、`cdk synth` で CloudFormation テンプレートを生成、`cdk diff` で差分確認、`cdk deploy` でデプロイ。
- `cdk bootstrap` でデプロイ用のリソース（アセット用バケット、ロール）を準備する。クロスアカウントデプロイでは信頼するアカウントを指定してブートストラップする。
- CDK Pipelines でセルフミューテーション（パイプライン自身の更新）を含む CI/CD を構成できる。

#### AWS Service Catalog

- 承認済みの CloudFormation テンプレートを「製品」として配布し、利用者は権限がなくても起動ロール（起動制約）で作成できる。
- 標準化されたセルフサービスのプロビジョニングに使う。

### 2.2 マルチアカウント・マルチリージョン環境のアカウント自動化

| サービス・機能 | 用途 |
|---|---|
| AWS Organizations | OU による階層化、一括請求、SCP、サービスの委任管理者 |
| サービスコントロールポリシー（SCP） | アカウント内の IAM プリンシパルが使える権限の**上限**。メンバーアカウントの管理者は変更できない |
| AWS Control Tower | ランディングゾーン（ログアーカイブ・監査アカウント）、コントロール（予防・発見・プロアクティブ）、Account Factory |
| CloudFormation StackSets | 複数アカウント・リージョンへのスタック展開。**サービスマネージド型**なら OU 指定と自動デプロイが可能 |
| IAM Identity Center | 許可セットによるマルチアカウントのアクセス管理 |

**判断ポイント**

- 「新しいアカウントにも自動で」→ StackSets（サービスマネージド型＋自動デプロイ）または Control Tower。
- 「管理者でも外せない制限」→ SCP。アクセス許可の境界や IAM ポリシーはアカウント管理者が外せる。
- SCP は**管理アカウントには適用されない**点に注意。

### 2.3 複雑なタスクと大規模環境の自動化

**AWS Systems Manager の機能の使い分け**

| 機能 | 用途 |
|---|---|
| Run Command | 一度きりのコマンド実行（レート制御・エラーしきい値あり） |
| State Manager | 望ましい状態を**継続的に**維持（関連付け） |
| Automation | 複数ステップのランブック。マルチアカウント・マルチリージョン実行が可能 |
| Patch Manager | パッチベースライン（承認ルール）、パッチグループ、メンテナンスウィンドウ |
| Maintenance Windows | 作業の実行時間帯を定義 |
| Parameter Store | 設定値・秘密情報の保存（SecureString） |
| Inventory | ソフトウェア・設定情報の収集 |
| Session Manager | SSH 鍵や踏み台なしのシェル接続、操作ログの記録 |

**ひっかけ**：「新しく起動したインスタンスにも自動適用」は Run Command ではなく State Manager。

その他の自動化：AWS Step Functions（ワークフロー）、AWS Lambda、Amazon EventBridge Scheduler、AWS Config の自動修復。

---

## 第 3 分野：回復性の高いクラウドソリューション（15%）

### 3.1 高可用性ソリューションの実装

- **マルチ AZ が基本**：ALB＋複数 AZ の Auto Scaling グループ、RDS マルチ AZ、Aurora の複数 AZ のレプリカ。
- **Auto Scaling グループのヘルスチェック**：既定は EC2 ステータスチェックのみ。アプリケーションの異常で置き換えたいなら **ELB ヘルスチェック**を有効にする。
- **Route 53 のルーティングポリシー**

| ポリシー | 用途 |
|---|---|
| シンプル | 単一リソース、ヘルスチェック連動なし |
| フェイルオーバー | アクティブ・パッシブ（プライマリにヘルスチェック） |
| 加重 | 割合で振り分け（カナリア、ブルー／グリーン） |
| レイテンシー | 最も低遅延のリージョンへ |
| 位置情報／地理的近接性 | 利用者の地域・距離で振り分け |
| 複数値回答 | 正常な複数レコードを返す |

- **データベースのマルチリージョン**：Aurora グローバルデータベース（通常 1 秒未満のレプリケーション遅延、セカンダリは読み取り可能）、DynamoDB グローバルテーブル（マルチリージョン・マルチアクティブ）、RDS のクロスリージョンリードレプリカ。

### 3.2 スケーラブルなソリューションの実装

| スケーリング方式 | 向いている状況 |
|---|---|
| ターゲット追跡 | メトリクスを目標値に保つ（最初に検討する方式） |
| ステップ | アラームの超過幅に応じて段階的に追加 |
| スケジュール | 時刻が決まった増減 |
| 予測スケーリング | 日次・週次の周期的な負荷を**事前に**確保（起動に時間がかかる場合に有効） |

- **SQS ワーカー**：「インスタンスあたりのバックログ数」をカスタムメトリクスにしてターゲット追跡するのが推奨パターン。
- **DynamoDB**：予測できない負荷はオンデマンドキャパシティモード、予測できる負荷はプロビジョンド＋Auto Scaling。
- **疎結合化**：SQS、SNS、EventBridge、Kinesis でピークを吸収する。
- ウォームプール（Auto Scaling グループ）で起動済みインスタンスを待機させ、スケールアウトを速くする方法もある。

### 3.3 RTO・RPO を満たす自動復旧プロセスの実装

| 戦略 | RTO／RPO の目安 | 平常時の状態 |
|---|---|---|
| バックアップと復元 | 時間単位 | バックアップのみ |
| パイロットライト | 数十分 | データ層を複製、アプリ層は停止または未作成 |
| ウォームスタンバイ | 数分 | 縮小規模の完全な環境が常時稼働 |
| マルチサイト（アクティブ・アクティブ） | ほぼゼロ | 全規模で常時稼働 |

- **AWS Backup**：EBS・RDS・Aurora・EFS・DynamoDB などを一元管理。バックアッププランでスケジュール・保持期間・クロスリージョン／クロスアカウントのコピーを定義。ボールトロックで削除を防止。
- **Amazon Data Lifecycle Manager**：EBS スナップショットと EBS 基盤 AMI のライフサイクル管理に限定。
- **AWS Elastic Disaster Recovery**：ブロックレベルの継続的な複製で RPO を秒単位、低コストのステージング領域を維持し、障害時に起動。オンプレミスや他クラウドのサーバーにも対応。
- 復旧手順は Systems Manager Automation や Step Functions でランブック化し、定期的に訓練する。AWS Fault Injection Service で障害注入テストを行う。

---

## 第 4 分野：モニタリングとロギング（15%）

### 4.1 ログとメトリクスの収集・集約・保存

- **CloudWatch エージェント**：OS 内部のメトリクス（メモリ、ディスク使用率）とログファイルの収集。EC2 の標準メトリクスにはメモリが含まれない点が頻出。設定は Parameter Store に保存して State Manager で配布するのが定番。
- **詳細モニタリング**は標準メトリクスの間隔を 1 分にするだけ。
- **埋め込みメトリクスフォーマット（EMF）**：ログに JSON を出力するだけでメトリクスを作成。Lambda から PutMetricData を同期的に呼ぶ遅延やスロットリングを避けられる。
- **ログの集約**
  - サブスクリプションフィルター → Kinesis Data Streams／Amazon Data Firehose／Lambda（ほぼリアルタイム、クロスアカウントは送信先を介する）
  - エクスポートタスク → S3（バッチ、リアルタイムではない）
  - CloudWatch クロスアカウントオブザーバビリティ → 監視アカウントで複数アカウントのメトリクス・ログ・トレースを参照
- **保存**：ロググループの保持期間、KMS による暗号化、S3 のライフサイクルによる低コストストレージへの移行。
- その他のログ：VPC フローログ、ELB アクセスログ、CloudTrail、S3 サーバーアクセスログ、Route 53 のクエリログ。

### 4.2 ログとメトリクスの監査・監視・分析

| 機能 | 用途 |
|---|---|
| CloudWatch Logs Insights | ログの対話的な検索・集計（`filter`、`stats count() by`、`sort`） |
| メトリクスフィルター | ログのパターンをメトリクスに変換してアラーム |
| 異常検出 | 周期を学習した予測バンドでアラーム |
| Contributor Insights | 上位の寄与者（IP、ユーザーなど）を可視化 |
| AWS X-Ray | 分散トレース、トレースマップでサービス間の遅延を可視化 |
| Amazon Athena | S3 上のログ（CloudTrail、ALB、VPC フローログ）を SQL で分析 |
| CloudTrail Lake | CloudTrail イベントを SQL で長期分析（2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始不可） |

### 4.3 複雑な環境のモニタリングとイベント管理の自動化

- **複合アラーム**：複数アラームを AND／OR／NOT で組み合わせてノイズを削減。
- **CloudWatch Synthetics**：カナリアで外部から画面・API を定期確認（スクリーンショット保存）。
- **CloudWatch RUM**：実ユーザーのブラウザ体験を収集（利用がないと検出できない）。
- **CloudWatch Application Signals／ServiceLens**：アプリケーションのパフォーマンスとサービスレベル目標の監視。
- **アラームのアクション**：SNS 通知、Auto Scaling、EC2 アクション（停止・再起動・復旧）、Systems Manager OpsItem／インシデントの作成。
- **ダッシュボード**：クロスアカウント・クロスリージョンの表示が可能。

---

## 第 5 分野：インシデントとイベントへの対応（14%）

### 5.1 イベントソースの管理と通知・アクション

- **Amazon EventBridge** がイベント駆動の中心。
  - AWS サービスのイベント（EC2 の状態変化、ECS タスクの状態変化、CodePipeline の実行状態、AWS Health など）
  - **CloudTrail 経由の API 呼び出しイベント**（任意の管理 API をイベントパターンで検知できる）
  - S3 の EventBridge 通知（複数ターゲットへの柔軟な振り分け）
  - ルールのターゲット：Lambda、Step Functions、SNS、SQS、Systems Manager Automation、別アカウントのイベントバスなど
- **AWS Health**：AWS 側の予定メンテナンスや障害。組織ビューで全アカウントを集約可能。
- **Lambda の非同期呼び出し**：再試行（既定 2 回）、失敗時の送信先（SQS・SNS・EventBridge・Lambda）にはエラー内容を含む記録が送られる。デッドレターキューはイベント本体のみ。
- **SNS のファンアウト**：SNS → 複数の SQS キュー。SQS のデッドレターキューで処理失敗を隔離。

### 5.2 イベントに応じた構成変更の実装

| パターン | 構成 |
|---|---|
| 設定の準拠と自動是正 | AWS Config ルール＋自動修復（Systems Manager Automation） |
| API 呼び出しの即時是正 | CloudTrail → EventBridge ルール → Lambda |
| 脅威検出への対応 | GuardDuty の検出結果 → EventBridge → Lambda／Step Functions（隔離など） |
| 段階的な設定変更 | AWS AppConfig のデプロイ戦略＋CloudWatch アラームによる自動ロールバック |
| 異常なインスタンスの置き換え | Auto Scaling ヘルスチェック、EC2 の自動復旧 |

**ひっかけ**：Trusted Advisor や週次レポート、担当者の手作業は「即時の自動是正」を満たさない。

### 5.3 システムとアプリケーションの障害のトラブルシューティング

| 症状 | 典型的な原因と対処 |
|---|---|
| CodeDeploy が DownloadBundle で失敗 | インスタンスプロファイルに S3（と KMS）の読み取り権限がない |
| CodeDeploy がインスタンスに届かない | エージェント未起動、インスタンスプロファイルなし、タグの不一致 |
| ECS（Fargate）で CannotPullContainerError | プライベートサブネットに経路がない → ecr.api／ecr.dkr のインターフェイスエンドポイント＋S3 ゲートウェイエンドポイント（または NAT） |
| ECS タスクが起動と停止を繰り返す | ヘルスチェックの失敗、タスク実行ロールの権限不足、シークレットの取得失敗 |
| CloudFormation が UPDATE_ROLLBACK_FAILED | 原因を解消して ContinueUpdateRollback（戻せないリソースはスキップ） |
| CloudFormation の作成が長時間待ち | カスタムリソースの応答漏れ、cfn-signal が送られない |
| CodeBuild が VPC 内でインターネットに出られない | プライベートサブネット＋NAT が必要（パブリックサブネットでは不可） |
| Lambda のスロットリング | 同時実行数の上限、予約済み同時実行数の設定 |

---

## 第 6 分野：セキュリティとコンプライアンス（17%）

### 6.1 大規模な ID とアクセスの管理

- **IAM Identity Center**：外部 ID プロバイダー（SAML 2.0／SCIM）と連携し、許可セットをアカウント×グループに割り当て。
- **アクセス許可の境界**：開発者にロール作成を委任しつつ権限昇格を防ぐ。`iam:PermissionsBoundary` 条件キーで境界の指定を強制する。
- **OIDC フェデレーション**：GitHub Actions などの外部 CI から長期的なアクセスキーなしでロールを引き受ける。信頼ポリシーで `sub` クレーム（リポジトリ・ブランチ）を条件にする。
- **IAM Access Analyzer**：外部アクセスの検出（信頼ゾーンの外からアクセス可能なリソース）、未使用のアクセスの検出、ポリシーの検証と生成。
- **ポリシーの評価**：どのポリシーでも明示的な拒否が最優先。SCP・アクセス許可の境界・セッションポリシーは「権限の上限」として働くだけで、それ自体は権限を与えない。許可はアイデンティティベースまたはリソースベースのポリシーで与える。
- **ABAC**：タグを条件にした権限設計で、ロールの数を増やさずに拡張できる。

### 6.2 セキュリティ制御とデータ保護の自動化

| 対象 | 手段 |
|---|---|
| 秘密情報 | Secrets Manager（自動ローテーション、RDS 連携）／Parameter Store SecureString（自動ローテーションなし） |
| 通信の暗号化 | ACM（DNS 検証なら自動更新）、S3 の `aws:SecureTransport` 条件 |
| 保存データの暗号化 | KMS（カスタマー管理キー、キーポリシー、自動ローテーション）、S3 の既定の暗号化 |
| 公開の防止 | S3 パブリックアクセスのブロック（アカウント単位）、SCP、Config ルール |
| ネットワーク | セキュリティグループ、AWS WAF、AWS Firewall Manager（組織全体のポリシー） |
| 機密データ検出 | Amazon Macie（S3） |

**ひっかけ**

- KMS キーのローテーションはキーの素材を更新するだけで、パスワードは変わらない。
- ACM にインポートした証明書は自動更新されない。
- 送信元 IP の制限は TLS の強制にならない。

### 6.3 セキュリティの監視と監査ソリューションの実装

| サービス | 役割 | 組織での使い方 |
|---|---|---|
| AWS CloudTrail | API 操作の記録 | 組織の証跡、ログファイルの整合性の検証（ダイジェストファイル） |
| AWS Config | リソース設定の記録と評価 | 組織のアグリゲーター、適合パック |
| Amazon GuardDuty | 脅威の検出 | 委任管理者、メンバーの自動有効化 |
| AWS Security Hub CSPM（旧 AWS Security Hub） | セキュリティの検出結果の集約とベストプラクティスのチェック | 委任管理者、リージョン間の集約 |
| Amazon Inspector | 脆弱性の継続的なスキャン（EC2、ECR、Lambda） | 委任管理者 |
| Amazon Detective | 検出結果の調査・関連分析 | 委任管理者 |
| AWS Audit Manager | 監査証跡の自動収集（2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始不可） | フレームワークに沿った評価 |

**判断ポイント**：組織全体に展開する問題では「委任管理者」「自動有効化」「集約」のキーワードを持つ選択肢が正解になりやすい。

---

## よく出るサービス比較早見表

| 比較 | 違い |
|---|---|
| 変更セット vs ドリフト検出 | これからの変更の影響 vs 既に起きた手動変更 |
| Run Command vs State Manager | 一度きり vs 継続的に状態を維持 |
| SCP vs アクセス許可の境界 | 組織が設定しアカウント管理者も外せない vs アカウント内で設定 |
| Secrets Manager vs Parameter Store | 自動ローテーションあり vs なし（低コスト） |
| AWS Backup vs Data Lifecycle Manager | 多数のサービスを一元管理 vs EBS スナップショット・AMI のみ |
| パイロットライト vs ウォームスタンバイ | アプリ層は停止 vs 縮小規模で常時稼働 |
| サブスクリプションフィルター vs エクスポートタスク | ほぼリアルタイム vs バッチ |
| CloudWatch Synthetics vs RUM | 能動的な定期確認 vs 実ユーザーの体験 |
| Lambda の失敗時の送信先 vs DLQ | 応答内容を含む記録 vs イベント本体のみ |
| ECR ライフサイクルポリシー vs タグのイミュータビリティ | 古いイメージの削除 vs タグの上書き防止 |

---

## 参考資料

- AWS Certified DevOps Engineer - Professional (DOP-C02) 試験ガイド：<https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02.html>
- 試験ガイド 第 1 分野（SDLC Automation）：<https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02-domain1.html>
- 対象となる AWS サービス：<https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/dop-02-in-scope-services.html>
- 試験に関連する技術と概念：<https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/dop-technologies-concepts.html>
- AWS CodePipeline ユーザーガイド：<https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html>
- AWS CodeDeploy ユーザーガイド：<https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html>
- AWS CloudFormation ユーザーガイド：<https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html>
- AWS Systems Manager ユーザーガイド：<https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html>
- Amazon CloudWatch ユーザーガイド：<https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html>
- AWS での災害対策（ホワイトペーパー）：<https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html>
