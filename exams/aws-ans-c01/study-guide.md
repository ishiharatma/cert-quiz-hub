---
layout: default
title: AWS Certified Advanced Networking - Specialty (ANS-C01) 学習ガイド
---

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#063d48'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# AWS Certified Advanced Networking - Specialty (ANS-C01) 学習ガイド

> 本ドキュメントは、AWS 公式の試験ガイド「AWS Certified Advanced Networking - Specialty (ANS-C01)」と、関連する AWS ドキュメント（Amazon VPC、AWS Transit Gateway、AWS Direct Connect、Amazon Route 53、Elastic Load Balancing、AWS Network Firewall など）をもとに、学習用にまとめた非公式資料です。記載の誤りが含まれる可能性があるため、最新・正確な情報は必ず公式サイトをご確認ください。

> ⚠️ **廃止予定**：AWS 公式の認定ページ（2026 年 12 月 26 日に確認）には、本試験は廃止予定であり、**受験できる最終日は 2026 年 12 月 31 日**と記載されています。それ以降は新たな認定は発行されません。受験を予定している場合は、試験の予約可否を必ず公式ページで確認してください。

## 目次

- [試験概要](#試験概要)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 10 か条](#この試験の解き方判断原則-10-か条)
- [第 1 分野：ネットワーク設計（30%）](#第-1-分野ネットワーク設計30)
- [第 2 分野：ネットワーク実装（26%）](#第-2-分野ネットワーク実装26)
- [第 3 分野：ネットワークの管理と運用（20%）](#第-3-分野ネットワークの管理と運用20)
- [第 4 分野：ネットワークのセキュリティ、コンプライアンス、ガバナンス（24%）](#第-4-分野ネットワークのセキュリティコンプライアンスガバナンス24)
- [直前チェック：よく出るひっかけ](#直前チェックよく出るひっかけ)
- [参考資料](#参考資料)

---

## 試験概要

AWS Certified Advanced Networking - Specialty（ANS-C01）は、**AWS ネットワークスペシャリストの役割を担う人**を対象とした専門知識（Specialty）レベルの認定試験です。**AWS とハイブリッドのネットワークアーキテクチャを、大規模に設計・実装・管理・保護する能力**を検証します。

> ⚠️ 本試験は廃止予定です。公式認定ページの記載では、**受験できる最終日は 2026 年 12 月 31 日**です（2026 年 12 月 26 日に確認）。

| 項目 | 内容 |
|---|---|
| 試験名 | AWS Certified Advanced Networking - Specialty |
| 試験コード | ANS-C01 |
| レベル | 専門知識（Specialty） |
| 試験時間 | 170 分 |
| 問題数 | 65 問（採点対象 50 問＋採点対象外 15 問。採点対象外の問題は識別できない） |
| 出題形式 | 択一選択問題／複数選択問題（試験ガイドには組み合わせ問題の記載もある） |
| 採点 | 100〜1,000 のスケールスコア。**合格ラインは 750**。合否判定のみ |
| 採点モデル | 補整型（compensatory）。分野ごとの合格は不要で、試験全体で合格点に達すればよい |
| 未解答 | 不正解扱い。推測による解答にペナルティはない（＝必ず全問マークする） |
| 受験料 | 300 USD（為替などによる追加料金がかかる場合あり） |
| 言語 | 英語、日本語、韓国語、簡体字中国語 |
| 受験できる最終日 | **2026 年 12 月 31 日**（廃止予定） |

### 対象となる受験者

- **5 年以上のネットワークの経験**と、**2 年以上のクラウドとハイブリッドネットワークの経験**を持つ人
- AWS のネットワークの細かな仕様と、AWS サービスとの統合のされ方を理解している
- AWS のセキュリティのベストプラクティスを理解している
- AWS のコンピューティングとストレージの選択肢と、その整合性モデルを理解している

### 試験ガイドに示された検証内容

- AWS を使ったハイブリッドとクラウドのネットワークソリューションの設計・開発
- AWS のベストプラクティスに沿った主要なネットワークサービスの実装
- すべての AWS サービスに対するハイブリッドとクラウドのネットワークアーキテクチャの運用・保守
- ツールを使ったネットワークタスクのデプロイと自動化
- AWS ネイティブのネットワーク構成要素とサービスによる安全なネットワークの実装

---

## 出題範囲と配点

| 分野 | 名称 | 配点 | タスク |
|---|---|---|---|
| 第 1 分野 | ネットワーク設計 | **30%** | 1.1 エッジネットワークサービス／1.2 DNS 設計／1.3 ロードバランシング／1.4 ログ記録とモニタリングの要件／1.5 オンプレミスとの接続設計／1.6 マルチアカウント・マルチリージョン・マルチ VPC の接続設計 |
| 第 2 分野 | ネットワーク実装 | 26% | 2.1 オンプレミスとの接続の実装／2.2 複数アカウント・リージョン・VPC 間の接続の実装／2.3 ハイブリッド・マルチアカウント DNS の実装／2.4 ネットワークインフラの自動化と構成 |
| 第 3 分野 | ネットワークの管理と運用 | 20% | 3.1 ルーティングと接続の維持／3.2 トラフィックの監視と分析／3.3 パフォーマンス・信頼性・コストの最適化 |
| 第 4 分野 | ネットワークのセキュリティ、コンプライアンス、ガバナンス | 24% | 4.1 セキュリティとコンプライアンス要件を満たすネットワーク機能／4.2 監視とログによるセキュリティの検証と監査／4.3 データと通信の機密性の確保 |

第 1 分野（設計）が最も重く、第 2 分野（実装）と合わせると半分以上を占めます。設計と実装は同じテーマ（ハイブリッド接続、マルチ VPC 接続、DNS）を別の角度から問うため、**「どの構成を選ぶか」と「その構成を動かすには何を設定するか」の両方**を押さえておくことが重要です。

### タスク一覧（公式試験ガイドより・日本語訳）

**第 1 分野：ネットワーク設計**
- 1.1 グローバルアーキテクチャで、ユーザーのパフォーマンスとトラフィック管理を最適化するエッジネットワークサービスを組み込んだソリューションを設計する
- 1.2 パブリック、プライベート、ハイブリッドの要件を満たす DNS ソリューションを設計する
- 1.3 高可用性、スケーラビリティ、セキュリティの要件を満たすロードバランシングを統合したソリューションを設計する
- 1.4 AWS とハイブリッドネットワーク全体のログ記録とモニタリングの要件を定義する
- 1.5 オンプレミスネットワークと AWS クラウド間のルーティング戦略と接続アーキテクチャを設計する
- 1.6 さまざまな接続パターンを支える、複数の AWS アカウント、リージョン、VPC を含むルーティング戦略と接続アーキテクチャを設計する

**第 2 分野：ネットワーク実装**
- 2.1 オンプレミスネットワークと AWS クラウド間のルーティングと接続を実装する
- 2.2 さまざまな接続パターンを支える、複数の AWS アカウント、リージョン、VPC 間のルーティングと接続を実装する
- 2.3 複雑なハイブリッドとマルチアカウントの DNS アーキテクチャを実装する
- 2.4 ネットワークインフラストラクチャを自動化し、構成する

**第 3 分野：ネットワークの管理と運用**
- 3.1 AWS とハイブリッドネットワークのルーティングと接続を維持する
- 3.2 ネットワークトラフィックを監視・分析し、接続パターンのトラブルシューティングと最適化を行う
- 3.3 パフォーマンス、信頼性、費用対効果の観点で AWS ネットワークを最適化する

**第 4 分野：ネットワークのセキュリティ、コンプライアンス、ガバナンス**
- 4.1 セキュリティとコンプライアンスのニーズと要件を満たすネットワーク機能を実装・維持する
- 4.2 ネットワークの監視とログ記録のサービスを使ってセキュリティを検証・監査する
- 4.3 ネットワークのデータと通信の機密性を実装・維持する

---

## この試験の「解き方」：判断原則 10 か条

1. **「推移的」が要件なら VPC ピアリングは不正解**。ピアリングは 1 対 1 で推移的ルーティングを提供しない。多数の VPC やオンプレミスとの相互接続は Transit Gateway（または Cloud WAN）。
2. **CIDR が重複しているなら PrivateLink**。ルーティングを伴う接続（ピアリング、Transit Gateway）は重複 CIDR では成立しない。
3. **オンプレミス → AWS の名前解決はインバウンド、AWS → オンプレミスはアウトバウンド**。Route 53 Resolver エンドポイントの向きは「クエリが VPC に入ってくるか、出ていくか」で判断する。
4. **固定 IP と非 HTTP（TCP/UDP）なら NLB か Global Accelerator**。HTTP のパスやホストでの振り分け、WAF 連携は ALB。透過的なアプライアンス挿入は GWLB。
5. **「最小の運用負荷」「組織全体」なら Organizations 連携のマネージド機能**。Firewall Manager、StackSets、RAM 共有、IPAM が候補になる。
6. **暗号化の階層を見分ける**。レイヤー 2 なら MACsec、レイヤー 3 なら IPsec（Site-to-Site VPN）、アプリケーションなら TLS。
7. **ステートフルかステートレスか**。セキュリティグループはステートフル、ネットワーク ACL はステートレス（戻りのエフェメラルポートを許可する必要がある）。
8. **「設定を解析」なら Reachability Analyzer／Network Access Analyzer、「実際の通信」ならフローログ、「ペイロード」ならトラフィックミラーリング**。
9. **コスト削減の定番**：S3／DynamoDB へのゲートウェイエンドポイント、AZ ごとの NAT ゲートウェイ（AZ 間転送の回避）、不要な NAT 経由の通信の排除。
10. **フェイルオーバーの速さを比べる**。DNS ベース（Route 53）はクライアントの DNS キャッシュに依存する。静的 IP で切り替えを速くしたいなら Global Accelerator、BGP の検知を速くしたいなら BFD。

---

## 第 1 分野：ネットワーク設計（30%）

### 1.1 エッジネットワークサービス

#### キーワード
Amazon CloudFront、オリジングループ、CloudFront Functions、Lambda@Edge、AWS Global Accelerator、エニーキャスト IP、エッジロケーション

#### 内容詳細

| サービス | 対象プロトコル | 主な用途 | 判断ポイント |
|---|---|---|---|
| CloudFront | HTTP/HTTPS（WebSocket を含む） | 静的・動的コンテンツの配信、キャッシュ | キャッシュで遅延とオリジン負荷を下げる |
| Global Accelerator | TCP/UDP | 静的エニーキャスト IP、リージョン間の高速フェイルオーバー | IP の固定、非 HTTP、DNS キャッシュに依存しない切り替え |

- **CloudFront のオリジングループ**：プライマリとセカンダリのオリジンを指定し、特定の HTTP ステータスコードや接続失敗時に自動でセカンダリへ切り替える。
- **CloudFront Functions と Lambda@Edge**
  - CloudFront Functions：ビューワーリクエスト／ビューワーレスポンスで動く軽量な JavaScript。URL の書き換え、ヘッダー操作、リダイレクトなど、大量・短時間の処理向けで低コスト。
  - Lambda@Edge：ビューワー側とオリジン側の 4 つのイベントで動作し、ネットワークアクセスやより長い処理が可能。
- **Global Accelerator**：2 つの静的エニーキャスト IP を提供し、利用者は最寄りのエッジから AWS のグローバルネットワークに入る。エンドポイントグループ（リージョン）ごとにトラフィックダイヤルで流量を調整でき、ヘルスチェックで異常なエンドポイントを外す。
- **CloudFront の地理的制限**、署名付き URL／署名付き Cookie によるアクセス制御も設計の選択肢になる。

#### ひっかけ
- UDP のゲームや IoT の通信に CloudFront を選ぶのは誤り。
- 「固定 IP をファイアウォールの許可リストに登録したい」→ Global Accelerator（または NLB の Elastic IP）。

### 1.2 DNS 設計

#### キーワード
Route 53 パブリック／プライベートホストゾーン、Route 53 Resolver、インバウンド／アウトバウンドエンドポイント、転送ルール、ルーティングポリシー、ヘルスチェック、DNSSEC

#### 内容詳細

**Route 53 Resolver（ハイブリッド DNS）**

| 方向 | 使うもの | 設定のポイント |
|---|---|---|
| オンプレミス → AWS（プライベートホストゾーンの解決） | インバウンドエンドポイント | オンプレミス DNS から条件付きフォワーダーでエンドポイントの IP へ転送 |
| AWS → オンプレミス（社内ドメインの解決） | アウトバウンドエンドポイント＋転送ルール | ルールを VPC に関連付ける。他アカウントには AWS RAM で共有 |

- VPC の **.2 アドレス（Amazon 提供 DNS）**は VPC 内からしか使えない。オンプレミスから直接クエリはできない。
- プライベートホストゾーンを使うには、VPC の **enableDnsHostnames と enableDnsSupport** を有効にする。
- **別アカウントの VPC とプライベートホストゾーンの関連付け**：ホストゾーン所有側で関連付けの承認を作成 → VPC 所有側で関連付け（CLI／API／SDK）。

**ルーティングポリシー**

| ポリシー | 判断基準 | 典型的な用途 |
|---|---|---|
| シンプル | 単一のリソース | 1 つの Web サーバー |
| フェイルオーバー | ヘルスチェックの結果 | アクティブ／パッシブ |
| 加重 | 指定した比率 | カナリアリリース、段階移行 |
| レイテンシー | AWS が計測したリージョンへの遅延 | マルチリージョンでの遅延最小化 |
| 位置情報 | 利用者の地理的位置（国・大陸） | 法規制、言語ごとの振り分け |
| 地理的近接性 | リソースとの距離（バイアスで調整） | 流入範囲の拡大・縮小 |
| 複数値回答 | 正常なレコードを複数返す | 簡易的な分散 |
| IP ベース | 送信元 IP の CIDR | ISP ごとの最適化 |

- ヘルスチェックをレコードに関連付けると、異常なレコードは回答から外れる。エイリアスレコードでは「ターゲットのヘルスを評価」を使う。
- **エイリアスレコード**は Zone Apex（example.com 自体）にも作成でき、ELB や CloudFront などの AWS リソースを指せる。

#### ひっかけ
- 「遅延を最小化」に位置情報ルーティングを選ぶのは誤り（位置情報は地理での振り分け）。
- インバウンドとアウトバウンドの取り違え。

### 1.3 ロードバランシング

#### キーワード
ALB、NLB、GWLB、クロスゾーン負荷分散、送信元 IP の保持、プロキシプロトコル、TLS 終端

#### 内容詳細

| 項目 | ALB | NLB | GWLB |
|---|---|---|---|
| レイヤー | 7（HTTP/HTTPS/gRPC） | 4（TCP/UDP/TLS） | 3（IP パケット） |
| 主な機能 | パス・ホスト・ヘッダーでの振り分け、WAF 連携、認証 | 静的 IP（Elastic IP）、超低遅延、送信元 IP の保持 | サードパーティのアプライアンスへの透過的な分散 |
| 典型的な用途 | Web アプリ、マイクロサービス | 独自 TCP プロトコル、固定 IP が必要な公開 | 次世代ファイアウォール、IDS/IPS |

- **GWLB** は GENEVE（UDP 6081）でカプセル化してアプライアンスへ渡す。VPC のルートテーブルで GWLB エンドポイントを次ホップにする。
- **NLB の送信元 IP**：インスタンス ID ターゲットでは既定で保持される。IP ターゲットではターゲットグループの設定やプロキシプロトコル v2 で扱う。
- **ALB** では X-Forwarded-For ヘッダーでクライアント IP を渡す。
- **クロスゾーン負荷分散**：ALB は既定で有効、NLB と GWLB は既定で無効。NLB で有効にすると AZ 間のデータ転送料金が発生する点に注意。

#### ひっかけ
- 「URL パスで振り分け」「WAF を関連付けたい」に NLB を選ぶのは誤り。
- ファイアウォールアプライアンスを NLB の背後に置く構成は、透過性とスケールの面で GWLB に劣る。

### 1.4 ログ記録とモニタリングの要件

#### キーワード
VPC フローログ、Transit Gateway フローログ、トラフィックミラーリング、Route 53 Resolver クエリログ、CloudWatch、CloudTrail、ELB アクセスログ

#### 内容詳細

| 目的 | サービス |
|---|---|
| 通信のメタデータ（送信元・宛先・ポート・許可／拒否） | VPC フローログ |
| Transit Gateway を通る通信（アタッチメント単位） | Transit Gateway フローログ |
| パケットのペイロードまで分析 | VPC トラフィックミラーリング |
| DNS クエリの記録 | Route 53 Resolver クエリログ |
| API 操作（誰が何を変更したか） | AWS CloudTrail |
| 指標の監視・アラーム | Amazon CloudWatch |
| HTTP リクエスト単位の記録 | ELB アクセスログ、CloudFront ログ |

- **VPC フローログが記録しない通信**：Amazon 提供 DNS への通信、インスタンスメタデータ（169.254.169.254）、Amazon Time Sync Service、DHCP、Windows のライセンス認証など。
- フローログの出力先は CloudWatch Logs、S3、Kinesis Data Firehose。S3 には Parquet 形式や時間単位のパーティションで出力でき、Athena で分析しやすい。
- カスタム形式で、vpc-id、subnet-id、tcp-flags、pkt-srcaddr／pkt-dstaddr（NAT 経由の元の IP）などのフィールドを追加できる。

#### ひっかけ
- 「DNS の問い合わせがフローログに出ない」→ 仕様。クエリログを使う。
- ペイロードの分析にフローログを選ぶのは誤り。

### 1.5 オンプレミスと AWS 間の接続設計

#### キーワード
AWS Direct Connect（専用接続／ホスト型接続）、仮想インターフェイス（プライベート／パブリック／トランジット）、Direct Connect ゲートウェイ、LAG、Site-to-Site VPN、BGP、AS_PATH、BGP コミュニティ

#### 内容詳細

**仮想インターフェイス（VIF）の使い分け**

| VIF | 接続先 | 用途 |
|---|---|---|
| プライベート VIF | 仮想プライベートゲートウェイ（VGW）または Direct Connect ゲートウェイ | VPC へのプライベート接続 |
| トランジット VIF | Direct Connect ゲートウェイ経由で Transit Gateway | 多数の VPC への接続 |
| パブリック VIF | AWS のパブリックエンドポイント | S3 などパブリックなサービス、VPN over DX |

- **Direct Connect ゲートウェイ**はグローバルなリソースで、複数リージョンの VGW や Transit Gateway と関連付けられる。
- **可用性の設計**：最高の回復性には、複数のロケーションで、それぞれ複数の接続を持つ構成。コスト重視なら Site-to-Site VPN を予備経路にする。
- **VGW で同じプレフィックスを Direct Connect と VPN の両方から学習した場合、AWS は Direct Connect を優先**する。
- **経路の優先制御**
  - オンプレミス → AWS：オンプレミス側のルーターでローカルプリファレンスなどを設定。
  - AWS → オンプレミス：オンプレミスから広告するルートの AS_PATH プリペンド、またはローカルプリファレンスの BGP コミュニティ（7224:7100 低／7224:7200 中／7224:7300 高）で制御。より長いプレフィックス（ロンゲストマッチ）が最優先される点にも注意。
- **Site-to-Site VPN**：1 接続あたり 2 本のトンネル（異なる AZ のエンドポイント）。静的ルーティングと動的ルーティング（BGP）がある。Transit Gateway に接続する場合は**アクセラレーテッド VPN**（Global Accelerator 経由）も選べる。

#### ひっかけ
- オンプレミス側のローカルプリファレンスで「AWS からの戻り経路」を制御しようとするのは誤り。
- VPC ごとにプライベート VIF を増やす構成は、VPC 数が多いと管理と上限の面で不利。

### 1.6 マルチアカウント・マルチリージョン・マルチ VPC の接続設計

#### キーワード
VPC ピアリング、AWS Transit Gateway、Transit Gateway ピアリング、AWS Cloud WAN、AWS PrivateLink、VPC 共有、AWS RAM

#### 内容詳細

| 方式 | 推移的ルーティング | CIDR 重複 | 特徴 |
|---|---|---|---|
| VPC ピアリング | なし | 不可 | 1 対 1。帯域の上限やアタッチメント料金がない。少数の VPC 向け |
| Transit Gateway | あり | 不可 | ハブ＆スポーク。ルートテーブルでセグメント分離 |
| Cloud WAN | あり | 不可 | コアネットワークポリシーでグローバルに宣言的に管理 |
| PrivateLink | （サービス単位） | 可 | 事業者が NLB/GWLB の背後のサービスをエンドポイントサービスとして公開 |
| VPC 共有 | ―（同じ VPC） | ― | 所有者がサブネットを RAM で共有、参加者はリソースだけ管理 |

- **Transit Gateway のリージョン間ピアリング**は動的なルート伝播をサポートしないため、静的ルートで設定する。
- **セグメント分離**：アタッチメントごとに関連付けるルートテーブルと伝播先を分け、「本番」「開発」「共有サービス」などを分ける。
- **共有サービス VPC**（AD、DNS、監視など）を全セグメントから参照させ、セグメント間は通信させない設計が典型。

#### ひっかけ
- 「数百の顧客 VPC」「CIDR の重複」に Transit Gateway を選ぶのは誤り → PrivateLink。
- VPC 共有は「接続」ではなく「同じ VPC の共用」。

---

## 第 2 分野：ネットワーク実装（26%）

### 2.1 オンプレミスと AWS 間の接続の実装

#### キーワード
MACsec、LAG、BFD、BGP MD5 認証、VPN ECMP、プライベート IP VPN、DPD、トンネルオプション

#### 内容詳細
- **MACsec**：対応する速度とロケーションの Direct Connect 専用接続で、レイヤー 2 の暗号化を提供する。
- **LAG（リンクアグリゲーショングループ）**：同じロケーションの複数の接続を束ねて帯域と冗長性を高める（LACP）。最小リンク数を設定すると、稼働リンクが下回った場合に LAG 全体を停止できる。
- **BFD**：Direct Connect の AWS 側では非同期 BFD が自動で有効。オンプレミスのルーターで設定すると、障害を高速に検知してフェイルオーバーを速くできる。
- **VPN の ECMP**：Transit Gateway で VPN ECMP サポートを有効にし、BGP（動的ルーティング）の複数トンネルで同じプレフィックスを広告すると通信を分散できる。**VGW は VPN の ECMP をサポートしない**。
- **プライベート IP VPN**：Direct Connect のトランジット VIF 上で、Transit Gateway とオンプレミス間にプライベート IP の IPsec トンネルを張る。
- **DPD のタイムアウト時の動作**：clear／none／restart。restart にすると AWS 側から IKE を再開する。
- **パブリック VIF**：AWS のパブリックプレフィックスを BGP で受信し、S3 などのパブリックエンドポイントへ Direct Connect 経由で到達する。

### 2.2 複数アカウント・リージョン・VPC 間の接続の実装

#### キーワード
Transit Gateway のルートテーブル、関連付けと伝播、アプライアンスモード、集中型の出口（Egress）、RAM による共有、ピアリングのルート設定

#### 内容詳細
- **Transit Gateway の経路検索**：通信は「送信元アタッチメントが関連付けられたルートテーブル」で検索される。トラブル時はまずここを確認する。
- **アプライアンスモード**：検査用 VPC のアタッチメントで有効にすると、フローごとに同じ AZ のアタッチメントが使われ、ステートフルなアプライアンスで対称なルーティングになる。
- **集中型の出口**：各 VPC のアタッチメントの既定ルートを出口用 VPC に向け、そこで NAT ゲートウェイ→インターネットゲートウェイへ出す。出口用 VPC 側にも戻りのルート（各 VPC の CIDR → Transit Gateway）が必要。
- **VPC ピアリング**：接続の承諾後、双方のルートテーブルに相手 CIDR → ピアリング接続のルートを追加する。セキュリティグループでは、同一リージョンのピアリング先のセキュリティグループを参照できる。
- **Transit Gateway の共有**：AWS RAM で他アカウントや組織と共有し、受けた側がアタッチメントを作成する（自動承諾の設定も可能）。

### 2.3 ハイブリッド・マルチアカウント DNS の実装

#### キーワード
Resolver ルールの RAM 共有、プライベートホストゾーンのクロスアカウント関連付け、インターフェイスエンドポイントのプライベート DNS、DNS の属性

#### 内容詳細
- **集中型 DNS**：ネットワーク（共有サービス）アカウントに Resolver エンドポイントを置き、転送ルールを RAM で各アカウントに共有して各 VPC に関連付ける。
- **インターフェイスエンドポイントのプライベート DNS**：VPC の DNS ホスト名と DNS 解決の属性が有効であることが前提。有効にするとサービスの既定の DNS 名がエンドポイントのプライベート IP に解決される。
- 複数 VPC で 1 つのインターフェイスエンドポイントを共用する場合は、プライベート DNS を無効にしたうえで、サービス名のプライベートホストゾーンを作成して各 VPC に関連付ける、といった構成もある。

### 2.4 ネットワークインフラの自動化と構成

#### キーワード
AWS CloudFormation、StackSets、AWS CDK、Amazon VPC IP Address Manager（IPAM）、プレフィックスリスト

#### 内容詳細
- **CloudFormation StackSets**：複数のアカウントとリージョンに同じテンプレートを展開。Organizations 連携（サービスマネージド）では新しいアカウントへの自動展開も可能。
- **AWS CDK**：TypeScript などで記述し、CloudFormation に合成して展開。コンストラクトとして部品化・共有できる。
- **IPAM**：組織全体の IP アドレスをプールで階層管理し、VPC 作成時に重複しない CIDR を割り当てる。
- **マネージドプレフィックスリスト**：CIDR の集合をまとめてセキュリティグループやルートテーブルで参照でき、RAM で共有も可能。

---

## 第 3 分野：ネットワークの管理と運用（20%）

### 3.1 ルーティングと接続の維持

#### キーワード
BGP の状態、ルート数の上限、Transit Gateway のルート伝播、VPN のトンネル状態、Reachability Analyzer による変更後の検証

#### 内容詳細
- **Direct Connect の VIF で広告できるルート数には上限**があり、超えると BGP セッションがアイドル状態になる。ルートの集約で対処する。
- **新しい VPC に到達できない**ときは、VPC 側のルート、Transit Gateway の送信元側ルートテーブルへの伝播、オンプレミス側への広告の順に確認する。
- **VPN のトンネル断**：DPD の動作、IKE／IPsec のパラメータ、オンプレミス側のアイドルタイムアウトを確認する。CloudWatch の TunnelState で状態を監視できる。
- 経路変更の後は **Reachability Analyzer** を API で実行して、到達性を自動で検証すると安全に運用できる。

### 3.2 トラフィックの監視と分析

#### キーワード
VPC Reachability Analyzer、VPC フローログと Athena、Transit Gateway フローログ、Direct Connect の CloudWatch メトリクス、トラフィックミラーリング

#### 内容詳細

| やりたいこと | ツール |
|---|---|
| 通信できない原因を設定から特定（パケットを送らない） | VPC Reachability Analyzer |
| 拒否された通信の送信元や傾向を集計 | VPC フローログ＋Amazon Athena |
| アタッチメント間の通信量を分析 | Transit Gateway フローログ |
| Direct Connect の使用率・状態を監視 | CloudWatch（ConnectionBpsEgress／Ingress、ConnectionState など） |
| パケットを詳しく分析 | トラフィックミラーリング |

### 3.3 パフォーマンス・信頼性・コストの最適化

#### キーワード
MTU とジャンボフレーム、拡張ネットワーキング（ENA）、プレイスメントグループ、ゲートウェイエンドポイント、AZ ごとの NAT ゲートウェイ、データ転送料金

#### 内容詳細
- **MTU**
  - 同じ VPC 内の通信：対応インスタンスで最大 9001 バイトのジャンボフレーム。
  - インターネットゲートウェイ経由、リージョン間 VPC ピアリング、Site-to-Site VPN を通る通信：1500 バイトが上限。
  - Transit Gateway と Direct Connect では、より大きな MTU を使える場合がある（試験では「VPN を通る区間は大きくできない」ことを押さえる）。
- **プレイスメントグループ**：クラスター（同一 AZ 内で低遅延・高スループット）、パーティション（障害ドメインを分ける）、分散（インスタンスごとに別ハードウェア）。
- **コスト最適化**
  - S3／DynamoDB 宛ては**ゲートウェイエンドポイント**（追加料金なし）で NAT ゲートウェイのデータ処理料金を削減。
  - **AZ ごとに NAT ゲートウェイ**を置き、同じ AZ のルートで使うと、可用性が上がり AZ 間転送料金もかからない。
  - インターフェイスエンドポイントは時間料金とデータ処理料金がかかるため、多数の VPC で使う場合は共有サービス VPC に集約する設計もある。

---

## 第 4 分野：ネットワークのセキュリティ、コンプライアンス、ガバナンス（24%）

### 4.1 セキュリティとコンプライアンス要件を満たすネットワーク機能

#### キーワード
セキュリティグループ、ネットワーク ACL、AWS Network Firewall、Route 53 Resolver DNS Firewall、AWS WAF、AWS Shield Advanced、AWS Firewall Manager、エンドポイントポリシー

#### 内容詳細

| 機能 | 単位 | 状態 | 特徴 |
|---|---|---|---|
| セキュリティグループ | ENI | ステートフル | 許可ルールのみ。他の SG を参照可能 |
| ネットワーク ACL | サブネット | ステートレス | 許可と拒否。番号の小さいルールから評価。戻りのエフェメラルポートの許可が必要 |
| Network Firewall | VPC（ファイアウォールエンドポイント） | ステートフル／ステートレス | ドメインリスト、Suricata 互換ルール、IPS |
| DNS Firewall | VPC の DNS クエリ | ― | ドメインリストで許可／ブロック。DNS 経由の持ち出し対策 |
| AWS WAF | CloudFront、ALB、API Gateway など | ― | レイヤー 7 の攻撃対策、レートベースルール |
| Shield Advanced | 保護対象リソース | ― | SRT による支援、DDoS に起因するスケーリング費用の保護 |

- **Firewall Manager**：Organizations と連携し、WAF、Shield Advanced、セキュリティグループ、Network Firewall、DNS Firewall のポリシーを組織全体に一元適用。新しいアカウントやリソースにも自動適用できる。
- **VPC エンドポイントの多層制御**：エンドポイントポリシーで「どのバケットに行けるか」を絞り、バケットポリシーの aws:SourceVpce／aws:SourceVpc で「どこから来たか」を絞る。エンドポイント経由ではパブリック IP を使わないため、aws:SourceIp では識別できない。

### 4.2 監視とログによるセキュリティの検証と監査

#### キーワード
Network Access Analyzer、AWS Config マネージドルール、AWS CloudTrail、Amazon GuardDuty、VPC フローログ

#### 内容詳細
- **Network Access Analyzer**：「インターネットからデータベース層へ」などのアクセススコープを定義し、意図しないネットワークパスを設定から検出する。定期監査向け。
- **AWS Config**：VPC のフローログが有効か、セキュリティグループで制限なしの SSH が許可されていないか、などをマネージドルールで継続的に評価。自動修復も可能。
- **CloudTrail**：ネットワーク構成を変更した API 呼び出し（ユーザー、日時、内容）を記録。
- **GuardDuty**：VPC フローログ、DNS ログ、CloudTrail を分析し、マイニング関連や悪性 IP との通信などの脅威を検出。基本的な検出にエージェントは不要。

### 4.3 データと通信の機密性の確保

#### キーワード
MACsec、IPsec（Site-to-Site VPN）、TLS、AWS Certificate Manager（ACM）、CloudFront のプロトコルポリシー、オリジンアクセスコントロール（OAC）

#### 内容詳細

| 区間 | 暗号化の方法 |
|---|---|
| オンプレミス ↔ Direct Connect デバイス（L2） | MACsec |
| オンプレミス ↔ VGW／Transit Gateway（L3） | Site-to-Site VPN（IPsec）、Direct Connect 上ではプライベート IP VPN やパブリック VIF 上の VPN |
| クライアント ↔ ロードバランサー | ALB の HTTPS リスナー、NLB の TLS リスナー（ACM の証明書） |
| ビューワー ↔ CloudFront ↔ オリジン | ビューワープロトコルポリシー（HTTPS のみ／リダイレクト）＋オリジンプロトコルポリシー（HTTPS のみ） |

- **ACM** が発行した証明書は、ELB や CloudFront に関連付けて使う場合、更新が自動で行われる。
- **OAC**：CloudFront が署名付きリクエストで S3 にアクセスし、バケットポリシーでそのディストリビューションからのアクセスだけを許可。ブロックパブリックアクセスを有効にしたまま運用できる。

---

## 直前チェック：よく出るひっかけ

- [ ] VPC ピアリングは推移的ではない（ピア先の IGW、NAT ゲートウェイ、VPN も経由できない）
- [ ] CIDR 重複時の接続は PrivateLink
- [ ] Resolver：オンプレミス→AWS はインバウンド、AWS→オンプレミスはアウトバウンド
- [ ] VGW は VPN の ECMP をサポートしない（Transit Gateway は BGP の VPN で ECMP 可）
- [ ] Transit Gateway のピアリングは静的ルート
- [ ] ステートフル検査の非対称ルーティングはアプライアンスモードで解消
- [ ] フローログは DNS（Amazon 提供）やメタデータへの通信を記録しない
- [ ] ネットワーク ACL はステートレス、セキュリティグループはステートフル
- [ ] L2 暗号化は MACsec、L3 は IPsec
- [ ] ドメイン名で通信を制限するなら Network Firewall（HTTP/TLS）か DNS Firewall（DNS）
- [ ] 組織全体への一元適用は Firewall Manager、StackSets、RAM、IPAM
- [ ] ジャンボフレーム（9001）は VPC 内のみ。IGW・リージョン間ピアリング・VPN は 1500

---

## 参考資料

**公式（試験）**
- AWS Certified Advanced Networking - Specialty 認定ページ：https://aws.amazon.com/certification/certified-advanced-networking-specialty/
- 試験ガイド（ANS-C01）：https://docs.aws.amazon.com/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01.html
- 試験ガイド 第 1 分野：https://docs.aws.amazon.com/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01-domain1.html
- 試験ガイド 第 2 分野：https://docs.aws.amazon.com/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01-domain2.html
- 試験ガイド 第 3 分野：https://docs.aws.amazon.com/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01-domain3.html
- 試験ガイド 第 4 分野：https://docs.aws.amazon.com/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01-domain4.html
- 試験ガイド（日本語 PDF）：https://docs.aws.amazon.com/ja_jp/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01.pdf

**公式（サービスドキュメント）**
- Amazon VPC ユーザーガイド：https://docs.aws.amazon.com/vpc/latest/userguide/
- Amazon VPC Transit Gateways：https://docs.aws.amazon.com/vpc/latest/tgw/
- AWS Direct Connect ユーザーガイド：https://docs.aws.amazon.com/directconnect/latest/UserGuide/
- AWS Site-to-Site VPN ユーザーガイド：https://docs.aws.amazon.com/vpn/latest/s2svpn/
- Amazon Route 53 デベロッパーガイド：https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/
- Elastic Load Balancing：https://docs.aws.amazon.com/elasticloadbalancing/
- AWS Network Firewall：https://docs.aws.amazon.com/network-firewall/latest/developerguide/
- AWS Global Accelerator：https://docs.aws.amazon.com/global-accelerator/latest/dg/
- Amazon CloudFront デベロッパーガイド：https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/
- AWS PrivateLink：https://docs.aws.amazon.com/vpc/latest/privatelink/

<button id="scroll-top-btn" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="ページトップに戻る" title="ページトップに戻る" style="position:fixed;bottom:24px;right:24px;width:44px;height:44px;border-radius:50%;background:#0b5f6e;color:#fff;border:none;cursor:pointer;font-size:1.1rem;line-height:1;opacity:0;visibility:hidden;transition:opacity 0.25s,visibility 0.25s;z-index:900;box-shadow:0 2px 8px rgba(0,0,0,0.2);">↑</button>

<script>
(function(){
  var btn = document.getElementById('scroll-top-btn');
  window.addEventListener('scroll', function(){
    if (window.scrollY > 300) { btn.style.opacity = '1'; btn.style.visibility = 'visible'; }
    else { btn.style.opacity = '0'; btn.style.visibility = 'hidden'; }
  }, { passive: true });
})();
</script>
