---
layout: default
title: AWS Certified Solutions Architect - Associate (SAA-C03) 学習ガイド
---

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#0f3d66'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# AWS Certified Solutions Architect - Associate (SAA-C03) 学習ガイド

> 本ドキュメントは、AWS 公式の試験ガイド「AWS Certified Solutions Architect - Associate (SAA-C03)」と、AWS 各サービスのユーザーガイド、AWS Well-Architected フレームワークなどをもとに、学習用にまとめた非公式資料です。記載の誤りが含まれる可能性があるため、最新・正確な情報は必ず公式サイトをご確認ください。

## 目次

- [試験概要](#試験概要)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 10 か条](#この試験の解き方判断原則-10-か条)
- [第 1 分野：セキュアなアーキテクチャの設計（30%）](#第-1-分野セキュアなアーキテクチャの設計30)
- [第 2 分野：弾力性に優れたアーキテクチャの設計（26%）](#第-2-分野弾力性に優れたアーキテクチャの設計26)
- [第 3 分野：高性能なアーキテクチャの設計（24%）](#第-3-分野高性能なアーキテクチャの設計24)
- [第 4 分野：コストを最適化したアーキテクチャの設計（20%）](#第-4-分野コストを最適化したアーキテクチャの設計20)
- [よく出るひっかけパターン](#よく出るひっかけパターン)
- [参考資料](#参考資料)

---

## 試験概要

| 項目 | 内容 |
|---|---|
| 試験コード | SAA-C03 |
| レベル | アソシエイト |
| 問題形式 | 多肢選択（4 択から 1 つ）、複数応答（5 つ以上の選択肢から 2 つ以上） |
| 問題数 | 65 問（採点対象 50 問＋採点対象外 15 問。採点対象外の問題は区別されない） |
| スコア | 100〜1,000 のスケールスコア |
| 合格点 | 720 |
| 採点モデル | 補整型（compensatory）。分野ごとの合格は不要で、試験全体で合格点に達すればよい |
| 未解答 | 不正解扱い。推測による解答にペナルティはない（＝必ず全問マークする） |
| 試験時間 | 公式の認定ページでご確認ください（試験ガイド本文には記載なし） |

### 対象となる受験者

- AWS のサービスを使ってソリューションを設計した経験が **1 年以上**ある人を想定
- AWS Well-Architected フレームワークに沿って、**要件を満たすアーキテクチャを設計できる**こと
- コンピューティング、ネットワーキング、ストレージ、データベース、セキュリティの各サービスを組み合わせて、**セキュア・弾力的・高性能・低コスト**な構成を選べること

### この試験の特徴

- ほぼすべてが**シナリオ型**。「要件」「制約（運用負荷最小、コスト最小、変更最小など）」を読み取り、最も適切な構成を選ぶ
- 選択肢はどれも「動く」ことが多い。**条件をすべて満たし、かつ余計なものがない**選択肢を選ぶ
- 設問末尾の修飾語（「最も運用負荷が小さい」「最もコスト効率が高い」）が正解を決める

---

## 出題範囲と配点

| 分野 | 名称 | 配点 | タスク |
|---|---|---|---|
| 第 1 分野 | セキュアなアーキテクチャの設計 | **30%** | 1.1 AWS リソースへのセキュアなアクセスの設計／1.2 セキュアなワークロードとアプリケーションの設計／1.3 適切なデータセキュリティ管理の決定 |
| 第 2 分野 | 弾力性に優れたアーキテクチャの設計 | 26% | 2.1 スケーラブルで疎結合なアーキテクチャの設計／2.2 高可用性または耐障害性を備えたアーキテクチャの設計 |
| 第 3 分野 | 高性能なアーキテクチャの設計 | 24% | 3.1 ストレージ／3.2 コンピューティング／3.3 データベース／3.4 ネットワーク／3.5 データ取り込みと変換 |
| 第 4 分野 | コストを最適化したアーキテクチャの設計 | 20% | 4.1 ストレージ／4.2 コンピューティング／4.3 データベース／4.4 ネットワーク |

第 1 分野が最も重く、セキュリティは他の分野の問題にも「前提条件」として紛れ込みます。第 3・第 4 分野は「ストレージ／コンピューティング／データベース／ネットワーク」という同じ切り口を、**性能の観点**と**コストの観点**から問う構造になっています。

---

## この試験の「解き方」：判断原則 10 か条

1. **マネージドサービスを優先する**：「運用負荷を最小に」とあれば、EC2 上の自前構築よりマネージド／サーバーレスを選ぶ
2. **長期認証情報を使わない**：アクセスキーの埋め込み・共有は常に誤り。IAM ロールと一時的な認証情報を使う
3. **最小権限**：必要な権限だけを付与する。上限の強制は SCP やアクセス許可の境界で
4. **疎結合にする**：同期呼び出しで失敗が連鎖する構成より、SQS／SNS／EventBridge を挟む構成
5. **複数 AZ が基本**：高可用性の要件があれば、単一 AZ の選択肢はまず除外する
6. **ステートレスにする**：セッションはインスタンスの外（ElastiCache、DynamoDB）へ
7. **キャッシュで読み取りを逃がす**：CloudFront、ElastiCache、DAX、リードレプリカ
8. **データの特性でストレージを選ぶ**：ブロック（EBS）、ファイル（EFS／FSx）、オブジェクト（S3）
9. **利用パターンで購入オプションを選ぶ**：常時稼働は Savings Plans／リザーブド、中断可能はスポット、変動はサーバーレス
10. **プライベート通信で安全かつ安く**：VPC エンドポイントでインターネットと NAT を回避する

---

## 第 1 分野：セキュアなアーキテクチャの設計（30%）

### 1.1 AWS リソースへのセキュアなアクセスの設計

#### キーワード

IAM ユーザー／グループ／ロール、IAM ポリシー（アイデンティティベース／リソースベース）、信頼ポリシー、AWS STS、AssumeRole、MFA、ルートユーザー、AWS Organizations、SCP、IAM Identity Center、アクセス許可の境界、フェデレーション（SAML 2.0／OIDC）、Amazon Cognito

#### 要点

- **ルートユーザー**：MFA を設定し、ルートユーザーでしかできないタスク以外では使わない。アクセスキーは作成しない
- **IAM ロール**：EC2 はインスタンスプロファイル、Lambda は実行ロール、ECS はタスクロールで権限を得る。認証情報は自動ローテーションされる一時的なもの
- **クロスアカウントアクセス**
  - リソース側アカウントに「相手アカウントを信頼する IAM ロール」を作り、相手が AssumeRole する
  - S3 バケットポリシーや KMS キーポリシーなど、**リソースベースのポリシー**で相手アカウントを直接許可する方法もある
- **ポリシー評価の原則**：明示的な Deny が最優先 → 明示的な Allow → それ以外は暗黙的な Deny
- **SCP**：組織単位（OU）やアカウントに適用する「権限の上限」。SCP 自体は権限を**付与しない**。管理アカウントには効かない
- **アクセス許可の境界**：IAM ユーザー／ロールが持てる権限の上限。開発者にロール作成を委任するときの権限昇格防止に使う
- **IAM Identity Center**：複数アカウントへの従業員の SSO。外部 IdP（SAML 2.0）や Active Directory を ID ソースにでき、権限セットを割り当てる
- **Amazon Cognito**：Web／モバイルアプリの**エンドユーザー**の認証（ユーザープール）と、AWS リソースへの一時認証情報の発行（ID プール）

#### 判断ポイント

| 要件 | 選ぶもの |
|---|---|
| 全アカウントで特定操作・リージョンを禁止 | SCP |
| 委任したロール作成の権限に上限 | アクセス許可の境界 |
| 社員が既存 ID で複数アカウントへ SSO | IAM Identity Center |
| アプリ利用者のサインアップ／サインイン | Cognito ユーザープール |
| EC2 から AWS API を呼ぶ | IAM ロール（インスタンスプロファイル） |
| 外部に公開・共有されたリソースの特定 | IAM Access Analyzer |

### 1.2 セキュアなワークロードとアプリケーションの設計

#### キーワード

VPC、パブリック／プライベートサブネット、セキュリティグループ、ネットワーク ACL、インターネットゲートウェイ、NAT ゲートウェイ、VPC エンドポイント（ゲートウェイ型／インターフェイス型）、AWS PrivateLink、AWS WAF、AWS Shield、Amazon GuardDuty、Amazon Inspector、AWS Security Hub、Amazon Macie、AWS Secrets Manager、AWS Network Firewall

#### 要点

- **セキュリティグループ（SG）とネットワーク ACL（NACL）**

| 観点 | セキュリティグループ | ネットワーク ACL |
|---|---|---|
| 適用単位 | ENI（インスタンス） | サブネット |
| 状態 | ステートフル（戻りは自動許可） | ステートレス（戻りも明示的に許可） |
| ルール | 許可のみ | 許可と拒否 |
| 評価 | すべてのルールを評価 | ルール番号の小さい順に評価 |
| 送信元指定 | CIDR、別の SG を参照可能 | CIDR のみ |

- 3 層構成では、**DB の SG のインバウンドにアプリ層の SG を送信元として指定**するのが定石
- **VPC エンドポイント**
  - ゲートウェイ型：**S3 と DynamoDB のみ**。ルートテーブルにルートを追加。追加料金なし
  - インターフェイス型（PrivateLink）：多くの AWS サービスや自社サービスに対応。サブネット内に ENI を作成。時間料金とデータ処理料金がかかる
- **NAT ゲートウェイ**：プライベートサブネットからインターネットへのアウトバウンド専用。AZ 単位のリソースなので、AZ ごとに配置すると耐障害性が上がる
- **セキュリティサービスの役割分担**

| サービス | 役割 |
|---|---|
| AWS WAF | L7 の HTTP リクエスト検査（SQL インジェクション、XSS、レートベース制限）。CloudFront、ALB、API Gateway などに関連付け |
| AWS Shield Standard | 全利用者に自動・無料の基本 DDoS 保護（L3／L4） |
| AWS Shield Advanced | 有償。高度な DDoS 保護、SRT の支援、DDoS 起因のスケーリング料金の保護 |
| Amazon GuardDuty | CloudTrail、VPC フローログ、DNS ログなどから脅威を検出 |
| Amazon Inspector | EC2、コンテナイメージ、Lambda の脆弱性を継続的にスキャン |
| Amazon Macie | S3 内の機密データ（PII など）を検出 |
| AWS Security Hub CSPM（旧 AWS Security Hub） | 各サービスの検出結果を集約し、セキュリティ標準への準拠を評価 |
| AWS Network Firewall | VPC 向けのマネージドなステートフルファイアウォール |

- **認証情報の管理**：DB 認証情報など自動ローテーションが必要なものは Secrets Manager。設定値や単純なパラメータは Systems Manager パラメータストア（SecureString で暗号化可能）

#### ひっかけ

- 「セキュリティグループで特定 IP を拒否」→ SG に拒否ルールはない。NACL を使う
- 「GuardDuty で攻撃を遮断」→ GuardDuty は検出のみ。遮断は WAF や NACL などと連携して行う
- 「Secrets Manager にゲートウェイ型エンドポイント」→ ゲートウェイ型は S3 と DynamoDB のみ

### 1.3 適切なデータセキュリティ管理の決定

#### キーワード

保管時の暗号化、転送中の暗号化、AWS KMS（AWS マネージドキー／カスタマーマネージドキー）、キーポリシー、SSE-S3／SSE-KMS／SSE-C、クライアント側暗号化、AWS CloudHSM、AWS Certificate Manager（ACM）、S3 オブジェクトロック、S3 バージョニング、MFA 削除、AWS Backup、aws:SecureTransport

#### 要点

- **S3 のサーバー側暗号化**
  - SSE-S3：S3 がキーを管理。最も手軽（新規オブジェクトはデフォルトで SSE-S3 により暗号化される）
  - SSE-KMS：KMS キーを使用。キーポリシーでの利用制御と CloudTrail による監査が可能
  - SSE-C：利用者がリクエストごとにキーを提供
- **KMS**：カスタマーマネージドキーはキーポリシー、自動ローテーション設定、無効化・削除のスケジュールなどを利用者が管理できる。専用ハードウェアでのキー管理が必要なら CloudHSM
- **RDS の暗号化**：作成時に有効化する。既存の暗号化されていないインスタンスは、スナップショット → 暗号化コピー → 復元の手順で暗号化する
- **EBS の暗号化**：リージョン単位で「デフォルトで暗号化」を有効化できる。暗号化されたボリュームのスナップショットも暗号化される
- **転送中の暗号化**：ACM で証明書を発行して ALB／CloudFront で HTTPS を終端。S3 はバケットポリシーで aws:SecureTransport が false の要求を拒否
- **S3 オブジェクトロック（WORM）**
  - コンプライアンスモード：保持期間中はルートユーザーも削除・上書き不可
  - ガバナンスモード：特別な権限を持つユーザーは保護を解除できる
  - リーガルホールド：期限なしの保持
- **データのバックアップ**：AWS Backup で複数サービスのバックアップを一元的にポリシー管理。クロスリージョン・クロスアカウントのコピーも可能

---

## 第 2 分野：弾力性に優れたアーキテクチャの設計（26%）

### 2.1 スケーラブルで疎結合なアーキテクチャの設計

#### キーワード

Amazon SQS（標準／FIFO）、デッドレターキュー、可視性タイムアウト、ロングポーリング、Amazon SNS、ファンアウト、Amazon EventBridge、AWS Step Functions、AWS Lambda、Amazon API Gateway、Amazon ECS／EKS、AWS Fargate、Amazon ElastiCache、マイクロサービス、イベント駆動

#### 要点

- **SQS**
  - 標準キュー：ほぼ無制限のスループット、少なくとも 1 回の配信、ベストエフォートの順序
  - FIFO キュー：メッセージグループ ID 内の順序保証と重複排除
  - 可視性タイムアウト：受信したメッセージを他の受信者から一時的に見えなくする時間。処理時間より長く設定する
  - デッドレターキュー：最大受信数を超えたメッセージを隔離
  - ロングポーリング：空の応答を減らし、コストと遅延を抑える
- **SNS**：パブリッシュ／サブスクライブ型。1 つのメッセージを複数の購読者（SQS、Lambda、HTTP、メールなど）へプッシュ配信する。**SNS → 複数の SQS** がファンアウトの定番
- **EventBridge**：イベントバスとルールでイベントをルーティング。AWS サービスや SaaS のイベント、スケジュール実行にも対応
- **Step Functions**：複数ステップのワークフローを、リトライ、分岐、並列処理、エラー処理付きで宣言的に定義
- **Lambda**：イベント駆動のサーバーレス実行。最大実行時間は 15 分。長時間処理は ECS／Fargate や AWS Batch を検討
- **コンテナ**：ECS／EKS のデータプレーンに Fargate を選ぶとサーバー管理が不要
- **ステートレス化**：セッションは ElastiCache や DynamoDB へ。スティッキーセッションは「固定」するだけで根本解決ではない
- **API Gateway**：REST／HTTP／WebSocket API のフロントエンド。スロットリング、認可（Cognito、Lambda オーソライザー）、キャッシュ

#### 判断ポイント

| 要件 | 選ぶもの |
|---|---|
| 処理を非同期化してバッファしたい | SQS |
| 1 つのイベントを複数システムへ | SNS ＋ SQS のファンアウト、または EventBridge |
| 順序と重複排除が必要 | SQS FIFO |
| 複数ステップの制御・リトライ・分岐 | Step Functions |
| S3 アップロード契機の処理 | S3 イベント通知 → Lambda（または EventBridge） |
| サーバー管理なしのコンテナ | ECS／EKS on Fargate |

### 2.2 高可用性または耐障害性を備えたアーキテクチャの設計

#### キーワード

リージョン、アベイラビリティーゾーン（AZ）、マルチ AZ、Elastic Load Balancing（ALB／NLB／GWLB）、Auto Scaling、ヘルスチェック、Amazon Route 53（ルーティングポリシー）、RDS マルチ AZ、リードレプリカ、Aurora レプリカ、Aurora Global Database、DynamoDB グローバルテーブル、S3 クロスリージョンレプリケーション、AWS Backup、災害対策（DR）戦略、RTO／RPO

#### 要点

- **ELB の使い分け**
  - ALB：L7（HTTP/HTTPS）。パスベース・ホストベースのルーティング、Lambda をターゲットにできる
  - NLB：L4（TCP/UDP/TLS）。高性能、AZ ごとの静的 IP（Elastic IP の割り当ても可）
  - GWLB：サードパーティの仮想アプライアンスを透過的に挿入
- **Auto Scaling ＋ 複数 AZ ＋ ELB** が Web 層の高可用性の基本形。ELB のヘルスチェックを Auto Scaling に使えば、アプリの異常でも置き換えられる
- **RDS**
  - マルチ AZ 配置：別 AZ に同期スタンバイ、自動フェイルオーバー（可用性向上が目的）
  - リードレプリカ：非同期レプリケーションで読み取りをスケール（性能向上が目的）。別リージョンにも作成でき、手動で昇格できる
- **Aurora**：ストレージは 3 つの AZ に 6 つのコピーを保持。Aurora レプリカは最大 15 個で、フェイルオーバー先にもなる。リージョン障害対策は Aurora Global Database
- **DynamoDB**：データはリージョン内の複数 AZ に自動的に複製。マルチリージョンのアクティブ/アクティブはグローバルテーブル
- **Route 53 のルーティングポリシー**

| ポリシー | 用途 |
|---|---|
| シンプル | 単一リソース |
| フェイルオーバー | アクティブ/パッシブ（ヘルスチェックと組み合わせる） |
| 加重 | 割合で分散（カナリアリリースなど） |
| レイテンシー | 最も低レイテンシーのリージョンへ |
| 位置情報 | 利用者の国・大陸で振り分け（コンテンツの地域制限など） |
| 地理的近接性 | リソースとの距離とバイアス値で振り分け |
| 複数値回答 | 正常な複数の値をランダムに返す |

- **DR 戦略**（RTO／RPO が短いほどコスト増）

| 戦略 | 平常時の状態 | RTO／RPO の目安 |
|---|---|---|
| バックアップとリストア | バックアップのみ | 時間単位 |
| パイロットライト | データは常時複製、アプリ層は停止 | 数十分〜 |
| ウォームスタンバイ | 縮小版の環境が常時稼働 | 分単位 |
| マルチサイト（アクティブ/アクティブ） | 本番同等の環境が常時稼働 | ほぼゼロ |

- **ストレージの可用性**：EBS は単一 AZ に属する（スナップショットは別 AZ・別リージョンで復元可能）。EFS（リージョナル）と S3 は複数 AZ に冗長化

#### ひっかけ

- 「マルチ AZ のスタンバイで読み取りを分散」→ 従来のマルチ AZ 配置（DB インスタンス）のスタンバイは読み取りに使えない。読み取り分散はリードレプリカ
- 「EBS を別 AZ のインスタンスにアタッチ」→ 不可。共有なら EFS
- 「VPC ピアリングで推移的に接続」→ 不可。多数の VPC は Transit Gateway

---

## 第 3 分野：高性能なアーキテクチャの設計（24%）

### 3.1 高性能でスケーラブルなストレージソリューションの決定

#### 要点

| ストレージ | 種類 | 特徴 |
|---|---|---|
| Amazon EBS | ブロック | EC2 にアタッチ。単一 AZ。gp3（汎用 SSD）、io2（プロビジョンド IOPS SSD）、st1（スループット最適化 HDD）、sc1（コールド HDD） |
| インスタンスストア | ブロック | ホストに物理接続された一時ストレージ。高速だが停止・終了でデータが消える |
| Amazon EFS | ファイル（NFS） | Linux 向け共有ファイルシステム。複数 AZ から同時アクセス。容量は自動伸縮 |
| Amazon FSx for Windows File Server | ファイル（SMB） | Windows 向け。AD 統合、NTFS 権限 |
| Amazon FSx for Lustre | ファイル | HPC・機械学習向けの並列ファイルシステム。S3 と連携 |
| Amazon FSx for NetApp ONTAP | ファイル（NFS/SMB/iSCSI） | NetApp ONTAP の機能をマネージドで利用 |
| Amazon S3 | オブジェクト | 事実上無制限の容量。高い耐久性 |

- **S3 の性能**：プレフィックスを分けると並列性が上がる。大きなファイルはマルチパートアップロード。遠距離からのアップロードは S3 Transfer Acceleration
- **st1／sc1 はブートボリュームに使えない**
- **ハイブリッド**：オンプレミスから S3 や FSx をファイル共有として使うなら AWS Storage Gateway。大量データの移行は AWS DataSync（オンライン）や AWS Snowball 系（オフライン。Snowball Edge は新規顧客への提供を終了しており、代替のオフライン転送として AWS Data Transfer Terminal がある）

### 3.2 高性能で伸縮性のあるコンピューティングソリューションの設計

#### 要点

- **EC2 インスタンスファミリー**：汎用（M、T）、コンピューティング最適化（C）、メモリ最適化（R、X）、ストレージ最適化（I、D）、高速コンピューティング（P、G、Inf、Trn）
- **プレイスメントグループ**
  - クラスター：同一 AZ 内で近接配置し、低レイテンシー・高スループット（HPC）
  - パーティション：パーティション単位でハードウェアを分離（Hadoop、Cassandra など）
  - スプレッド：インスタンスごとに別ハードウェア（少数の重要インスタンス）
- **Auto Scaling のポリシー**
  - ターゲット追跡：目標値（CPU 50% など）を維持。最も手軽
  - ステップ／シンプル：アラームの閾値と増減幅を自分で定義
  - スケジュール：既知の時刻に合わせて容量を変更
  - 予測スケーリング：過去の傾向から先回りして容量を確保
- **Lambda の性能**：メモリを増やすと CPU も比例して割り当てられる。コールドスタート対策はプロビジョニングされた同時実行。予約された同時実行は「確保と上限」
- **AWS Batch**：大量のバッチジョブを、マネージドな計算環境（EC2、スポット、Fargate）で実行

### 3.3 高性能なデータベースソリューションの決定

#### 要点

| 要件 | 選ぶもの |
|---|---|
| リレーショナル、マネージド | Amazon RDS（MySQL、PostgreSQL、MariaDB、Oracle、SQL Server など） |
| 高性能・高可用なリレーショナル | Amazon Aurora |
| キーバリュー、1 桁ミリ秒、サーバーレス | Amazon DynamoDB |
| DynamoDB の読み取りをマイクロ秒に | DynamoDB Accelerator（DAX） |
| インメモリキャッシュ | Amazon ElastiCache |
| データウェアハウス、大規模分析 | Amazon Redshift |
| グラフ（関係性） | Amazon Neptune |
| ドキュメント（MongoDB 互換） | Amazon DocumentDB |
| 時系列 | Amazon Timestream |

- **読み取りのスケール**：リードレプリカ、Aurora レプリカ、ElastiCache、DAX
- **接続数の問題**：Lambda から RDS へ大量に接続するなら RDS Proxy で接続をプールする
- **キャッシュ戦略**：遅延読み込み（キャッシュミス時に DB から読み込む）と書き込みスルー（書き込み時にキャッシュも更新）

### 3.4 高性能でスケーラブルなネットワークアーキテクチャの決定

#### 要点

- **CloudFront**：エッジでキャッシュする CDN。S3 オリジンはオリジンアクセスコントロール（OAC）で直接アクセスを防ぐ。動的コンテンツの高速化にも使える
- **Global Accelerator**：2 つの静的エニーキャスト IP。TCP/UDP。AWS グローバルネットワーク経由で最適なリージョンへ。高速なリージョン間フェイルオーバー
- **VPC 間接続**
  - VPC ピアリング：1 対 1。推移的ルーティング不可。CIDR の重複不可
  - Transit Gateway：ハブアンドスポーク。多数の VPC とオンプレミスを集約
  - PrivateLink：特定のサービスだけを他の VPC に公開
- **オンプレミス接続**
  - Site-to-Site VPN：インターネット上の暗号化トンネル。すぐに構築できる
  - Direct Connect：専用線。帯域とレイテンシーが安定。暗号化が必要なら Direct Connect 上で VPN を併用する
- **ENA／EFA**：拡張ネットワーキング。EFA は HPC の低レイテンシーなノード間通信向け

### 3.5 高性能なデータ取り込みと変換ソリューションの決定

#### 要点

| 要件 | 選ぶもの |
|---|---|
| リアルタイムのストリーム処理、複数の消費者 | Amazon Kinesis Data Streams |
| ストリームを S3／Redshift などへマネージドに配信 | Amazon Data Firehose |
| ストリームの Flink 処理 | Amazon Managed Service for Apache Flink |
| Kafka 互換 | Amazon MSK |
| ETL、データカタログ | AWS Glue |
| S3 へのサーバーレス SQL | Amazon Athena |
| Hadoop／Spark | Amazon EMR |
| データレイクの権限管理 | AWS Lake Formation |
| 可視化・BI | Amazon QuickSight |

- **Athena のコスト・性能**：スキャン量に応じた課金。Parquet などの列指向形式、圧縮、パーティション分割でスキャン量を減らす

---

## 第 4 分野：コストを最適化したアーキテクチャの設計（20%）

### 4.1 コストを最適化したストレージソリューションの設計

#### S3 ストレージクラス

| クラス | 用途 |
|---|---|
| S3 Standard | 頻繁にアクセス |
| S3 Intelligent-Tiering | アクセスパターンが不明・変化。自動で階層移動、取り出し料金なし |
| S3 Standard-IA | 低頻度だが即時取り出しが必要。複数 AZ |
| S3 One Zone-IA | 低頻度、再作成可能なデータ。単一 AZ |
| S3 Glacier Instant Retrieval | 四半期に 1 回程度、ミリ秒で取り出し |
| S3 Glacier Flexible Retrieval | 年に数回、分〜時間単位で取り出し |
| S3 Glacier Deep Archive | 長期保管で最安。標準の取り出しは 12 時間以内 |

- **ライフサイクルルール**：経過日数でストレージクラスを移行し、有効期限で削除
- **EBS**：gp2 から gp3 への移行で GB 単価を下げ、IOPS／スループットを独立に設定。未使用のボリュームや古いスナップショットを削除
- **ストレージの見える化**：S3 Storage Lens、S3 ストレージクラス分析

### 4.2 コストを最適化したコンピューティングソリューションの設計

#### 購入オプション

| オプション | 特徴 | 向くワークロード |
|---|---|---|
| オンデマンド | 秒単位課金（Linux など）、コミットなし | 短期・予測不能 |
| Compute Savings Plans | 金額コミット、EC2／Fargate／Lambda に適用、ファミリー・リージョン変更可 | 常時稼働で構成が変わりうる |
| EC2 Instance Savings Plans | 特定リージョンのファミリーに限定、割引率が高い | 構成が固定 |
| リザーブドインスタンス | 1 年／3 年。スタンダードとコンバーティブル | 構成が固定 |
| スポットインスタンス | 大幅割引、2 分前通知で中断あり | 中断可能・柔軟なバッチ |
| Dedicated Hosts | 物理サーバーを専有 | ソフトウェアライセンス要件 |

- **適正サイズ化**：AWS Compute Optimizer の推奨を活用。Graviton（Arm）インスタンスで価格性能比を改善
- **停止スケジュール**：開発環境は業務時間外に停止
- **サーバーレス**：アイドル時間が長いなら Lambda や Fargate で「使った分だけ」

### 4.3 コストを最適化したデータベースソリューションの設計

#### 要点

- **RDS／Aurora**：常時稼働で構成固定ならリザーブドインスタンス。変動が大きいなら Aurora Serverless v2
- **DynamoDB**：予測可能ならプロビジョンドキャパシティ＋ Auto Scaling。予測不能ならオンデマンド。アクセス頻度が低いテーブルは Standard-IA テーブルクラス。不要な項目は TTL で自動削除
- **キャッシュによるコスト削減**：読み取りを ElastiCache や DAX で吸収し、DB のサイズを抑える
- **データの置き場所**：分析用の古いデータは S3 にエクスポートして Athena で分析する

### 4.4 コストを最適化したネットワークアーキテクチャの設計

#### 要点

- **データ転送料金の基本**
  - インターネットから AWS へのインバウンドは原則無料
  - 同一 AZ 内のプライベート IP による EC2 間通信は無料、AZ 間は有料
  - リージョン間、インターネットへのアウトバウンドは有料
  - S3 から CloudFront への転送は無料
- **NAT ゲートウェイ**：時間料金＋データ処理料金。S3／DynamoDB への通信はゲートウェイ型エンドポイントへ逃がす
- **CloudFront**：キャッシュでオリジンからの転送を削減
- **Direct Connect**：大量・継続的な転送では、インターネット経由よりデータ転送料金を抑えられる場合がある
- **コスト管理ツール**：AWS Cost Explorer（分析）、AWS Budgets（予算とアラート）、コスト配分タグ、AWS Cost and Usage Report

---

## よく出るひっかけパターン

| 誤った選択肢の典型 | 正しい考え方 |
|---|---|
| アクセスキーをコード・ユーザーデータに保存 | IAM ロールと一時認証情報 |
| SG で拒否ルール | NACL で拒否 |
| SCP で権限を付与 | SCP は上限の設定のみ |
| 既存 RDS の暗号化をその場で有効化 | スナップショットの暗号化コピーから復元 |
| オブジェクトロックのガバナンスモードで「誰も削除不可」 | コンプライアンスモード |
| 単一 SQS キューで複数システムに配信 | SNS ＋ SQS のファンアウト |
| 予約された同時実行でコールドスタート対策 | プロビジョニングされた同時実行 |
| Global Accelerator で S3 を配信 | CloudFront（OAC） |
| EFS を Windows のファイル共有に | FSx for Windows File Server |
| 夜間だけのバッチにリザーブドインスタンス | スポットインスタンス |
| 要求者支払いで一般利用者への配信コスト削減 | CloudFront |

---

## 参考資料

**試験ガイド・認定情報**
- AWS Certified Solutions Architect - Associate (SAA-C03) 試験ガイド：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf
- 試験の対象となる AWS サービス：https://docs.aws.amazon.com/ja_jp/aws-certification/latest/userguide/saa-03-in-scope-services.html
- AWS Certified Solutions Architect - Associate：https://aws.amazon.com/certification/certified-solutions-architect-associate/

**設計の原則**
- AWS Well-Architected フレームワーク：https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- AWS でのディザスタリカバリ（ホワイトペーパー）：https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html

**サービスのドキュメント**
- IAM ユーザーガイド：https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
- AWS Organizations のサービスコントロールポリシー：https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
- Amazon VPC ユーザーガイド：https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
- Amazon S3 ストレージクラス：https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html
- S3 オブジェクトロック：https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- Amazon SQS 開発者ガイド：https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html
- Amazon RDS ユーザーガイド：https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html
- Amazon EC2 Auto Scaling ユーザーガイド：https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html
- Savings Plans ユーザーガイド：https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html

<button id="scroll-top-btn" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="ページトップに戻る" title="ページトップに戻る" style="position:fixed;bottom:24px;right:24px;width:44px;height:44px;border-radius:50%;background:#1a5e9a;color:#fff;border:none;cursor:pointer;font-size:1.1rem;line-height:1;opacity:0;visibility:hidden;transition:opacity 0.25s,visibility 0.25s;z-index:900;box-shadow:0 2px 8px rgba(0,0,0,0.2);">↑</button>

<script>
(function(){
  var btn = document.getElementById('scroll-top-btn');
  window.addEventListener('scroll', function(){
    if (window.scrollY > 300) { btn.style.opacity = '1'; btn.style.visibility = 'visible'; }
    else { btn.style.opacity = '0'; btn.style.visibility = 'hidden'; }
  }, { passive: true });
})();
</script>
