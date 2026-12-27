---
layout: default
title: AWS Certified CloudOps Engineer - Associate (SOA-C03) 学習ガイド
---

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#0A4F66'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# AWS Certified CloudOps Engineer - Associate (SOA-C03) 学習ガイド

> 本ドキュメントは、AWS 公式の試験ガイド「AWS Certified CloudOps Engineer - Associate (SOA-C03)」と、各サービスの AWS 公式ドキュメント（Amazon CloudWatch、AWS Systems Manager、AWS CloudFormation、AWS Backup、Amazon VPC、Amazon Route 53 など）をもとに、学習用にまとめた非公式資料です。記載の誤りが含まれる可能性があるため、最新・正確な情報は必ず公式サイトをご確認ください。

## 目次

- [試験概要](#試験概要)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 8 か条](#この試験の解き方判断原則-8-か条)
- [第 1 分野：監視、ロギング、分析、修復、パフォーマンス最適化（22%）](#第-1-分野監視ロギング分析修復パフォーマンス最適化22)
- [第 2 分野：信頼性と事業継続性（22%）](#第-2-分野信頼性と事業継続性22)
- [第 3 分野：デプロイ、プロビジョニング、自動化（22%）](#第-3-分野デプロイプロビジョニング自動化22)
- [第 4 分野：セキュリティとコンプライアンス（16%）](#第-4-分野セキュリティとコンプライアンス16)
- [第 5 分野：ネットワークとコンテンツ配信（18%）](#第-5-分野ネットワークとコンテンツ配信18)
- [よく出る「似たもの比較」](#よく出る似たもの比較)
- [学習の進め方](#学習の進め方)
- [参考資料](#参考資料)

---

## 試験概要

AWS Certified CloudOps Engineer - Associate（SOA-C03）は、AWS 上のワークロードの**デプロイ、運用、監視、自動化、復旧**を担うクラウド運用エンジニアを対象としたアソシエイトレベルの認定試験です。旧称の AWS Certified SysOps Administrator - Associate（SOA-C02）の後継で、試験コードの系列（SOA）は引き継がれています。公式ドキュメントの URL にも `sysops-administrator-associate-03` という名前が残っています。

| 項目 | 内容 |
|---|---|
| 試験名 | AWS Certified CloudOps Engineer - Associate |
| 試験コード | SOA-C03 |
| 問題数 | 65 問（採点対象 50 問 ＋ 採点対象外 15 問。採点対象外の問題は区別されない） |
| 出題形式 | 択一選択問題（正解 1 つ・誤答 3 つ）／複数選択問題（5 つ以上の選択肢から 2 つ以上の正解を選ぶ） |
| 採点 | 100〜1,000 のスケールスコア。**合格ラインは 720** |
| 採点モデル | 補整型（compensatory）。分野ごとの合格は不要で、試験全体で合格点に達すればよい |
| 未解答 | 不正解扱い。推測による解答にペナルティはない（＝必ず全問マークする） |
| 試験時間・受験料 | 試験ガイド本文には記載がないため、AWS 認定の試験ページで最新情報を確認する |

### 対象となる受験者のイメージ

- AWS 上で本番ワークロードを**運用・監視・保守**している、または運用設計を行うエンジニア
- CloudWatch、Systems Manager、CloudFormation、AWS Backup、VPC、Route 53 などを**実際に操作した経験**がある人
- 障害時の切り分け、パッチ適用、バックアップと復元、権限管理、ネットワークのトラブルシューティングなど、**日々の運用判断**を求められる立場の人

---

## 出題範囲と配点

| 分野 | 配点 | 主なタスク |
|---|---|---|
| 第 1 分野：監視、ロギング、分析、修復、パフォーマンス最適化 | 22% | 1.1 監視・ロギングサービスによるメトリクス、アラーム、フィルターの実装／1.2 監視と可用性メトリクスを用いた問題の特定と修復／1.3 コンピューティング、ストレージ、データベースのパフォーマンス最適化 |
| 第 2 分野：信頼性と事業継続性 | 22% | 2.1 スケーラビリティと伸縮性の実装／2.2 高可用性と耐障害性を備えた環境の実装／2.3 バックアップと復元戦略の実装 |
| 第 3 分野：デプロイ、プロビジョニング、自動化 | 22% | 3.1 クラウドリソースのプロビジョニングと保守／3.2 既存リソースの管理の自動化 |
| 第 4 分野：セキュリティとコンプライアンス | 16% | 4.1 セキュリティとコンプライアンスのツールおよびポリシーの実装と管理／4.2 データとインフラストラクチャの保護戦略の実装 |
| 第 5 分野：ネットワークとコンテンツ配信 | 18% | 5.1 ネットワーク機能と接続性の実装と最適化／5.2 ドメイン、DNS サービス、コンテンツ配信の設定／5.3 ネットワーク接続の問題のトラブルシューティング |

> 第 1〜3 分野のタスク名は公式試験ガイドの各分野ページで確認しています。第 4・5 分野のタスク名は試験ガイドの構成をもとにした日本語訳で、公式の日本語表記とは異なる場合があります。

第 1〜3 分野だけで 66% を占めます。「**監視して、異常を見つけて、自動で直す**」「**落ちない・戻せる構成にする**」「**手作業をなくす**」の 3 本柱が試験の中心です。

---

## この試験の「解き方」：判断原則 8 か条

1. **マネージドで自動化できる選択肢を優先する**：スクリプトや cron、手作業より、AWS の標準機能（Config の自動修復、Systems Manager、AWS Backup、DLM など）を選ぶ。
2. **「運用負荷を最小限に」はマネージドサービスのサイン**：サーバーを自分で管理する案は、ほぼ不正解。
3. **検知 → 通知 → 修復の流れで考える**：CloudWatch／Config／EventBridge で検知し、SNS で通知し、Systems Manager Automation や Lambda で修復する。
4. **単一 AZ は単一障害点**：可用性を問われたら「複数 AZ に分散」「マルチ AZ 配置」が基本。リージョン障害ならクロスリージョン。
5. **既存リソースの「変更」ができるか確認する**：暗号化されていない EBS を後から暗号化する、RDS を既存インスタンスに上書き復元する、などは**できない**（新規作成が必要）。
6. **権限の上限を決めるものと、付与するものを区別する**：SCP・アクセス許可の境界は「上限」、IAM ポリシーは「付与」。
7. **ステートフル／ステートレスを意識する**：セキュリティグループはステートフル、ネットワーク ACL はステートレス。
8. **数値やクォータの暗記より、機能の目的と制約を押さえる**：「何ができて、何ができないか」が問われる。

---

## 第 1 分野：監視、ロギング、分析、修復、パフォーマンス最適化（22%）

### 1.1 監視・ロギングサービスによるメトリクス、アラーム、フィルターの実装

#### 重要サービス・機能

| サービス・機能 | 要点 |
|---|---|
| CloudWatch メトリクス | EC2 の標準メトリクスは CPU、ネットワーク、ディスク I/O（インスタンスストア）、ステータスチェックなど。**メモリ使用率やディスク使用率は含まれない** |
| 詳細モニタリング | EC2 の標準メトリクスを 1 分間隔にする（既定は 5 分間隔）。**取得できる項目は増えない** |
| CloudWatch エージェント | OS 内部のメトリクス（メモリ、ディスク使用率など）とログファイルを収集して送信する。設定は Systems Manager Parameter Store に保存して配布できる |
| メトリクスフィルター | ログ中のパターンに一致した件数・値をメトリクス化する。**作成後に取り込まれたログにだけ適用**される |
| サブスクリプションフィルター | ログを Lambda、Kinesis Data Streams、Amazon Data Firehose などへリアルタイムに配信する |
| CloudWatch Logs Insights | ロググループに対する対話型クエリ（フィルター、集計、可視化） |
| 複合アラーム | 複数アラームの状態を AND／OR／NOT で組み合わせ、通知ノイズを減らす |
| 異常検出 | 過去データから期待値の帯（バンド）を学習し、帯から外れたらアラーム |
| クロスアカウントオブザーバビリティ | 監視アカウントからソースアカウントのメトリクス、ログ、トレースを横断参照する |
| CloudWatch ダッシュボード | 複数アカウント・リージョンのメトリクスを 1 画面に表示できる |

#### アラームの状態と欠落データ

- アラームの状態は **OK／ALARM／INSUFFICIENT_DATA** の 3 つ。
- 欠落データの扱いは `missing`（既定）／`notBreaching`（正常扱い）／`breaching`（異常扱い）／`ignore`（現在の状態を維持）から選ぶ。
- バッチ処理のように「データが来ないのが普通」のメトリクスは `notBreaching`、ハートビートのように「データが来ないのは異常」のメトリクスは `breaching` を選ぶ。

#### アラームアクション

- **SNS 通知**、**EC2 アクション**（停止、終了、再起動、復旧）、**Auto Scaling ポリシー**、**Systems Manager OpsItem／インシデント作成**など。
- EC2 アクションはインスタンス単位のメトリクスに対して設定する。

#### ひっかけポイント

- 「メモリ使用率を監視したい」→ 詳細モニタリングではなく **CloudWatch エージェント**。
- 「過去ログを集計したい」→ メトリクスフィルターは過去にさかのぼらないため **Logs Insights**。
- 「API 呼び出しの記録」は CloudTrail、「通信の記録」は VPC フローログ、「OS・アプリのログ」は CloudWatch Logs。

### 1.2 監視と可用性メトリクスを用いた問題の特定と修復

#### EC2 のステータスチェック

| チェック | 検出する問題 | 主な対処 |
|---|---|---|
| システムステータスチェック（StatusCheckFailed_System） | AWS 側のハードウェア、電源、ネットワークなど基盤の問題 | **復旧アクション**（別ホストへ移動。インスタンス ID、プライベート IP、Elastic IP、メタデータを維持）、停止・起動 |
| インスタンスステータスチェック（StatusCheckFailed_Instance） | OS 設定ミス、メモリ枯渇、ファイルシステム破損など | 再起動、OS 側の設定修正 |
| アタッチされた EBS のステータスチェック | EBS ボリュームへの到達性・I/O の問題 | ボリュームの確認・置き換え |

#### 検知と自動修復のパターン

- **AWS Config ルール ＋ 修復アクション**：非準拠リソースに Systems Manager Automation ランブックを実行（手動または自動）。
- **Amazon EventBridge ルール**：AWS サービスのイベント（EC2 の状態変化、AWS Health イベント、Config の準拠状況変化など）を検知し、Lambda、SSM Automation、SNS などを呼び出す。
- **AWS Health**：AWS 側の障害やスケジュールされたメンテナンスなど、アカウントに影響するイベントを通知する。Organizations で組織全体のビューも使える。
- **Systems Manager OpsCenter**：運用上の問題を OpsItem として集約し、関連リソースやランブックを紐付けて対応する。

#### ひっかけポイント

- 「Trusted Advisor で自動修復」は不可。Trusted Advisor は**推奨事項の提示**が主目的。
- 「AWS 側のメンテナンス予定を知りたい」→ CloudTrail や Inspector ではなく **AWS Health**。

### 1.3 コンピューティング、ストレージ、データベースのパフォーマンス最適化

#### コンピューティング

- **AWS Compute Optimizer**：EC2、Auto Scaling グループ、EBS、Lambda、ECS on Fargate などの過剰／不足プロビジョニングを判定し、推奨を出す。
- **インスタンスファミリーの選択**：汎用（M、T）、コンピューティング最適化（C）、メモリ最適化（R、X）、ストレージ最適化（I、D）、高速コンピューティング（P、G など）。
- **バースト可能インスタンス（T 系）**：CPU クレジットを消費する。クレジット枯渇による性能低下に注意（Unlimited モードで回避可能だが追加料金の可能性）。
- **プレイスメントグループ**：クラスター（単一 AZ 内で低レイテンシー・高スループット）、パーティション（大規模分散システム向け）、分散（少数の重要インスタンスを別ハードウェアに）。

#### ストレージ（EBS）

| タイプ | 特徴 | 主な用途 |
|---|---|---|
| gp3 | 汎用 SSD。**IOPS とスループットを容量とは独立して設定可能** | ほとんどのワークロードの既定 |
| gp2 | 汎用 SSD。**IOPS が容量に比例**し、バーストバケットを持つ | 既存環境 |
| io1／io2 | プロビジョンド IOPS SSD。高い IOPS と耐久性 | 高負荷のデータベース |
| st1 | スループット最適化 HDD | 大きなシーケンシャル I/O（ログ、ビッグデータ） |
| sc1 | コールド HDD | アクセス頻度の低いデータ |

- **Elastic Volumes**：ボリュームのサイズ、タイプ、IOPS をオンラインで変更できる（変更後は一定時間の待機が必要な場合がある）。
- **EBS 最適化インスタンス**：EBS 専用の帯域を確保する。インスタンス側の帯域上限がボトルネックになることもある。
- **Fast Snapshot Restore**：スナップショットから作成したボリュームの初回アクセス時の遅延（初期化）をなくす。

#### ストレージ（S3・EFS）

- **S3**：プレフィックスごとに高いリクエストレートに対応。大きなファイルは**マルチパートアップロード**、長距離転送は **Transfer Acceleration**。
- **EFS**：スループットモード（Elastic／プロビジョンド／バースト）とパフォーマンスモードを理解する。

#### データベース

- **RDS Proxy**：接続プーリングで接続数の枯渇を防ぐ（Lambda からの大量接続に有効）。フェイルオーバー時間の短縮にも寄与。
- **リードレプリカ**：読み取りの負荷分散（非同期レプリケーション）。書き込みは分散できない。
- **CloudWatch Database Insights**：DB 負荷を SQL、待機イベント、ホスト、ユーザーの観点で分析。従来の RDS Performance Insights は 2026-07-31 に提供終了し、Database Insights に移行した。
- **拡張モニタリング**：OS レベルのメトリクス（プロセス、メモリなど）を細かい粒度で取得。
- **ElastiCache**：読み取りの多いデータをキャッシュし、DB 負荷とレイテンシーを下げる。

#### ひっかけポイント

- 「gp2 の IOPS を上げたいが容量は足りている」→ **gp3 へ変更**が最もコスト効率が良い。
- 「接続数エラー」→ リードレプリカではなく **RDS Proxy**。
- 「遅い SQL を特定」→ 拡張モニタリングではなく **CloudWatch Database Insights**（旧 Performance Insights）。

---

## 第 2 分野：信頼性と事業継続性（22%）

### 2.1 スケーラビリティと伸縮性の実装

#### EC2 Auto Scaling のスケーリング方式

| 方式 | 特徴 | 向いている場面 |
|---|---|---|
| ターゲット追跡 | 目標値（例：平均 CPU 50%）を維持するよう自動調整。アラームは自動作成 | ほとんどの動的スケーリング |
| ステップスケーリング | アラームの超過幅に応じて段階的に台数を調整 | 細かい制御が必要な場合 |
| シンプルスケーリング | 1 つのアラームに 1 つの調整。クールダウン中は次の調整を待つ | 旧来の方式 |
| スケジュールされたアクション | 指定日時に希望・最小・最大容量を変更 | **時刻が予測できる負荷** |
| 予測スケーリング | 過去の傾向から将来の負荷を予測し、事前に容量を確保 | 日次・週次の周期性がある負荷 |

- **ウォームプール**：事前に初期化したインスタンスを待機させ、スケールアウトを高速化する。
- **ライフサイクルフック**：起動時・終了時に処理（ソフトウェア導入、ログ退避など）を挟む。
- **インスタンスの更新**：起動テンプレートの変更をローリングで反映する。

#### データベース・その他の伸縮性

- **DynamoDB**：オンデマンドモード（予測困難な負荷）とプロビジョンドモード＋Auto Scaling（予測可能な負荷）。読み取り高速化には **DAX**。
- **Aurora Auto Scaling**：Aurora レプリカの数をメトリクスに応じて自動調整。リーダーエンドポイントで分散。
- **Aurora Serverless v2**：容量（ACU）を負荷に応じて細かく自動調整。
- **RDS ストレージの自動スケーリング**：空き容量が少なくなるとストレージを自動拡張。

### 2.2 高可用性と耐障害性を備えた環境の実装

#### 重要な構成パターン

- **複数 AZ への分散**：Auto Scaling グループに複数 AZ のサブネットを指定し、ELB で分散する。
- **ELB ヘルスチェックの利用**：Auto Scaling グループのヘルスチェックに ELB を追加すると、アプリケーション異常のインスタンスも置き換えられる。
- **RDS マルチ AZ**：
  - マルチ AZ インスタンス配置：別 AZ に同期スタンバイ（スタンバイは読み取り不可）。自動フェイルオーバーでエンドポイント（DNS 名）は不変。
  - マルチ AZ DB クラスター配置：読み取り可能なスタンバイを 2 つ持つ構成。
- **Aurora**：ストレージは 3 AZ に 6 コピー。レプリカが昇格先になる。
- **Aurora Global Database**：リージョン間のレプリケーション遅延が通常 1 秒未満。リージョン障害時はセカンダリを昇格。
- **S3 レプリケーション**：同一リージョン（SRR）／クロスリージョン（CRR）。**両バケットでバージョニングが必須**。既存オブジェクトの複製は S3 バッチレプリケーションを使う。
- **Route 53 ヘルスチェック＋フェイルオーバールーティング**：リージョン間のアクティブ／パッシブ構成（第 5 分野とも関連）。

#### 災害対策（DR）戦略

| 戦略 | RTO／RPO | コスト | 概要 |
|---|---|---|---|
| バックアップと復元 | 大きい | 低い | バックアップを別リージョンへ保管し、障害時に復元 |
| パイロットライト | 中程度 | 中〜低 | データは常時複製し、コンピューティングは最小限または停止 |
| ウォームスタンバイ | 小さい | 中〜高 | 縮小版の環境を常時稼働させ、障害時に拡張 |
| マルチサイトアクティブ／アクティブ | 最小 | 高い | 複数リージョンで常時本番稼働 |

- **AWS Elastic Disaster Recovery**：サーバーをブロックレベルで継続複製し、短い RTO／RPO で復旧する。

### 2.3 バックアップと復元戦略の実装

#### 重要サービス・機能

| サービス・機能 | 要点 |
|---|---|
| AWS Backup | 多数のサービスのバックアップを**バックアッププラン**で一元管理。スケジュール、保持期間、ライフサイクル、**クロスリージョン／クロスアカウントコピー** |
| AWS Backup Vault Lock | ボールトを WORM 化。**コンプライアンスモード**は猶予期間後に root ユーザーでも解除・早期削除不可。ガバナンスモードは権限があれば変更可 |
| AWS Backup Audit Manager | バックアップの設定が要件を満たしているかを評価・レポート |
| Amazon Data Lifecycle Manager | タグ指定で EBS スナップショット／EBS ベース AMI の作成・保持・削除を自動化 |
| RDS 自動バックアップ | 保持期間内の**ポイントインタイムリカバリ**。復元は**常に新しい DB インスタンス** |
| RDS 手動スナップショット | 明示的に削除するまで保持。別リージョンへのコピーも可能 |
| Aurora バックトラック | Aurora MySQL でクラスターを過去の時点へ巻き戻す（新規クラスター作成不要） |
| DynamoDB PITR | 有効化すると保持期間内の任意の時点へ新しいテーブルとして復元 |
| S3 バージョニング | 上書き・削除からの復旧。削除は削除マーカーとして記録される |
| S3 オブジェクトロック | オブジェクト単位の WORM。保持モード（ガバナンス／コンプライアンス）とリーガルホールド |

#### ひっかけポイント

- 「RDS を特定時刻に戻して既存インスタンスを上書き」→ **できない**。新しいインスタンスに復元して接続先を切り替える。
- 「root ユーザーでも削除できないように」→ Vault Lock（**コンプライアンスモード**）または S3 オブジェクトロック（コンプライアンスモード）。
- 「EBS スナップショットの世代管理を自動化」→ スクリプトではなく **DLM** または **AWS Backup**。

---

## 第 3 分野：デプロイ、プロビジョニング、自動化（22%）

### 3.1 クラウドリソースのプロビジョニングと保守

#### AWS CloudFormation の重要機能

| 機能 | 要点 |
|---|---|
| 変更セット | 更新前に追加・変更・削除・**置換**されるリソースを確認してから実行 |
| ドリフト検出 | テンプレートと実リソースの差異（手動変更）を検出 |
| StackSets | 複数アカウント・複数リージョンへ一括展開。サービスマネージド型＋自動デプロイで新規アカウントにも展開 |
| ネストされたスタック | 共通部品のテンプレートを再利用（同一アカウント内） |
| DeletionPolicy | `Retain`／`Snapshot`／`Delete`。スタック削除時のリソースの扱い |
| UpdateReplacePolicy | 更新による置換時に旧リソースを保持するか |
| CreationPolicy ＋ cfn-signal | インスタンス内のセットアップ完了シグナルを待ってから作成完了とする |
| WaitCondition | 外部処理の完了を待機する |
| スタックポリシー | 重要リソースの意図しない更新・置換を防ぐ |
| 終了保護 | スタックの誤削除を防ぐ |
| ロールバックトリガー | CloudWatch アラームを監視し、更新中に発報したらロールバック |
| ヘルパースクリプト | cfn-init（メタデータに基づく設定）、cfn-signal、cfn-hup（メタデータの変更検知） |

#### AWS CDK

- CDK はプログラミング言語でインフラを定義し、**CloudFormation テンプレートを合成（synth）**してデプロイする。
- 新しいアカウント・リージョンに初めてデプロイする前に **`cdk bootstrap`** で CDKToolkit スタック（アセット用 S3 バケット、ECR リポジトリ、デプロイ用 IAM ロールなど）を作成する。
- `cdk diff` で差分確認、`cdk deploy` でデプロイ、`cdk destroy` で削除。

#### AMI とイメージ管理

- **EC2 Image Builder**：AMI やコンテナイメージのビルド、テスト、配布をパイプラインで自動化。
- AMI はリージョン単位。別リージョンで使うにはコピーする。共有には起動許可を設定（暗号化 AMI は KMS キーの共有も必要）。

#### その他のプロビジョニング

- **AWS Service Catalog**：承認済みの製品（CloudFormation テンプレート）を利用者にセルフサービスで提供。
- **AWS Resource Access Manager（RAM）**：サブネット、Transit Gateway などのリソースをアカウント間で共有。
- **AWS Control Tower**：マルチアカウント環境（ランディングゾーン）の構築とガードレールの適用。

### 3.2 既存リソースの管理の自動化

#### AWS Systems Manager の主要機能

| 機能 | 用途 |
|---|---|
| Run Command | インバウンドポートを開けずに、多数のノードでコマンドを一斉実行 |
| Session Manager | SSH／RDP や踏み台なしでシェル接続。操作ログを S3／CloudWatch Logs に記録可能 |
| Patch Manager | パッチベースラインに基づきパッチのスキャン・適用。メンテナンスウィンドウと組み合わせる |
| Maintenance Windows | 作業を実行してよい時間帯を定義し、タスクを登録 |
| State Manager | 関連付けで構成を定期的に適用し、望ましい状態を維持 |
| Automation | ランブックで運用手順を自動化。`aws:approve` で承認ステップを入れられる |
| Inventory | インストール済みソフトウェアなどのメタデータを収集 |
| Parameter Store | 設定値・シークレットの階層的な保存（SecureString は KMS で暗号化） |
| Distributor | ソフトウェアパッケージを作成・配布 |
| Change Manager | 変更リクエストの承認フローと実行を管理 |
| Fleet Manager | ノードの状態確認や管理をコンソールから行う |

- Systems Manager でノードを管理するには、**SSM Agent** と、必要な権限（例：`AmazonSSMManagedInstanceCore`）を持つ**インスタンスプロファイル**、Systems Manager のエンドポイントへの到達性（インターネット経由または VPC エンドポイント）が必要。

#### イベント駆動・スケジュールの自動化

- **Amazon EventBridge ルール／EventBridge Scheduler**：時刻指定やイベントをきっかけに Lambda、SSM Automation、Step Functions などを実行。
- **AWS Lambda**：軽量な自動化処理。長時間・複数ステップの処理は Step Functions や SSM Automation を検討。

#### ひっかけポイント

- 「SSH ポートを開けずに一斉実行」→ **Run Command**。「対話的に接続」→ **Session Manager**。
- 「手動で変更されても定期的に元へ戻す」→ **State Manager**。
- 「マネージドノードとして表示されない」→ SSM Agent、インスタンスプロファイル、ネットワーク到達性を確認する。

---

## 第 4 分野：セキュリティとコンプライアンス（16%）

### 4.1 セキュリティとコンプライアンスのツールおよびポリシーの実装と管理

#### アクセス制御のしくみ

| しくみ | 役割 |
|---|---|
| IAM ポリシー（アイデンティティベース） | ユーザー・グループ・ロールに権限を**付与** |
| リソースベースのポリシー | S3 バケット、KMS キー、SQS などに付けて、誰がアクセスできるかを定義 |
| SCP（サービスコントロールポリシー） | Organizations のメンバーアカウントで使える権限の**上限**。root ユーザーにも効く |
| アクセス許可の境界 | IAM エンティティに付与できる権限の**上限** |
| セッションポリシー | ロールを引き受けるときに一時的に権限を絞る |

- 評価の基本：**明示的な拒否 ＞ 明示的な許可 ＞ 暗黙的な拒否**。
- 権限委任では、`iam:PermissionsBoundary` 条件で「境界の指定を必須にしたロール作成のみ許可」する設計が定番。
- 人のアクセスは **IAM Identity Center** によるシングルサインオンと一時的な認証情報が推奨。

#### 監査・検出・準拠のサービス

| サービス | 要点 |
|---|---|
| AWS CloudTrail | API 呼び出しの記録。**組織の証跡**、**ログファイルの整合性の検証**（ダイジェストファイル）、データイベント、Insights イベント |
| AWS Config | リソース設定の履歴とルールによる準拠評価。**アグリゲーター**で複数アカウント・リージョンを集約、適合パックでルールを一括展開 |
| IAM Access Analyzer | 外部アクセス（組織外・パブリック）を許可しているリソースの検出、未使用アクセスの検出、ポリシーの検証 |
| AWS Security Hub CSPM（旧 AWS Security Hub） | 検出結果の集約とセキュリティ標準（CIS など）による自動チェック |
| Amazon GuardDuty | ログを分析して脅威を検出（悪意のある IP との通信、異常な API 呼び出しなど） |
| Amazon Inspector | EC2、ECR のコンテナイメージ、Lambda の脆弱性スキャン |
| Amazon Macie | S3 内の機密データ（個人情報など）の検出 |
| AWS Trusted Advisor | コスト、パフォーマンス、セキュリティ、耐障害性、サービスクォータなどの推奨事項 |

### 4.2 データとインフラストラクチャの保護戦略の実装

#### 暗号化

- **AWS KMS**：カスタマーマネージドキーはキーポリシーでアクセスを制御し、自動ローテーションを有効化できる。
- **EBS の暗号化**：既存の暗号化されていないボリュームは直接暗号化できない。**スナップショット → 暗号化コピー → 新ボリューム作成**。アカウント単位の「EBS のデフォルト暗号化」は以後に作成するボリュームが対象。
- **RDS の暗号化**：作成時に指定。暗号化されていない DB を暗号化するにはスナップショットを暗号化コピーして復元する。
- **S3**：既定で SSE-S3 による暗号化が適用される。SSE-KMS、バケットキーでの KMS リクエスト削減。

#### シークレットと証明書

- **AWS Secrets Manager**：シークレットの保存と**自動ローテーション**（RDS などに対応）。
- **Parameter Store（SecureString）**：設定値と簡易なシークレットの保存。ローテーション機能は標準では持たない。
- **AWS Certificate Manager（ACM）**：公開証明書を無料で発行し、統合サービスで使用中なら**自動更新**（DNS 検証が推奨）。インポートした証明書は自動更新されない。

#### インフラ保護

- **AWS WAF**：ウェブ ACL を CloudFront、ALB、API Gateway などに関連付ける。マネージドルール、**レートベースのルール**、IP セット、地域一致など。
- **AWS Shield**：Standard は自動で無料提供。Advanced は大規模 DDoS への追加保護と対応支援。
- **AWS Firewall Manager**：WAF ルールやセキュリティグループのポリシーを組織全体に一元適用。
- **AWS Network Firewall**：VPC 単位のステートフルなネットワークファイアウォール。

#### ひっかけポイント

- 「組織外に公開されているリソースを見つける」→ Macie ではなく **IAM Access Analyzer**。
- 「ログの改ざん検知」→ CloudTrail の**ログファイルの整合性の検証**。
- 「DB 認証情報を自動ローテーション」→ **Secrets Manager**。
- 「セキュリティグループで特定 IP を拒否」→ **できない**（許可ルールのみ）。拒否はネットワーク ACL や WAF で行う。

---

## 第 5 分野：ネットワークとコンテンツ配信（18%）

### 5.1 ネットワーク機能と接続性の実装と最適化

#### VPC の基本部品

| 部品 | 要点 |
|---|---|
| インターネットゲートウェイ | パブリックサブネットのインターネット通信 |
| NAT ゲートウェイ | プライベートサブネットからの外向き通信。**AZ 単位のリソース**なので、AZ 障害に備えるなら各 AZ に配置 |
| ゲートウェイ VPC エンドポイント | **S3 と DynamoDB** 向け。ルートテーブルに追加し、追加料金なし |
| インターフェイス VPC エンドポイント（PrivateLink） | 多くの AWS サービスや独自サービスにプライベート IP で接続。時間単位とデータ処理の料金あり |
| VPC ピアリング | 2 つの VPC を接続。**推移的ルーティング不可**、CIDR の重複不可 |
| Transit Gateway | 多数の VPC・VPN・Direct Connect をハブアンドスポークで接続。ルートテーブルで経路を制御 |
| Site-to-Site VPN | インターネット経由の IPsec 接続。冗長化のため 2 本のトンネル |
| Direct Connect | 専用線接続。冗長化には複数接続や VPN のバックアップを組み合わせる |

#### 最適化のポイント

- 同一リージョンの S3 への大量通信は、NAT ゲートウェイではなく**ゲートウェイエンドポイント**でコスト削減。
- 自社サービスを多数の顧客 VPC へ安全に公開するなら、NLB を使った **VPC エンドポイントサービス（PrivateLink）**。
- グローバルな静的 IP とエッジ経由の高速化が必要なら **AWS Global Accelerator**。

### 5.2 ドメイン、DNS サービス、コンテンツ配信の設定

#### Amazon Route 53

| ルーティングポリシー | 用途 |
|---|---|
| シンプル | 単一のリソースを応答 |
| 加重 | 指定比率で分散（カナリアリリースなど） |
| レイテンシー | 利用者にとってレイテンシーが最も低いリージョンへ |
| フェイルオーバー | ヘルスチェックに基づくアクティブ／パッシブ |
| 位置情報 | 利用者の国・大陸で応答先を決定（地域別コンテンツ、規制対応） |
| 地理的近接性 | リソースの位置とバイアスでトラフィック範囲を調整 |
| 複数値回答 | 正常なレコードを最大 8 個まで返す |
| IP ベース | 利用者の送信元 IP の CIDR で応答先を決定 |

- **エイリアスレコード**：ゾーンの頂点にも作成でき、ALB、CloudFront、S3 ウェブサイトエンドポイントなどを指定できる。**CNAME はゾーンの頂点に作成できない**。
- **プライベートホストゾーン**：VPC に関連付けて内部の名前解決に使う。
- **Route 53 Resolver**：インバウンド／アウトバウンドエンドポイントで、オンプレミスとのハイブリッドな名前解決を行う。
- **ヘルスチェック**：エンドポイント、他のヘルスチェックの組み合わせ（計算済み）、CloudWatch アラームの状態を監視できる。

#### Amazon CloudFront

- **オリジンアクセスコントロール（OAC）**：S3 オリジンへの直接アクセスを防ぎ、CloudFront 経由のみに限定する（旧来の OAI より推奨）。
- **キャッシュの無効化（Invalidation）**：エッジのキャッシュを削除。頻繁な更新にはファイル名へのバージョン付与も有効。
- **キャッシュポリシー／オリジンリクエストポリシー**：キャッシュキーとオリジンへ転送するヘッダー等を制御。
- **署名付き URL／署名付き Cookie**：有料コンテンツなどのアクセス制限。
- **HTTPS**：ビューワー向け証明書は **us-east-1（バージニア北部）の ACM** で発行したものを使う。

### 5.3 ネットワーク接続の問題のトラブルシューティング

#### 切り分けの順番（例：EC2 に接続できない）

1. **ルートテーブル**：インターネットゲートウェイ、NAT ゲートウェイ、エンドポイント、ピアリング、Transit Gateway への経路があるか。
2. **セキュリティグループ**（ステートフル）：インバウンドの許可ルール。応答は自動で許可される。
3. **ネットワーク ACL**（ステートレス）：インバウンドとアウトバウンドの両方。**戻りのエフェメラルポート（1024〜65535 など）**を許可しているか。ルールは番号の小さい順に評価。
4. **パブリック IP／Elastic IP**：パブリックサブネットでもパブリック IP がないとインターネットから到達できない。
5. **OS 側**：ファイアウォール、サービスの起動状態。

#### トラブルシューティングのツール

| ツール | 用途 |
|---|---|
| VPC フローログ | IP トラフィックの記録。`ACCEPT`／`REJECT` で許可・拒否を確認。CloudWatch Logs、S3、Firehose へ送信 |
| VPC Reachability Analyzer | 送信元と送信先の間の到達可能性を、**パケットを送らずに設定から分析**。遮断箇所を特定 |
| Network Access Analyzer | 意図しないネットワークアクセス経路を特定 |
| VPC Traffic Mirroring | 実トラフィックを複製して詳細なパケット分析 |
| CloudWatch Network Monitor／Internet Monitor | ハイブリッド接続やインターネット経由の性能・可用性の監視 |
| ELB アクセスログ | ロードバランサーへのリクエストの詳細（ステータスコード、処理時間など） |
| Route 53 Resolver クエリログ | VPC 内からの DNS クエリの記録 |

#### ひっかけポイント

- 「応答が返らない」で NACL のアウトバウンドが限定されていれば、**エフェメラルポート**を疑う。
- 「拒否された通信を記録から確認」→ **VPC フローログ**。「設定上どこで遮断されているか」→ **Reachability Analyzer**。
- VPC ピアリング越しに別の VPC の先へは到達できない（推移的ルーティング不可）。

---

## よく出る「似たもの比較」

| 比較 | 見分け方 |
|---|---|
| CloudWatch と CloudTrail | CloudWatch は「状態・性能・ログ」、CloudTrail は「誰が何の API を呼んだか」 |
| CloudTrail と AWS Config | CloudTrail は操作の記録、Config はリソース設定の履歴と準拠評価 |
| メトリクスフィルターと Logs Insights | 継続的なメトリクス化とアラームならメトリクスフィルター、過去ログの調査なら Logs Insights |
| 変更セットとドリフト検出 | これからの変更の影響なら変更セット、すでに起きた手動変更ならドリフト検出 |
| Run Command と State Manager | 1 回限りの一斉実行なら Run Command、状態の継続的な維持なら State Manager |
| AWS Backup と DLM | 複数サービスの一元管理なら AWS Backup、EBS スナップショット・AMI の簡易自動化なら DLM |
| SCP とアクセス許可の境界 | 組織のアカウント全体の上限なら SCP、個々の IAM エンティティの上限なら境界 |
| GuardDuty と Inspector | 脅威（不審な振る舞い）の検出なら GuardDuty、脆弱性の検出なら Inspector |
| セキュリティグループとネットワーク ACL | SG はインスタンス（ENI）単位・ステートフル・許可のみ、NACL はサブネット単位・ステートレス・許可と拒否 |
| ゲートウェイエンドポイントとインターフェイスエンドポイント | S3／DynamoDB で無料ならゲートウェイ、その他のサービスや独自サービスならインターフェイス |
| レイテンシーと位置情報ルーティング | 応答速度で選ぶならレイテンシー、利用者の場所で決め打ちするなら位置情報 |

---

## 学習の進め方

1. **試験ガイドを読む**：分野・タスク・対象サービスの一覧（In-Scope／Out-of-Scope）を確認する。
2. **手を動かす**：CloudWatch エージェントの導入、メトリクスフィルターとアラーム、Config の自動修復、Systems Manager の Run Command／Patch Manager、CloudFormation の変更セットとドリフト検出、AWS Backup のプラン作成は、実際に操作して挙動を確かめる。
3. **「できないこと」を整理する**：既存 EBS の直接暗号化、RDS の上書き復元、ゾーンの頂点の CNAME、セキュリティグループの拒否ルールなど。
4. **問題演習で判断原則を体に入れる**：本サイトの想定問題集で、要件のキーワード（運用負荷最小、自動、複数アカウント、改ざん防止など）から選択肢を絞る練習をする。
5. **公式の練習問題で仕上げる**：AWS Skill Builder の公式練習問題や公式模擬試験で形式に慣れる。

---

## 参考資料

**試験ガイド（公式）**
- AWS Certified CloudOps Engineer - Associate (SOA-C03) 試験ガイド：https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html
- 第 1 分野：https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03-domain1.html
- 第 2 分野：https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03-domain2.html
- 第 3 分野：https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03-domain3.html
- SOA-C02 と SOA-C03 の比較：https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03-comparison.html
- 対象となる AWS サービス：https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/soa-03-in-scope-services.html
- 対象外の AWS サービス：https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/soa-03-out-of-scope-services.html

**主要サービスのドキュメント**
- Amazon CloudWatch ユーザーガイド：https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html
- Amazon CloudWatch Logs ユーザーガイド：https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html
- AWS Systems Manager ユーザーガイド：https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html
- AWS CloudFormation ユーザーガイド：https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html
- AWS Backup 開発者ガイド：https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html
- Amazon EC2 Auto Scaling ユーザーガイド：https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html
- Amazon VPC ユーザーガイド：https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
- Amazon Route 53 開発者ガイド：https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html
- Amazon CloudFront 開発者ガイド：https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
- AWS Well-Architected フレームワーク：https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html

<button id="scroll-top-btn" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="ページトップに戻る" title="ページトップに戻る" style="position:fixed;bottom:24px;right:24px;width:44px;height:44px;border-radius:50%;background:#0F6E8C;color:#fff;border:none;cursor:pointer;font-size:1.1rem;line-height:1;opacity:0;visibility:hidden;transition:opacity 0.25s,visibility 0.25s;z-index:900;box-shadow:0 2px 8px rgba(0,0,0,0.2);">↑</button>

<script>
(function(){
  var btn = document.getElementById('scroll-top-btn');
  window.addEventListener('scroll', function(){
    if (window.scrollY > 300) { btn.style.opacity = '1'; btn.style.visibility = 'visible'; }
    else { btn.style.opacity = '0'; btn.style.visibility = 'hidden'; }
  }, { passive: true });
})();
</script>
