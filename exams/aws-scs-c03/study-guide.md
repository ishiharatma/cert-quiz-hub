---
layout: default
title: AWS Certified Security - Specialty (SCS-C03) 学習ガイド
---

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#7a1428'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# AWS Certified Security - Specialty (SCS-C03) 学習ガイド

> 本ドキュメントは、AWS 公式の試験ガイド「AWS Certified Security - Specialty (SCS-C03)」と、各サービスの AWS 公式ドキュメント（IAM、AWS KMS、Amazon GuardDuty、AWS Security Hub、AWS Organizations など）をもとに、学習用にまとめた非公式資料です。記載の誤りが含まれる可能性があるため、最新・正確な情報は必ず公式サイトをご確認ください。

## 目次

- [試験概要](#試験概要)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 8 か条](#この試験の解き方判断原則-8-か条)
- [第 1 分野：検出（16%）](#第-1-分野検出16)
- [第 2 分野：インシデント対応（14%）](#第-2-分野インシデント対応14)
- [第 3 分野：インフラストラクチャのセキュリティ（18%）](#第-3-分野インフラストラクチャのセキュリティ18)
- [第 4 分野：アイデンティティとアクセス管理（20%）](#第-4-分野アイデンティティとアクセス管理20)
- [第 5 分野：データ保護（18%）](#第-5-分野データ保護18)
- [第 6 分野：セキュリティの基盤とガバナンス（14%）](#第-6-分野セキュリティの基盤とガバナンス14)
- [よく出るサービスの使い分け早見表](#よく出るサービスの使い分け早見表)
- [参考資料](#参考資料)

---

## 試験概要

| 項目 | 内容 |
|---|---|
| 試験名 | AWS Certified Security - Specialty (SCS-C03) |
| 区分 | Specialty（専門知識） |
| 問題数 | 65 問（採点対象 50 問＋採点対象外 15 問。採点対象外の問題は識別できない） |
| 出題形式 | 択一選択、複数選択、並べ替え、内容一致（マッチング） |
| 合格ライン | 750 点（100〜1,000 点のスケールスコア） |
| 採点方式 | 補整型（分野ごとの合格基準はなく、試験全体で合否を判定） |
| 未回答 | 不正解として扱われる（推測による減点はない） |

試験時間・受験料・受験言語は変更されることがあるため、受験前に AWS 認定の公式ページで確認してください。

想定受験者は、AWS 上のワークロードのセキュリティを設計・実装・運用する経験を持つ人です。SCS-C02 と比べると、分野構成が「検出」「インシデント対応」「インフラストラクチャのセキュリティ」「アイデンティティとアクセス管理」「データ保護」「セキュリティの基盤とガバナンス」の 6 分野に整理されています（差分は公式の付録「Comparison of SCS-C02 and SCS-C03」を参照）。

---

## 出題範囲と配点

| 分野 | 名称 | 配点 | タスク |
|---|---|---|---|
| 第 1 分野 | 検出 | 16% | 1.1 監視とアラートの設計と実装／1.2 ログ記録ソリューションの設計と実装／1.3 監視・ログ記録・アラートのトラブルシューティング |
| 第 2 分野 | インシデント対応 | 14% | 2.1 インシデント対応計画の設計とテスト／2.2 セキュリティイベントへの対応 |
| 第 3 分野 | インフラストラクチャのセキュリティ | 18% | 3.1 ネットワークエッジサービスのセキュリティ制御／3.2 コンピューティングワークロードのセキュリティ制御／3.3 ネットワークセキュリティ制御の設計とトラブルシューティング |
| 第 4 分野 | アイデンティティとアクセス管理 | **20%** | 4.1 認証戦略の設計・実装・トラブルシューティング／4.2 認可戦略の設計・実装・トラブルシューティング |
| 第 5 分野 | データ保護 | 18% | 5.1 転送中データの保護／5.2 保管中データの保護／5.3 機密データ・認証情報・シークレット・鍵の保護 |
| 第 6 分野 | セキュリティの基盤とガバナンス | 14% | 6.1 AWS アカウントの一元的なデプロイと管理／6.2 安全で一貫したデプロイ戦略／6.3 AWS リソースのコンプライアンス評価 |

最も配点が高いのは第 4 分野（IAM）です。ただし IAM のポリシー評価や KMS のキーポリシーは、検出・インシデント対応・データ保護の問題にも横断的に登場するため、実質的な比重はさらに大きいと考えてください。

本サイトの想定問題集（60 問）は、この配点に比例して「検出 10 問／インシデント対応 8 問／インフラ 11 問／IAM 12 問／データ保護 11 問／ガバナンス 8 問」で構成しています。

---

## この試験の「解き方」：判断原則 8 か条

シナリオ問題で迷ったら、次の観点で選択肢を比較してください。

1. **長期認証情報より一時認証情報**：アクセスキーの埋め込み・配布・共有を含む選択肢はまず疑う。IAM ロール、IAM Identity Center、Cognito ID プール、IAM Roles Anywhere を優先する。
2. **手作業より自動化**：「担当者が毎週確認」「手動でコピー」は不正解になりやすい。EventBridge＋Lambda／Systems Manager Automation による自動対応が基本形。
3. **個別設定より組織単位の一元管理**：委任管理者、SCP、StackSets、Firewall Manager、Control Tower など「新規アカウントにも自動適用」される仕組みを選ぶ。
4. **検出（Detective control）と予防（Preventive control）を区別する**：AWS Config ルールや Security Hub は「検出」、SCP・IAM・パイプラインでの事前チェックは「予防」。設問が「防ぎたい」か「把握したい」かを読む。
5. **明示的な拒否は常に勝つ**：IAM のポリシー評価は「明示的な拒否 → 許可 → 暗黙の拒否」。どのポリシーに書かれた拒否でも優先される。
6. **証拠保全を優先する**：侵害されたリソースはいきなり終了・再起動しない。スナップショット取得と隔離が先。
7. **サービスの守備範囲を正確に**：GuardDuty（脅威検知）、Inspector（脆弱性）、Macie（機密データ）、Detective（調査）、Config（設定評価）、Security Hub（集約・CSPM）。名前の似た誤答が多い。
8. **管理アカウントは使わない**：SCP は管理アカウントに効かない。セキュリティサービスは委任管理者アカウントで運用する。

---

## 第 1 分野：検出（16%）

### 1.1 監視とアラートの設計と実装

**キーワード**：Amazon GuardDuty、AWS Security Hub、Amazon EventBridge、Amazon CloudWatch（メトリクスフィルター、アラーム）、IAM Access Analyzer、Amazon Inspector、Amazon Macie、委任管理者

**要点**

- **GuardDuty**：CloudTrail 管理イベント、VPC フローログ、DNS ログなどを基盤データソースとして分析し、脅威を検出する。S3 保護、EKS 保護、ランタイムモニタリング、マルウェア保護、RDS 保護などの保護プランを追加できる。
  - Organizations と統合し、**委任管理者アカウント**から全メンバーを管理。新規アカウントの**自動有効化**を設定できる。
  - リージョン単位のサービスなので、使用するリージョンごとに有効化が必要。
- **Security Hub CSPM（旧 AWS Security Hub）**：各サービスの結果を ASFF 形式で集約し、セキュリティ標準（AWS Foundational Security Best Practices、CIS など）に対するチェックを行う。2025 年 12 月に GA した新しい AWS Security Hub は別製品。
  - **クロスリージョン集約**で集約リージョンに結果をまとめられる。
  - 自動化ルールで結果の重要度変更や抑制を自動化できる。
- **EventBridge**：GuardDuty、Security Hub、CloudTrail 経由の API イベントなどを受けて、SNS・Lambda・Systems Manager Automation などに連携する。リアルタイム通知・自動対応の中心。
- **CloudWatch Logs メトリクスフィルター＋アラーム**：CloudTrail を CloudWatch Logs に送り、特定パターン（例：認可失敗、セキュリティグループの変更）をメトリクス化してアラームを出す古典的な手法。
- **IAM Access Analyzer**：
  - 外部アクセス分析：リソースベースのポリシーを分析し、信頼ゾーン外からアクセス可能なリソースを報告。
  - 未使用アクセス分析：未使用のロール、アクセスキー、権限を検出。
  - ポリシー生成・ポリシー検証（カスタムポリシーチェック）。

**ひっかけ**

- 「ルートユーザーのサインインを即時通知」→ 認証情報レポートや Trusted Advisor ではなく、**CloudTrail の ConsoleLogin イベント＋EventBridge＋SNS**。
- 「外部公開されたリソースを見つける」→ Macie（機密データ）や Inspector（脆弱性）ではなく **Access Analyzer**。

### 1.2 ログ記録ソリューションの設計と実装

**キーワード**：AWS CloudTrail（証跡、組織の証跡、データイベント、Insights、CloudTrail Lake）、VPC フローログ、Route 53 Resolver クエリログ、ELB アクセスログ、S3 サーバーアクセスログ、CloudWatch Logs、Amazon Security Lake、Amazon Athena、Amazon OpenSearch Service

**要点**

- **CloudTrail**
  - 既定で記録されるのは**管理イベント**。S3 のオブジェクト操作（GetObject など）や Lambda の Invoke などは**データイベント**として明示的に有効化する。
  - **組織の証跡**を管理アカウント（または委任管理者）で作成すると全メンバーアカウントのログを集約できる。ログはログアーカイブ用アカウントの S3 に置くのが定石。
  - **ログファイルの整合性検証**：ダイジェストファイルにより、配信後の変更・削除を検証できる。
  - **CloudTrail Insights**：API の呼び出し量やエラー率の異常を検知する（ファイル改ざん検知ではない）。
  - **CloudTrail Lake**：イベントを保管し SQL でクエリできるマネージドなデータストア（2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始不可）。
- **VPC フローログ**：ENI 単位の IP トラフィックのメタデータ（送信元・宛先・ポート・ACCEPT/REJECT）。パケットの中身は記録しない。中身が必要なら **Traffic Mirroring**。
- **Route 53 Resolver クエリログ**：VPC 内からの DNS クエリを記録。
- **Amazon Security Lake**：AWS のログとセキュリティ結果を **OCSF** 形式に正規化し、自社アカウントの S3 に集約。Athena などで横断分析。
- **ログの保護**：ログ用 S3 バケットはアクセスを最小化し、S3 Object Lock、バージョニング、KMS 暗号化、MFA Delete などを組み合わせる。

**ひっかけ**

- 「S3 のオブジェクトへのアクセスを CloudTrail で追えない」→ データイベントが無効。
- 「通信が拒否されているか知りたい」→ CloudTrail ではなく VPC フローログ。

### 1.3 監視・ログ記録・アラートのトラブルシューティング

**典型的な原因と確認ポイント**

| 症状 | 確認ポイント |
|---|---|
| CloudTrail が S3 に配信しない | バケットポリシーで `cloudtrail.amazonaws.com` に書き込みを許可しているか。KMS 暗号化時はキーポリシーで CloudTrail に許可しているか |
| CloudTrail が CloudWatch Logs に配信しない | 証跡に設定した IAM ロールの権限（こちらは IAM ロールを使う） |
| EventBridge から暗号化 SNS へ届かない | KMS キーポリシーで `events.amazonaws.com` に `kms:GenerateDataKey`／`kms:Decrypt` を許可しているか（AWS 管理キーは不可） |
| GuardDuty の結果が一部のアカウント・リージョンで出ない | リージョンごとの有効化、メンバーの関連付け、自動有効化設定 |
| Security Hub CSPM のコントロールが「データなし」 | AWS Config の記録が有効か（多くのコントロールは Config に依存） |
| CloudWatch アラームが鳴らない | メトリクスフィルターのパターン、ロググループ、アラームのしきい値と欠落データの扱い |

---

## 第 2 分野：インシデント対応（14%）

### 2.1 インシデント対応計画の設計とテスト

**キーワード**：AWS セキュリティインシデント対応ガイド、ランブック／プレイブック、AWS Systems Manager（Automation、Incident Manager）、EventBridge、Step Functions、ゲームデー、フォレンジック用アカウント、AWS Security Incident Response

**要点**

- インシデント対応のライフサイクル（準備 → 検知と分析 → 封じ込め・根絶・復旧 → 事後対応）を意識する。
- **準備が最重要**：
  - 調査用 IAM ロールを全アカウントへ**事前展開**（StackSets など）し、演習で動作確認しておく。
  - フォレンジック専用アカウント、隔離用セキュリティグループ、分析用 AMI やツールを事前に用意する。
  - ログ（CloudTrail、フローログなど）が必要な期間保持されていることを確認する。
- **自動化**：EventBridge で GuardDuty／Security Hub の結果を受け、Lambda、Step Functions、Systems Manager Automation で隔離・タグ付け・スナップショット取得などを実行する。
- **テスト**：机上演習やシミュレーションで計画と自動化を定期的に検証する。

### 2.2 セキュリティイベントへの対応

**典型的な対応手順**

| 事象 | 対応の基本 |
|---|---|
| EC2 の侵害 | 終了しない。EBS スナップショット取得、必要ならメモリ取得、隔離用セキュリティグループに変更、終了保護、Auto Scaling グループからのデタッチ、ELB からの登録解除 |
| アクセスキーの漏えい | キーを無効化（その後削除）、CloudTrail でそのキー ID の操作を調査、不正に作成されたリソースや IAM エンティティを確認 |
| ロールの一時認証情報の漏えい | IAM の「アクティブなセッションの取り消し」（`aws:TokenIssueTime` で古いトークンを拒否するポリシーが追加される）、原因となったインスタンスや設定の是正 |
| S3 の意図しない公開 | ブロックパブリックアクセスの有効化、バケットポリシーの修正、アクセスログ・CloudTrail データイベントで影響範囲を調査 |

**調査のツール**

- **Amazon Detective**：CloudTrail、VPC フローログ、GuardDuty の結果などから行動グラフを作り、エンティティの関係と挙動を時系列で可視化する。
- **CloudTrail Lake／Athena**：API 操作の詳細調査（CloudTrail Lake は 2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始不可）。
- **EBS スナップショットの共有**：AWS 管理キー（aws/ebs）で暗号化されたスナップショットは共有できない。カスタマー管理キーで再暗号化したコピーを作り、キーの使用も許可して共有する。

**ひっかけ**

- 「信頼ポリシーを変えれば発行済みの認証情報も無効になる」→ ならない。新規の引き受けを止めるだけ。
- 「最大セッション時間を短くする」→ 発行済みのセッションには影響しない。

---

## 第 3 分野：インフラストラクチャのセキュリティ（18%）

### 3.1 ネットワークエッジサービスのセキュリティ制御

**キーワード**：AWS WAF、AWS Shield Standard／Advanced、Amazon CloudFront（OAC、署名付き URL／Cookie、地理的制限、フィールドレベル暗号化）、Amazon Route 53、AWS Firewall Manager

**要点**

- **AWS WAF**：CloudFront、ALB、API Gateway、AppSync、Cognito ユーザープールなどに Web ACL を関連付け、HTTP リクエストを検査する。
  - マネージドルールグループ（SQL インジェクション、既知の不正入力、IP 評価リストなど）、レートベースルール、地理的一致、Bot Control。
- **AWS Shield**
  - Standard：全利用者に自動適用。主にネットワーク層・トランスポート層の一般的な DDoS を緩和。
  - Advanced：有料。保護対象リソースを登録し、高度な検知と緩和、**Shield Response Team（SRT）**の支援、DDoS に起因するスケーリング費用の保護などを受けられる。
- **CloudFront と S3**：**オリジンアクセスコントロール（OAC）**＋バケットポリシーで、CloudFront 経由以外の S3 アクセスを拒否する（従来の OAI より OAC が推奨）。
- **CloudFront と ALB**：カスタムヘッダーの検証や、CloudFront のマネージドプレフィックスリストをセキュリティグループで許可して、ALB への直接アクセスを防ぐ。

### 3.2 コンピューティングワークロードのセキュリティ制御

**キーワード**：AWS Systems Manager（Session Manager、Patch Manager、Inventory）、Amazon Inspector、EC2 Image Builder、IMDSv2、インスタンスプロファイル、ECS タスクロール、Lambda 実行ロール、GuardDuty ランタイムモニタリング

**要点**

- **踏み台を廃止**：Session Manager でインバウンドポートを開けずにシェルアクセス。操作ログを S3／CloudWatch Logs に記録できる。
- **パッチ管理**：Patch Manager のパッチベースラインとメンテナンスウィンドウで自動化。
- **脆弱性管理**：Inspector が EC2、ECR のコンテナイメージ、Lambda 関数を継続的にスキャン。Inspector は検出のみで、修正は Patch Manager などで行う。
- **IMDSv2**：セッショントークン方式で SSRF による認証情報窃取を緩和。`HttpTokens=required` で強制。セキュリティグループではメタデータへの通信は制御できない。
- **ECS の 2 つのロール**：
  - タスクロール：コンテナ内のアプリケーションが AWS API を呼ぶ権限。
  - タスク実行ロール：イメージ取得、ログ送信、シークレット取得など ECS エージェントが使う権限。
- **ゴールデンイメージ**：EC2 Image Builder で強化済み AMI を自動作成し、組織内に配布する。

### 3.3 ネットワークセキュリティ制御の設計とトラブルシューティング

**キーワード**：セキュリティグループ、ネットワーク ACL、VPC エンドポイント（ゲートウェイ型／インターフェイス型）、エンドポイントポリシー、AWS PrivateLink、AWS Network Firewall、Route 53 Resolver DNS Firewall、Transit Gateway、AWS Firewall Manager、VPC Reachability Analyzer、Network Access Analyzer

**セキュリティグループとネットワーク ACL**

| 項目 | セキュリティグループ | ネットワーク ACL |
|---|---|---|
| 適用単位 | ENI（インスタンスなど） | サブネット |
| 状態 | ステートフル（戻り通信は自動許可） | ステートレス（戻り通信も明示的に許可） |
| ルール | 許可のみ | 許可と拒否。番号順に評価 |
| 典型的なハマりどころ | 参照するセキュリティグループの指定ミス | **エフェメラルポート**（応答の宛先ポート）を許可し忘れる |

**要点**

- **VPC エンドポイント**：S3 と DynamoDB はゲートウェイ型（ルートテーブルに関連付け）。その他多くのサービスはインターフェイス型（ENI とプライベート IP、セキュリティグループで制御）。エンドポイントポリシーで操作やリソースを制限できる。
- **S3 側での制限**：バケットポリシーの `aws:SourceVpce`／`aws:SourceVpc` 条件で特定のエンドポイント経由に限定。
- **Network Firewall**：ステートフル／ステートレスのルール、ドメインリスト、Suricata 互換ルール。Transit Gateway と検査用 VPC で集中型の検査が可能。
- **DNS Firewall**：VPC からの DNS クエリを、ドメインリストに基づいてブロック・許可する。
- **Firewall Manager**：WAF、Shield Advanced、セキュリティグループ、Network Firewall、DNS Firewall などのポリシーを組織全体に一元適用。
- **Reachability Analyzer**：2 点間の到達性を設定から分析し、通信できない原因の構成要素を特定する。

---

## 第 4 分野：アイデンティティとアクセス管理（20%）

### 4.1 認証戦略の設計・実装・トラブルシューティング

**キーワード**：IAM Identity Center（許可セット、外部 IdP、SCIM）、SAML 2.0／OIDC フェデレーション、Amazon Cognito（ユーザープール、ID プール）、IAM Roles Anywhere、AWS STS、MFA、ルートユーザーの保護

**使い分け**

| 利用者 | 推奨する認証方式 |
|---|---|
| 従業員（複数アカウント） | IAM Identity Center（外部 IdP と SAML／SCIM で連携） |
| アプリのエンドユーザー | Cognito ユーザープールで認証、ID プールで一時認証情報 |
| AWS 上のワークロード | IAM ロール（インスタンスプロファイル、タスクロール、実行ロール） |
| AWS 外のワークロード | IAM Roles Anywhere（X.509 証明書） |
| CI/CD（GitHub Actions など） | OIDC フェデレーションで IAM ロールを引き受ける |

**要点**

- ルートユーザーは MFA を設定し、アクセスキーを作らない。日常業務に使わない。
- MFA の強制：`aws:MultiFactorAuthPresent` 条件キー。
- STS の `AssumeRole` で得た一時認証情報は有効期限まで使える。失効させるには「アクティブなセッションの取り消し」。
- トラブルシューティング：信頼ポリシーの Principal、`sts:AssumeRole` の許可、外部 ID、SAML アサーションの属性（ロール ARN とプロバイダー ARN）を確認。

### 4.2 認可戦略の設計・実装・トラブルシューティング

**キーワード**：アイデンティティベースポリシー、リソースベースポリシー、SCP、RCP（リソースコントロールポリシー）、アクセス許可の境界、セッションポリシー、ABAC、条件キー、IAM Access Analyzer、IAM ポリシーシミュレーター

**ポリシー評価の基本**

1. 明示的な拒否があれば、どこに書かれていても拒否。
2. SCP／RCP、アクセス許可の境界、セッションポリシーは**上限（ガードレール）**であり、それ自体は権限を付与しない。
3. 同一アカウント内では、アイデンティティベースポリシーとリソースベースポリシーのどちらかで許可されれば許可（明示的な拒否がない場合）。
4. クロスアカウントでは、**両側**（呼び出し側の IAM ポリシーと、リソース側のリソースベースポリシー）で許可が必要。

**よく出る条件キー**

| 条件キー | 用途 |
|---|---|
| `aws:PrincipalOrgID` | 自組織のプリンシパルに限定 |
| `aws:RequestedRegion` | 操作対象リージョンを制限（SCP でよく使う） |
| `aws:SecureTransport` | TLS 通信の強制 |
| `aws:SourceVpce`／`aws:SourceVpc` | 特定の VPC エンドポイント／VPC 経由に限定 |
| `aws:PrincipalTag`／`aws:ResourceTag` | ABAC（タグ一致による制御） |
| `aws:MultiFactorAuthPresent` | MFA の要求 |
| `sts:ExternalId` | 第三者による「混乱した代理」問題の防止 |
| `iam:PermissionsBoundary` | ロール作成時に特定の境界の設定を必須化 |
| `aws:SourceArn`／`aws:SourceAccount` | サービスプリンシパル経由の呼び出し元を限定（混乱した代理の防止） |

**要点**

- **SCP は管理アカウントには適用されない**。メンバーアカウントではルートユーザーにも適用される。
- **アクセス許可の境界**：開発者にロール作成を委任しつつ権限昇格を防ぐ定番パターン。
- **ABAC**：プロジェクトやチームが増えてもポリシー変更が不要。
- **最小権限化**：Access Analyzer の未使用アクセス分析、CloudTrail の履歴に基づくポリシー生成、IAM の「最終アクセス時刻」情報。

---

## 第 5 分野：データ保護（18%）

### 5.1 転送中データの保護

**キーワード**：TLS、AWS Certificate Manager（ACM）、AWS Private CA、ELB のセキュリティポリシー、`aws:SecureTransport`、AWS Site-to-Site VPN、AWS Direct Connect（MACsec）、AWS Client VPN

**要点**

- **ACM のパブリック証明書**は DNS 検証の CNAME が維持されていれば自動更新され、統合サービスに反映される。**インポートした証明書は自動更新されない**。
- ACM 証明書は ELB、CloudFront、API Gateway などの統合サービスで使う（CloudFront 用は米国東部（バージニア北部）リージョンで発行）。
- 内部向けの証明書は **AWS Private CA**。
- S3 などへの TLS 強制はバケットポリシーで `aws:SecureTransport` が false の要求を拒否。
- **Direct Connect は既定で暗号化されない**。暗号化が必要なら Direct Connect 上の Site-to-Site VPN（IPsec）や MACsec（対応する接続）を使う。

### 5.2 保管中データの保護

**キーワード**：AWS KMS（カスタマー管理キー、AWS 管理キー、キーポリシー、グラント、エンベロープ暗号化、マルチリージョンキー）、S3 の暗号化（SSE-S3、SSE-KMS、DSSE-KMS、SSE-C）、S3 バケットキー、S3 Object Lock、EBS のデフォルト暗号化、RDS の暗号化、AWS Backup Vault Lock

**KMS の要点**

- **キーポリシーが一次的なアクセス制御**。キーポリシーで許可されていなければ、IAM ポリシーだけでは使えない（キーポリシーで IAM ポリシーの利用を許可している場合を除く）。
- **クロスアカウント利用**：キー所有側のキーポリシーと、利用側の IAM ポリシーの**両方**で許可。
- **AWS 管理キー**（aws/s3、aws/ebs など）はキーポリシーを編集できず、クロスアカウント共有に使えない。
- **キーの削除**は 7〜30 日の待機期間を経て実行される。待機期間中は取り消せる（取り消し後は無効状態なので有効化が必要）。削除後は復元できない。迷ったら削除ではなく無効化。
- 自動キーローテーションはカスタマー管理キーで有効化でき、古いキー素材も保持されるため既存データの復号に影響しない。

**サービス別の要点**

| サービス | ポイント |
|---|---|
| S3 | 新規オブジェクトは既定で SSE-S3 により暗号化される。SSE-KMS で監査とアクセス制御を強化。S3 バケットキーで KMS 呼び出しのコストを削減 |
| S3 Object Lock | コンプライアンスモードはルートユーザーでも保持期間中に削除・上書き不可。ガバナンスモードは特別な権限で解除可能 |
| EBS | リージョン単位のデフォルト暗号化。既存の未暗号化ボリュームはスナップショットを暗号化コピーして作り直す |
| RDS | 作成後に暗号化を有効化できない。スナップショットを暗号化コピーして復元。未暗号化 DB から暗号化リードレプリカは作れない |

### 5.3 機密データ・認証情報・シークレット・鍵の保護

**キーワード**：AWS Secrets Manager（ローテーション）、Systems Manager Parameter Store（SecureString）、Amazon Macie、AWS CloudHSM、KMS カスタムキーストア、インポートしたキー素材

**要点**

- **Secrets Manager**：シークレットの暗号化保存とローテーション（RDS などはマネージドローテーションや Lambda によるローテーション）。リソースベースポリシーでクロスアカウント共有も可能。
- **Parameter Store**：設定値と SecureString。ローテーション機能は Secrets Manager の役割。
- **Macie**：S3 内の個人情報・財務情報などを検出。自動化された機密データ検出、カスタムデータ識別子、許可リスト。
- **CloudHSM**：利用者専用のシングルテナント HSM。鍵と HSM ユーザーを利用者が管理。KMS のカスタムキーストアとして使うこともできる。
- **インポートしたキー素材（BYOK）**：鍵素材を自社で生成して KMS にインポート。有効期限の設定や即時削除が可能だが、耐久性の管理は利用者の責任になる。

**ひっかけ**

- 「環境変数にアクセスキー」「AMI に認証情報を埋め込む」は常に不正解。
- 「Inspector で個人情報を検出」→ Macie の役割。

---

## 第 6 分野：セキュリティの基盤とガバナンス（14%）

### 6.1 AWS アカウントの一元的なデプロイと管理

**キーワード**：AWS Organizations（OU、SCP、RCP、委任管理者、タグポリシー）、AWS Control Tower（ランディングゾーン、コントロール、Account Factory）、マルチアカウント戦略（ログアーカイブ、セキュリティツール）

**要点**

- **Control Tower**：ランディングゾーンとして、ログアーカイブ用と監査用の共有アカウント、組織の証跡、Config などを構成し、予防的（SCP など）・検出的（Config ルール）・プロアクティブ（CloudFormation フック）なコントロールを OU 単位で適用。
- **OU 設計**：Security、Infrastructure、Workloads（Prod／Non-Prod）、Sandbox などに分け、OU ごとに SCP を適用する。
- **管理アカウントの最小利用**：ワークロードを置かない。セキュリティサービスは委任管理者（セキュリティツール用アカウント）で運用。

### 6.2 安全で一貫したデプロイ戦略

**キーワード**：AWS CloudFormation（StackSets、フック、ドリフト検出）、AWS CloudFormation Guard、AWS Service Catalog、EC2 Image Builder、AWS CDK、CI/CD パイプライン、タグ付け戦略

**要点**

- **StackSets（サービスマネージド型）**：OU を対象に自動デプロイを有効化すると、新規アカウントにも自動展開。
- **シフトレフト**：CloudFormation Guard や cfn-lint などでデプロイ前にテンプレートを検証。CloudFormation フックでデプロイ時に検査。
- **Service Catalog**：承認済みの製品（テンプレート）を利用者にセルフサービスで提供。起動制約で利用者に強い権限を渡さずに済む。
- **ドリフト検出**：テンプレートと実リソースの差分を検出。

### 6.3 AWS リソースのコンプライアンス評価

**キーワード**：AWS Config（ルール、適合パック、修復アクション、アグリゲーター）、AWS Security Hub（セキュリティ標準）、AWS Audit Manager、AWS Artifact、AWS Trusted Advisor

**サービスの違い**

| サービス | 何をするか |
|---|---|
| AWS Config | リソース設定の記録と、ルールによる準拠評価。適合パックでルールと修復をまとめて展開 |
| Security Hub CSPM（旧 AWS Security Hub） | セキュリティ標準に対するチェックと結果の集約 |
| Audit Manager | フレームワークに沿って**自社リソースの監査証拠**を自動収集し、レポート化（2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始不可） |
| Artifact | **AWS 自身**の第三者監査レポート（SOC、ISO など）や契約の入手 |
| Trusted Advisor | コスト・セキュリティ・耐障害性などのベストプラクティスチェック |

**ひっかけ**

- 「AWS の SOC レポートが欲しい」→ Artifact。「自社環境の監査証拠を集めたい」→ Audit Manager（2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始不可）。
- Config ルールは**検出**。作成そのものを防ぐなら SCP やデプロイ前の検証。

---

## よく出るサービスの使い分け早見表

| やりたいこと | サービス |
|---|---|
| 脅威（不審な API、通信、マルウェア）を検知 | Amazon GuardDuty |
| ソフトウェアの脆弱性（CVE）を検出 | Amazon Inspector |
| S3 内の機密データを検出 | Amazon Macie |
| インシデントの根本原因を調査 | Amazon Detective |
| 結果の集約とセキュリティ標準のチェック | AWS Security Hub CSPM |
| リソース設定の記録と準拠評価 | AWS Config |
| 外部公開されたリソース・未使用権限の発見 | IAM Access Analyzer |
| ログの正規化と長期集約（OCSF） | Amazon Security Lake |
| L7 攻撃の遮断 | AWS WAF |
| 高度な DDoS 対策と専門チームの支援 | AWS Shield Advanced |
| VPC 間・外向き通信の集中検査 | AWS Network Firewall |
| ファイアウォール系ポリシーの組織一元管理 | AWS Firewall Manager |
| シークレットの保存とローテーション | AWS Secrets Manager |
| 専有 HSM | AWS CloudHSM |
| 自社環境の監査証拠の収集 | AWS Audit Manager（2026-03-31 にメンテナンス状態が発表され、新規顧客は利用開始不可） |
| AWS 自身の監査レポート入手 | AWS Artifact |

---

## 参考資料

- [AWS Certified Security - Specialty (SCS-C03) 試験ガイド](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03.html)
- [試験ガイド PDF（SCS-C03）](https://docs.aws.amazon.com/pdfs/aws-certification/latest/security-specialty-03/security-specialty-03.pdf)
- [付録：SCS-C02 と SCS-C03 の比較](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03-appendix-b.html)
- [出題範囲の AWS サービス](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/scs-02-in-scope-services.html)
- [IAM ユーザーガイド：ポリシーの評価論理](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS KMS デベロッパーガイド](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [Amazon GuardDuty ユーザーガイド](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [AWS Security Hub ユーザーガイド](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)
- [AWS セキュリティインシデント対応ガイド](https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/aws-security-incident-response-guide.html)
- [AWS セキュリティリファレンスアーキテクチャ（AWS SRA）](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
