---
layout: default
title: AWS Certified Solutions Architect - Professional (SAP-C03) 学習ガイド
---

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#163a5c'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# AWS Certified Solutions Architect - Professional (SAP-C03) 学習ガイド

> 本ドキュメントは、AWS 公式の試験ガイド「AWS Certified Solutions Architect - Professional (SAP-C03)」と、各分野で挙げられている AWS サービスの公式ドキュメントをもとに、学習用にまとめた非公式資料です。記載の誤りが含まれる可能性があるため、最新・正確な情報は必ず公式サイトをご確認ください。

## 目次

- [試験概要](#試験概要)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 10 か条](#この試験の解き方判断原則-10-か条)
- [第 1 分野：クラウド向けのアーキテクチャ設計と実装（25%）](#第-1-分野クラウド向けのアーキテクチャ設計と実装25)
- [第 2 分野：セキュリティ、コンプライアンス、ガバナンス（25%）](#第-2-分野セキュリティコンプライアンスガバナンス25)
- [第 3 分野：コスト最適化アーキテクチャの設計（15%）](#第-3-分野コスト最適化アーキテクチャの設計15)
- [第 4 分野：回復性、移行、事業継続（15%）](#第-4-分野回復性移行事業継続15)
- [第 5 分野：運用上の優秀性と自動化（20%）](#第-5-分野運用上の優秀性と自動化20)
- [よくあるひっかけと見分け方](#よくあるひっかけと見分け方)
- [参考資料](#参考資料)

---

## 試験概要

| 項目 | 内容 |
|---|---|
| 試験コード | SAP-C03（SAP-C02 の後継） |
| 問題数 | 75 問（採点対象 65 問＋採点対象外 10 問。採点対象外の問題は区別されない） |
| 試験時間 | 180 分 |
| 問題形式 | 択一式（正解 1 つ＋誤答 3 つ）、複数選択式（5 つ以上の選択肢から 2 つ以上を選ぶ。すべて正しく選んだ場合のみ得点） |
| 結果 | 合格／不合格 |
| スコア | 100〜1,000 のスケールスコア。合格点は **750** |
| 採点モデル | 補整型（compensatory）。分野ごとの合格は不要で、試験全体で合格点に達すればよい |
| 未解答 | 不正解扱い。推測による解答にペナルティはない（＝必ず全問マークする） |
| 受験料 | 300 USD（認定ページの記載。為替などにより追加費用がかかる場合がある） |

SAP-C03 では、SAP-C02 の 4 分野構成から **5 分野構成**に再編されました。セキュリティ・ガバナンスとコスト最適化が独立した分野になり、生成 AI（Amazon Bedrock、Bedrock AgentCore、Bedrock ガードレールなど）を設計に組み込む観点が各分野に追加されています。旧版との違いは公式の「Comparison of SAP-C02 and SAP-C03」ページで確認できます。

### 対象となる受験者のイメージ

- 複数アカウント・複数リージョンにまたがる AWS 環境の設計・移行・統制を担うソリューションアーキテクト
- 要件（可用性、セキュリティ、コスト、運用性、規制）のトレードオフを比較し、**最も要件に合う 1 案を選べる**こと
- 個々のサービスの機能だけでなく、「組織全体でどう強制するか」「どう自動化するか」まで含めて設計できること

---

## 出題範囲と配点

| 分野 | 名称 | 配点 | タスク |
|---|---|---|---|
| 第 1 分野 | クラウド向けのアーキテクチャ設計と実装 | **25%** | 1.1 クラウド向けアーキテクチャの設計／1.2 AI/ML サービスの統合／1.3 ハイブリッドクラウド統合パターン／1.4 ネットワークアーキテクチャ／1.5 データ・ストレージ・データベースアーキテクチャ |
| 第 2 分野 | セキュリティ、コンプライアンス、ガバナンス | **25%** | 2.1 アイデンティティセキュリティ／2.2 暗号化と鍵管理／2.3 マルチアカウントのガバナンスとコンプライアンス／2.4 コンプライアンス要件を満たす設計／2.5 セキュリティと責任ある AI の統制 |
| 第 3 分野 | コスト最適化アーキテクチャの設計 | 15% | 3.1 料金モデルに基づく設計／3.2 データ転送とネットワークコストの最適化／3.3 コスト配分と可視化／3.4 ストレージとデータベースのコスト最適化 |
| 第 4 分野 | 回復性、移行、事業継続 | 15% | 4.1 AWS のフレームワークを使った移行戦略／4.2 災害対策アーキテクチャ／4.3 事業継続とレジリエンス |
| 第 5 分野 | 運用上の優秀性と自動化 | 20% | 5.1 Infrastructure as Code／5.2 CI/CD と DevSecOps パイプライン／5.3 オブザーバビリティとモニタリング／5.4 運用自動化と回復性のあるシステム |

第 1 分野と第 2 分野で全体の半分を占めます。とくに第 2 分野は SCP・RCP・Control Tower・IAM Identity Center・KMS など「組織全体で統制を強制する」設計が中心で、プロフェッショナルらしい判断が求められます。

---

## この試験の「解き方」：判断原則 10 か条

1. **要件の「制約語」を先に拾う**：「運用負荷を最小に」「最もコスト効率よく」「ダウンタイムを最小に」「既存コードを変更せずに」など、1 語で正解が絞られることが多い。
2. **マネージド優先**：同じ要件を満たすなら、EC2 上の自前構築よりマネージドサービスが正解になりやすい。
3. **予防的統制 ＞ 検出的統制**：「〜できないようにしたい」は SCP・RCP・キーポリシー・CloudFormation フックなどの予防策。Config ルールや通知は「検出」で、事後対応にとどまる。
4. **組織全体への適用は Organizations 統合機能**：StackSets（サービスマネージド）、AWS Backup ポリシー、タグポリシー、Security Hub の委任管理者など。
5. **長期認証情報を排除する**：IAM ユーザーのアクセスキーより、IAM ロール、IAM Identity Center、IAM Roles Anywhere、Secrets Manager の自動ローテーション。
6. **疎結合と非同期化**：同期呼び出しの連鎖は障害が波及する。SQS・SNS・EventBridge・Step Functions で切り離す。
7. **RTO/RPO とコストの対応を覚える**：バックアップ／リストア → パイロットライト → ウォームスタンバイ → マルチサイトの順に RTO/RPO が短くなりコストが上がる。
8. **DNS とエニーキャストの違い**：DNS（Route 53）はクライアントのキャッシュに左右される。即時の切り替えや固定 IP が必要なら Global Accelerator。
9. **データ転送コストは経路で決まる**：NAT ゲートウェイ、AZ 間、リージョン間、Transit Gateway のデータ処理料金を意識し、VPC エンドポイントや同一 AZ 配置で削減する。
10. **生成 AI は「RAG・ガードレール・人の承認」の 3 点セット**：ナレッジベース、Bedrock ガードレール、Step Functions の承認フローが典型的な組み合わせ。

---

## 第 1 分野：クラウド向けのアーキテクチャ設計と実装（25%）

### 1.1 クラウド向けアーキテクチャの設計

**キーワード**：EventBridge、SQS、SNS、Kinesis、Step Functions、ECS、EKS、Fargate、ECR、VPC Lattice、ECS Service Connect、ALB、NLB、API Gateway、CloudFront Functions、Lambda@Edge、WebSocket API、マルチテナント分離

**要点**

- **イベント駆動の基本パターン**
  - SNS → 複数 SQS のファンアウト：1 つのイベントを複数のサービスが独立して処理する。サブスクライバーの障害がパブリッシャーに波及しない。
  - EventBridge：イベントパターンによるルーティング、SaaS 連携、**クロスアカウントのイベントバス**への転送が得意。
  - Kinesis Data Streams：順序保証（シャード内）と複数コンシューマーによるリプレイが必要なストリーム処理。
- **Step Functions の使い分け**
  - 標準ワークフロー：最長 1 年、実行履歴を保持、長時間・監査が必要な業務フロー向け。
  - Express ワークフロー：最長 5 分、大量・短時間のイベント処理向けで低コスト。
  - Retry と Catch で再試行と補償処理（Saga パターン）を宣言的に定義できる。
- **ステートレス化**：セッションは ElastiCache や DynamoDB に外出しし、インスタンスやタスクを自由にスケール・置換できるようにする。
- **コンテナ**：運用負荷を下げるなら Fargate。Kubernetes の API やエコシステムが必要なら EKS。サービス間通信は ECS Service Connect（ECS 内）や VPC Lattice（アカウント・VPC をまたぐ、CIDR 重複可）。
- **入口の選択**
  - ALB：HTTP/HTTPS、パス・ホストベースのルーティング、認証連携。
  - NLB：TCP/UDP、超低レイテンシー、静的 IP、PrivateLink の背後。
  - API Gateway：REST/HTTP/WebSocket API、スロットリング、使用量プラン、認可。
- **エッジ処理**：軽量なヘッダー操作や URL 書き換えは CloudFront Functions、ネットワーク呼び出しやボディ参照が必要なら Lambda@Edge。
- **マルチテナント分離**：サイロ（テナント別アカウント・リソース）、プール（共有リソース＋論理分離）、ブリッジ（混在）。DynamoDB では `dynamodb:LeadingKeys` 条件でパーティションキー単位のアクセス制御ができる。

**ひっかけ**

- 「障害時にも受付を継続したい」で ALB やタイムアウト短縮を選ばない。根本は非同期化。
- 数時間かかるワークフローに Express ワークフローは使えない。

### 1.2 AI/ML サービスのアーキテクチャへの統合

**キーワード**：Amazon Bedrock、Bedrock ナレッジベース、Bedrock AgentCore、RAG、SageMaker AI エンドポイント

**要点**

- **RAG（検索拡張生成）**：社内文書を検索して根拠付きの回答を生成する。Bedrock ナレッジベースは S3 などのデータソースからの取り込み、チャンク化、埋め込み、ベクトルストアへの格納、検索をマネージドで行う。データソースの同期で更新を反映する。
- **ファインチューニングとの違い**：ファインチューニングはモデルの振る舞いや文体の調整向けで、頻繁に変わる知識の反映や根拠提示には RAG が向く。
- **AI エージェントの本番運用**：Bedrock AgentCore は、セッション分離された実行環境（Runtime）、外部ツールへのアクセスの認証管理（Identity）、ツール連携、メモリ、可観測性などの機能を提供する。
- **SageMaker AI の推論オプション**
  - リアルタイム推論：常時低レイテンシー。
  - サーバーレス推論：断続的なトラフィック。アイドル時はコンピュート料金なし、コールドスタートあり。
  - 非同期推論：大きなペイロード、長時間処理、キュー経由。
  - バッチ変換：まとまったデータセットへのオフライン推論。

### 1.3 ハイブリッドクラウド統合パターンの設計

**キーワード**：Direct Connect、Site-to-Site VPN、Transit Gateway、DataSync、Storage Gateway、Transfer Family、Amazon MQ、Route 53 Resolver、EKS Anywhere、ECS Anywhere、Outposts、Local Zones

**要点**

- **接続**
  - Direct Connect：専用線。インターネットを経由しない安定した帯域。
  - トランジット VIF ＋ Direct Connect ゲートウェイ ＋ Transit Gateway：多数の VPC へハブ＆スポークで接続。
  - プライベート VIF：VPC（仮想プライベートゲートウェイ）または Direct Connect ゲートウェイへ接続。
  - パブリック VIF：S3 などの AWS パブリックエンドポイント向け。
  - Site-to-Site VPN：迅速に構築でき、Direct Connect のバックアップ経路としても使う。
- **ハイブリッド DNS**
  - VPC → オンプレミス：Route 53 Resolver のアウトバウンドエンドポイント＋転送ルール。
  - オンプレミス → VPC（プライベートホストゾーン）：インバウンドエンドポイント。
  - 転送ルールは AWS RAM でアカウント間共有できる。
- **データ連携**
  - DataSync：NFS/SMB/HDFS/オブジェクトストレージから S3・EFS・FSx へのオンライン転送。暗号化、整合性検証、帯域制御、スケジュール。
  - Storage Gateway：オンプレミスから S3 などを使い続けるハイブリッドストレージ（ファイル、ボリューム、テープ）。
  - Transfer Family：SFTP/FTPS/FTP/AS2 による取引先とのファイル授受。
  - Amazon MQ：ActiveMQ/RabbitMQ 互換。既存アプリのメッセージングをコード変更少なく移行。
- **ハイブリッドコンピュート**：Outposts（顧客施設に AWS のハードウェアを設置、AWS が保守）、Local Zones（大都市近郊の AWS 拠点）、ECS Anywhere・EKS Anywhere（自社ハードウェアで AWS 管理のコンテナ運用）。

### 1.4 ネットワークアーキテクチャの設計

**キーワード**：VPC ピアリング、Transit Gateway、PrivateLink、VPC IPAM、Network Firewall、AWS WAF、Gateway Load Balancer、セキュリティグループ、ネットワーク ACL、VPC フローログ、IPv6、Route 53 ルーティングポリシー、Global Accelerator

**要点**

- **VPC 間接続の選択**
  - VPC ピアリング：1 対 1、推移的ルーティング不可、CIDR 重複不可。少数の VPC 向け。
  - Transit Gateway：ハブ＆スポーク、ルートテーブルでセグメント分離、リージョン間ピアリング。データ処理料金がかかる。
  - PrivateLink：サービス単位の公開。CIDR 重複可、ネットワーク全体を接続しない。SaaS 提供の定番。
  - VPC Lattice：アプリケーション層のサービス間接続と認証ポリシー。
- **IP アドレス管理**：VPC IPAM で組織全体のプールを定義し、重複しない CIDR を自動割り当て。
- **集中インスペクション**：Transit Gateway ＋インスペクション VPC ＋ Network Firewall（ステートフル、ドメインフィルタリング、IPS ルール）。サードパーティのアプライアンスを使うなら Gateway Load Balancer。
- **セキュリティグループとネットワーク ACL**：SG はステートフルで許可ルールのみ、NACL はステートレスで拒否ルールも書ける。どちらもドメイン名では制御できない。
- **グローバルルーティング**
  - Route 53：シンプル、加重、レイテンシー、フェイルオーバー、位置情報、地理的近接性、複数値回答、IP ベース。
  - Global Accelerator：静的エニーキャスト IP、TCP/UDP、DNS キャッシュに依存しない高速なフェイルオーバー。

### 1.5 データ・ストレージ・データベースアーキテクチャの設計

**キーワード**：S3、Lake Formation、Redshift Spectrum、Apache Iceberg、EMR、Redshift、MSK、AppFlow、RDS、Aurora、DynamoDB、ElastiCache、DAX、EBS、EFS、FSx、Glue データカタログ、Clean Rooms

**要点**

- **データレイク**：S3 にデータを置き、Glue データカタログでメタデータを管理し、Athena・Redshift Spectrum・EMR で分析する。Lake Formation で列・行・セルレベルの権限を一元管理する。
- **データベースの選択**
  - リレーショナルでトランザクション：RDS／Aurora。
  - キーと値、大規模・低レイテンシー：DynamoDB。
  - 分析（DWH）：Redshift。
- **高可用性とグローバル化**
  - RDS マルチ AZ：同期スタンバイで AZ 障害に備える。リードレプリカは読み取りの拡張。
  - Aurora Global Database：プライマリリージョンで書き込み、セカンダリリージョンへ低遅延で複製、リージョン障害時に昇格。
  - DynamoDB グローバルテーブル：複数リージョンでの読み書き（マルチアクティブ）。
- **キャッシュ**：DynamoDB 専用で API 互換のマイクロ秒単位キャッシュは DAX。汎用キャッシュは ElastiCache。
- **ファイルストレージ**：Linux/NFS は EFS、Windows/SMB・AD 統合は FSx for Windows File Server、HPC は FSx for Lustre、NetApp 互換は FSx for NetApp ONTAP。
- **データ共有**：Clean Rooms は生データを相互に開示せずに共同分析する仕組み。

---

## 第 2 分野：セキュリティ、コンプライアンス、ガバナンス（25%）

### 2.1 アイデンティティセキュリティアーキテクチャの設計

**キーワード**：IAM Identity Center、SAML 2.0、OIDC、SCIM、Cognito、OAuth 2.0、EKS Pod Identity、IAM ロール、アクセス許可の境界、外部 ID、セッションポリシー、ABAC、IAM Access Analyzer、VPC エンドポイントポリシー、Verified Access、IAM Roles Anywhere

**要点**

- **従業員のアクセス**：IAM Identity Center を外部 IdP とフェデレーションし、SCIM でユーザー・グループを自動同期。許可セットをグループとアカウントに割り当てる。
- **アプリ利用者の認証**：Cognito ユーザープール（サインアップ・サインイン、トークン発行）と ID プール（AWS の一時認証情報の発行）。
- **最小権限の仕組み**
  - アクセス許可の境界：IAM エンティティが持てる最大権限。委任されたロール作成の上限設定に使う。
  - セッションポリシー：ロールを引き受けるときにセッションの権限をさらに絞る。
  - 外部 ID：第三者にロールを引き受けさせる際の「混乱した代理」問題の対策。
  - ABAC：タグに基づく権限で、リソースやチームが増えてもポリシーを増やさずに済む。
- **データ境界**：信頼できる ID、信頼できるリソース、想定されたネットワークだけを許可する考え方。SCP・RCP・VPC エンドポイントポリシー・リソースポリシーを組み合わせる。
- **外部アクセスの検証**：IAM Access Analyzer で組織外からアクセス可能なリソースを検出し、ポリシー適用前の検証も行う。
- **AWS 外のワークロード**：IAM Roles Anywhere で X.509 証明書を使い一時認証情報を取得し、長期アクセスキーをなくす。
- **Kubernetes**：EKS Pod Identity で Pod 単位に IAM ロールを割り当てる。

### 2.2 暗号化と鍵管理戦略の実装

**キーワード**：AWS KMS、カスタマーマネージドキー、自動ローテーション、TLS 1.3、ACM、AWS Private CA、CloudHSM、耐量子暗号

**要点**

- **KMS のキーの種類**：AWS マネージドキー（キーポリシーを変更できない）とカスタマーマネージドキー（キーポリシー、ローテーション、クロスアカウント利用を制御できる）。統制が必要な場合はカスタマーマネージドキー。
- **キーポリシー**：鍵の管理者と利用者を分離する。`kms:ViaService` で特定サービス経由の利用に限定、`kms:CallerAccount` などの条件も使える。
- **CloudHSM**：顧客専有のシングルテナント HSM。鍵とユーザーの管理は顧客のみ。専有 HSM を求める規制要件で選ぶ。
- **証明書**：公開向けは ACM のパブリック証明書、社内向けや相互 TLS のクライアント証明書は AWS Private CA。
- **耐量子暗号**：試験ガイドでは KMS の ML-DSA・ML-KEM が挙げられている。将来の量子計算機による解読リスクへの備えとして概要を押さえておく。

### 2.3 マルチアカウントのガバナンスとコンプライアンス

**キーワード**：Organizations、OU、Control Tower、Account Factory、CloudTrail 組織の証跡、Config アグリゲーター、GuardDuty、Security Lake、Security Hub、RAM、SCP、RCP、Inspector、Patch Manager

**要点**

- **ランディングゾーン**：Control Tower でログアーカイブアカウントと監査アカウントを含む環境を構築し、Account Factory でアカウントを払い出す。コントロール（予防・検出・プロアクティブ）を OU 単位で適用する。
- **SCP と RCP の違い**
  - SCP：組織内の**プリンシパル**が使える最大権限。リージョン制限（`aws:RequestedRegion`）、ルートユーザーの操作禁止、ログ設定の変更禁止などに使う。
  - RCP：組織内の**リソース**に対する最大権限。`aws:PrincipalOrgID` で組織外からのアクセスを一律に拒否するデータ境界に使う。
  - どちらも権限を付与はしない（上限を設けるだけ）。管理アカウントには適用されない。
- **ログとセキュリティの集約**：CloudTrail 組織の証跡、Config アグリゲーター、GuardDuty・Security Hub・Inspector の委任管理者、Security Lake（OCSF 形式でのセキュリティデータ集約）。AI モデルの呼び出しログも集中管理の対象。
- **リソース共有**：AWS RAM で Transit Gateway、サブネット、Resolver ルール、VPC Lattice のサービスネットワークなどを共有する。

### 2.4 コンプライアンス要件を満たすアーキテクチャの設計

**キーワード**：データ保護、データ主権、データ所在地、監査証跡、AWS Artifact、Audit Manager、脅威モデリング

**要点**

- **データ所在地**：SCP で承認リージョン外の操作を拒否し、クロスリージョンのバックアップやレプリケーションも制限する。暗号化は所在地の制御にはならない点に注意。
- **監査証跡**：CloudTrail（必要に応じてデータイベント）、ログファイルの整合性検証、S3 オブジェクトロックでの保護。
- **証拠の収集**：AWS Artifact で AWS 自体の SOC レポートや ISO 認証を入手し、AWS Audit Manager で自社環境の証拠を継続的に収集する（Audit Manager は 2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始不可）。
- **リスク評価**：脅威モデリングで脅威を洗い出し、緩和策をアーキテクチャに組み込む。

### 2.5 セキュリティと責任ある AI の統制の設計

**キーワード**：Amazon Bedrock ガードレール、Bedrock AgentCore Identity、Step Functions による人の承認

**要点**

- **Bedrock ガードレール**：コンテンツフィルター、拒否トピック、単語フィルター、機密情報（個人情報）のブロック・マスキング、コンテキストに基づくグラウンディングチェックなど。複数モデルに一貫して適用できる。
- **システムプロンプトだけに頼らない**：プロンプトでの指示は確実な統制ではない。ガードレールや権限による強制と組み合わせる。
- **エージェントのアクセス制御**：AgentCore Identity でエージェントが外部ツールを呼ぶ際の認証を管理し、認証情報をコードに埋め込まない。
- **人の承認（ヒューマンインザループ）**：Step Functions のタスクトークンによるコールバック（`.waitForTaskToken`）で承認を待ち、結果に応じて分岐する。

---

## 第 3 分野：コスト最適化アーキテクチャの設計（15%）

### 3.1 料金モデルに基づくアーキテクチャの設計

**キーワード**：オンデマンド、リザーブドインスタンス、Savings Plans、スポット、Graviton、Lambda、Step Functions 標準／Express、Compute Optimizer、Fargate Spot、Bedrock・SageMaker AI のコスト

**要点**

- **購入オプション**
  - Compute Savings Plans：EC2（ファミリー・リージョン・OS を問わない）、Fargate、Lambda に適用。柔軟性が最も高い。
  - EC2 Instance Savings Plans：特定リージョンのインスタンスファミリーに適用。割引率は高めだが柔軟性は低い。
  - リザーブドインスタンス：EC2 のほか RDS、ElastiCache、Redshift などにもある。
  - スポット／Fargate Spot：中断を許容できる処理で大幅割引。
- **適正化**：Compute Optimizer の推奨、Graviton への移行、スケジュールに基づくスケーリング。
- **生成 AI のコスト**：即時性が不要な処理はバッチ推論、継続的な一定量はプロビジョンドスループット、繰り返し使うプロンプトはキャッシュ、用途に見合う小さなモデルの選択。

### 3.2 データ転送とネットワークコストの最適化

**キーワード**：CloudFront、Origin Shield、VPC エンドポイント、NAT ゲートウェイ、AZ を意識した設計、リージョン間転送、S3 クロスリージョンレプリケーション、Transit Gateway・PrivateLink の料金、クロスリージョン推論

**要点**

- S3 と DynamoDB へのアクセスは**ゲートウェイ VPC エンドポイント**（追加料金なし）で NAT ゲートウェイのデータ処理料金を回避する。
- CloudFront でキャッシュヒット率を高め、Origin Shield でオリジンへのリクエストを集約する。
- AZ 間・リージョン間の通信には転送料金がかかる。同一 AZ 内で完結する配置（AZ アフィニティ）を検討する。
- Transit Gateway はアタッチメントの時間料金とデータ処理料金がかかる。大量通信の 2 VPC 間なら VPC ピアリングが安くなることもある。

### 3.3 コスト配分と可視化の設計

**キーワード**：タグ、Cost Explorer、コストと使用状況レポート（CUR）、タグポリシー、SCP、Config ルール、コストカテゴリ、分割コスト配分データ、Bedrock のトークン使用量、Budgets、Cost Anomaly Detection

**要点**

- **タグの標準化**：Organizations のタグポリシーでキーと値を統一し、ユーザー定義タグをコスト配分タグとして有効化する。SCP の `aws:RequestTag` 条件でタグなしの作成を拒否することもできる。
- **チャージバック／ショーバック**：コストカテゴリでタグやアカウントを事業単位にまとめる。共有の ECS/EKS クラスターは分割コスト配分データでタスクや Pod 単位に配分する。
- **監視**：AWS Budgets で予算超過を通知（アクションも設定可能）、Cost Anomaly Detection で機械学習による異常検知。

### 3.4 ストレージとデータベースのコスト最適化

**キーワード**：S3 Intelligent-Tiering、ライフサイクル、S3 Glacier、EFS ライフサイクル、gp3、Provisioned IOPS、DynamoDB のキャパシティモード、RDS リザーブド DB インスタンス、Aurora Serverless、Aurora I/O-Optimized、AWS Backup、Data Lifecycle Manager、ログ保持期間

**要点**

- **S3**：アクセスパターンが予測できないなら Intelligent-Tiering（取り出し料金なし、モニタリング料金あり）。予測できるならライフサイクルで低頻度アクセス・Glacier へ移行。
- **EBS**：gp3 はサイズと独立して IOPS とスループットを設定できる。gp2 で IOPS のために過大なサイズにしているなら gp3 へ変更。
- **DynamoDB**：予測できないトラフィックはオンデマンド、安定したトラフィックはプロビジョンド（Auto Scaling、リザーブドキャパシティ）。
- **Aurora**：I/O が多いワークロードは I/O-Optimized、変動が大きいワークロードは Aurora Serverless v2。
- **オブザーバビリティのコスト**：CloudWatch Logs の保持期間設定、不要なログのフィルタリング、メトリクスの集約。

---

## 第 4 分野：回復性、移行、事業継続（15%）

### 4.1 AWS のフレームワークを使った移行戦略の設計

**キーワード**：検出、ポートフォリオ評価、依存関係のマッピング、移行ウェーブ、リホスト（AWS Transform MGN）、AWS Transform、DMS、DataSync、リプラットフォーム、リファクタリング、ストラングラーフィグパターン、メインフレームのモダナイズ

**要点**

- **移行の流れ**：評価 → 移行準備（モビライズ）→ 移行とモダナイズ。検出ツールで構成・使用率・依存関係を収集し、依存関係のあるサーバーを同じウェーブにまとめる。
- **移行戦略（7R）**：リタイア、リテイン、リロケート、リホスト、リパーチェス、リプラットフォーム、リファクタリング。
- **リホスト**：試験ガイドでは AWS Transform MGN（旧 AWS Application Migration Service）が挙げられている。ブロックレベルの継続的な複製でカットオーバー時間を短くする。
- **データベース移行**：同種エンジンはネイティブツールや DMS、異種エンジンは DMS のスキーマ変換（または SCT）でスキーマ変換し、DMS のフルロード＋CDC で継続複製する。
- **リファクタリング**：ストラングラーフィグパターンで機能単位に新サービスへ切り替える。

### 4.2 災害対策アーキテクチャの設計

**キーワード**：RTO、RPO、Elastic Disaster Recovery、Resilience Hub、Systems Manager ランブック、Route 53 ヘルスチェック、Global Accelerator、Application Recovery Controller、EKS・ECS のマルチクラスター

**要点**

| DR 戦略 | 平常時の DR サイト | RTO/RPO の目安 | コスト |
|---|---|---|---|
| バックアップ／リストア | バックアップのみ | 時間単位 | 最小 |
| パイロットライト | データの複製＋最小限のコア | 数十分〜時間 | 小 |
| ウォームスタンバイ | 縮小版の環境が常時稼働 | 分単位 | 中 |
| マルチサイト（アクティブ/アクティブ） | 本番と同等が稼働 | ほぼゼロ | 大 |

- **Elastic Disaster Recovery（DRS）**：オンプレミスや他クラウドのサーバーを AWS の低コストなステージング領域へ継続複製し、障害時に復旧インスタンスを起動する。
- **フェイルオーバーの確実性**：Application Recovery Controller のルーティングコントロールはデータプレーンで切り替えられ、障害中リージョンのコントロールプレーンに依存しない。
- **DR の評価とテスト**：Resilience Hub でアプリケーションの RTO/RPO 目標に対する評価を行い、定期的な DR 訓練で手順を検証する。

### 4.3 事業継続とレジリエンス要件を満たす設計

**キーワード**：AWS Backup（組織のバックアップポリシー、クロスアカウント）、Fault Injection Service、S3 オブジェクトロック、EBS スナップショットロック、Backup Vault Lock、カオスエンジニアリング

**要点**

- **ランサムウェア・誤削除対策**
  - S3 オブジェクトロック：ガバナンスモード（特別な権限で解除可能）とコンプライアンスモード（ルートユーザーも含め誰も削除・短縮できない）。
  - Backup Vault Lock：ガバナンスモードとコンプライアンスモード。コンプライアンスモードは猶予期間後に解除不可。
  - バックアップを別アカウントのボールトにコピーして、本番アカウント侵害の影響を切り離す。
- **カオスエンジニアリング**：FIS の実験テンプレートで対象と障害を定義し、CloudWatch アラームを停止条件にする。定常状態の仮説を立ててから実験する。
- **自己修復**：Auto Scaling のヘルスチェックによる置換、マルチ AZ 配置、ECS のタスク置換。

---

## 第 5 分野：運用上の優秀性と自動化（20%）

### 5.1 Infrastructure as Code の設計

**キーワード**：CloudFormation、AWS CDK、CloudFormation フック、CDK アスペクト、Config ルール、SCP、Secrets Manager、Parameter Store、StackSets

**要点**

- **CloudFormation と CDK**：CDK はプログラミング言語でインフラを定義し、CloudFormation テンプレートに合成してデプロイする。アスペクトでコンストラクトツリー全体にチェックや変更を適用できる。
- **ポリシーアズコード**：デプロイ前の予防は CloudFormation フック（テンプレートを変えずに組織的に適用）、デプロイ後の検出は Config ルール、権限の上限は SCP。
- **シークレット**：自動ローテーションが必要なら Secrets Manager。単純な設定値や低コストなパラメータは Parameter Store（SecureString で暗号化も可能）。
- **マルチアカウント展開**：StackSets のサービスマネージド型アクセス許可＋自動デプロイで、OU に追加されたアカウントにも自動展開。

### 5.2 CI/CD と DevSecOps パイプラインの設計

**キーワード**：CodePipeline、CodeBuild、CodeDeploy、Inspector、ECR イメージスキャン、クロスアカウントパイプライン、成果物の昇格、Bedrock の評価、Blue/Green、カナリア、ローリング

**要点**

- **クロスアカウントパイプライン**：ツールアカウントで一度だけビルドし、成果物バケットと KMS キーのポリシーで各環境のアカウントからのアクセスを許可、各環境のデプロイ用ロールを引き受けてデプロイする。同一成果物を昇格させる。
- **セキュリティスキャン**：ECR の拡張スキャン（Inspector 連携）は OS と言語パッケージを継続的にスキャンする。結果に応じてパイプラインを止める。
- **デプロイ戦略**：Blue/Green（即時切り戻し）、カナリア／リニア（段階的移行）、ローリング（順次置換）。CodeDeploy では CloudWatch アラームによる自動ロールバックを設定できる。
- **生成 AI アプリの評価**：Bedrock の評価機能でモデルや RAG の品質をリリース前に評価する。

### 5.3 オブザーバビリティとモニタリングの設計

**キーワード**：CloudWatch、X-Ray、AWS Distro for OpenTelemetry、Container Insights、CloudWatch Logs サブスクリプション、CloudWatch アラーム、SNS、Systems Manager、AI/ML のモニタリング、CloudWatch Synthetics、CloudWatch RUM、Application Signals、SLO

**要点**

- **3 本柱**：メトリクス（CloudWatch）、ログ（CloudWatch Logs）、トレース（X-Ray、ADOT による計装）。
- **ログの集約**：サブスクリプションフィルターでクロスアカウントの送信先経由で中央アカウントの Data Firehose へ送り、S3 に保存する。
- **ユーザー体験の監視**：Synthetics（定期実行のスクリプトで能動的に監視）と RUM（実際の利用者のブラウザから収集）。
- **SLO**：Application Signals でサービスの SLO を定義し、可用性やレイテンシーの指標を追跡する。
- **AI の監視**：推論レイテンシー、エージェントのパフォーマンス、モデルのドリフトなども監視対象。

### 5.4 運用自動化と回復性のあるシステムの設計

**キーワード**：CloudWatch アラーム、EventBridge、Systems Manager、Service Quotas、サーキットブレーカー、レート制限、バルクヘッド、指数バックオフ、ターゲット追跡、予測スケーリング、Auto Scaling ヘルスチェック、Lambda のリトライ、ランブック

**要点**

- **スケーリング**：周期的な負荷は予測スケーリングで事前に容量を確保し、ターゲット追跡で想定外の変動に対応する。
- **安全な自動修復**：サーキットブレーカー、レート制限、バルクヘッド（障害の隔離）、ジッター付き指数バックオフで、リトライの集中による障害の拡大を防ぐ。
- **パッチ適用**：Patch Manager をメンテナンスウィンドウで実行し、同時実行数とエラーしきい値で影響範囲を制御する。
- **イベント駆動の運用**：EventBridge で状態変化を検知し、Systems Manager Automation のランブックで修復する。
- **クォータ管理**：Service Quotas でクォータを監視し、上限到達前に引き上げを申請する。

---

## よくあるひっかけと見分け方

| 誤りやすい選択 | なぜ不適切か | 正しい方向 |
|---|---|---|
| Config ルールで検出して通知する | 事後検知で予防にならない | SCP・RCP・フック |
| SCP で組織外からのアクセスを拒否する | SCP は組織内プリンシパルの制御 | RCP（`aws:PrincipalOrgID`） |
| AWS マネージドキーでクロスアカウント制御 | キーポリシーを変更できない | カスタマーマネージドキー |
| Route 53 で即時フェイルオーバー | DNS キャッシュに左右される | Global Accelerator、ARC |
| VPC ピアリングで CIDR 重複の VPC を接続 | CIDR 重複は不可 | PrivateLink、VPC Lattice |
| NAT 経由で S3 に大量書き込み | データ処理料金が高い | ゲートウェイエンドポイント |
| オブジェクトロックのガバナンスモードで規制対応 | 特別な権限で解除できる | コンプライアンスモード |
| システムプロンプトだけで生成 AI を統制 | 確実な強制にならない | Bedrock ガードレール |
| 環境ごとにソースから再ビルド | 成果物の同一性が保証されない | 一度ビルドして昇格 |
| 即時の無制限リトライ | 障害を増幅する | 指数バックオフ＋サーキットブレーカー |

---

## 参考資料

**試験関連**
- 認定ページ：https://aws.amazon.com/certification/certified-solutions-architect-professional/
- 試験ガイド（SAP-C03）：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html
- 出題範囲のサービス：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html
- SAP-C02 と SAP-C03 の比較：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html

**分野ごとの試験ガイド**
- 第 1 分野：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html
- 第 2 分野：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html
- 第 3 分野：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html
- 第 4 分野：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html
- 第 5 分野：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html

<button id="scroll-top-btn" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="ページトップに戻る" title="ページトップに戻る" style="position:fixed;bottom:24px;right:24px;width:44px;height:44px;border-radius:50%;background:#1f4e79;color:#fff;border:none;cursor:pointer;font-size:1.1rem;line-height:1;opacity:0;visibility:hidden;transition:opacity 0.25s,visibility 0.25s;z-index:900;box-shadow:0 2px 8px rgba(0,0,0,0.2);">↑</button>

<script>
(function(){
  var btn = document.getElementById('scroll-top-btn');
  window.addEventListener('scroll', function(){
    if (window.scrollY > 300) { btn.style.opacity = '1'; btn.style.visibility = 'visible'; }
    else { btn.style.opacity = '0'; btn.style.visibility = 'hidden'; }
  }, { passive: true });
})();
</script>
