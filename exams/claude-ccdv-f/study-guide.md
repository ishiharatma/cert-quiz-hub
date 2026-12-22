---
layout: default
title: Claude Certified Developer – Foundations (CCDV-F) 学習ガイド
---

{% include scroll-top.html %}

<div style="margin-bottom:1.5rem;">
  <a href="index.html" style="display:inline-flex;align-items:center;gap:4px;font-size:0.9rem;color:#586069;text-decoration:none;" onmouseover="this.style.color='#8f4029'" onmouseout="this.style.color='#586069'">← 試験トップに戻る</a>
</div>

# Claude Certified Developer – Foundations (CCDV-F) 学習ガイド

> 本ドキュメントは、Anthropic の公式試験ガイド「Claude Certified Developer – Foundations Exam Guide（Version 1.1／2026年12月7日発効）」と、Claude Developer Platform・Claude Code・Model Context Protocol の公式ドキュメントをもとに、学習用にまとめた非公式資料です。API のパラメーター名や製品の挙動は変更されることがあります。最新・正確な情報は必ず公式ドキュメントをご確認ください。

## 目次

- [試験概要](#試験概要)
- [出題範囲と配点](#出題範囲と配点)
- [この試験の「解き方」：判断原則 10 か条](#この試験の解き方判断原則-10-か条)
- [第 1 分野：エージェントとワークフロー（17%）](#第-1-分野エージェントとワークフロー17)
- [第 2 分野：アプリケーションと統合（20%）](#第-2-分野アプリケーションと統合20)
- [第 3 分野：Claude Code（8%）](#第-3-分野claude-code8)
- [第 4 分野：評価・テスト・デバッグ（10%）](#第-4-分野評価テストデバッグ10)
- [第 5 分野：モデル選択と最適化（12%）](#第-5-分野モデル選択と最適化12)
- [第 6 分野：プロンプトとコンテキストエンジニアリング（15%）](#第-6-分野プロンプトとコンテキストエンジニアリング15)
- [第 7 分野：セキュリティと安全性（8%）](#第-7-分野セキュリティと安全性8)
- [第 8 分野：ツールと MCP（10%）](#第-8-分野ツールと-mcp10)
- [コード・ログ・設定の読み解き（診断演習）](#reading-code-and-logs)
- [サンプル問題から読み取れる出題パターン](#サンプル問題から読み取れる出題パターン)
- [試験ポリシー（受験手続き・再受験・更新）](#試験ポリシー受験手続き再受験更新)
- [参考資料](#参考資料)

---

## 試験概要

Claude Certified Developer – Foundations（CCDV-F）は、**Claude を使って本番品質のアプリケーション、エージェント、ワークフローを構築・提供できること**を検証する認定です。Messages API と SDK で Claude をアプリに組み込み、Claude Agent SDK でエージェントを作り、Claude Code でコードベースを改修・拡張する開発者が対象です。

認定者に求められるのは、要件から「動いて出荷できるソフトウェア」までを導く判断力です。具体的には次の領域です。

1. ワークフロー型とエージェント型のアーキテクチャの選択、Agent SDK のエージェント・ハーネス・フックの構築
2. Messages API と SDK による統合（ツール使用、ストリーミング、構造化出力、プロンプトキャッシュ、バッチ処理、エラー処理）
3. Claude Code の運用と拡張（設定の優先順位、権限モード、Skills、プラグイン、フック、サブエージェント）
4. 評価の構築（人手ラベルで校正した LLM-as-judge、ゴールデンセット）とトレースからの障害診断
5. モデルティアと思考オプションの選択、キャッシュ・バッチ・トークン予算によるコストと遅延の最適化
6. プロンプトとコンテキストの設計（挙動の制御、ドリフト防止、出力パースの堅牢化、文書へのグラウンディング）
7. 多層的で決定論的なガードレール、最小権限、認証情報の正しい扱いによるプロンプトインジェクション対策
8. カスタムツールと MCP サーバーの構築、組み込みツール・カスタムツール・Skills・MCP の使い分け

| 項目 | 内容 |
|---|---|
| 認定名 | Claude Certified Developer – Foundations |
| 試験コード | CCDV-F |
| 問題数 | 70 問（採点対象 60 問＋採点対象外 10 問。採点対象外の問題は識別できない） |
| 出題形式 | シナリオベースの選択式。各問題に「いくつ選ぶか」が明記される |
| 試験時間 | 120 分 |
| 実施方法 | 監督付き（オンライン監督 OnVUE／テストセンター） |
| 受験資格 | なし |
| 合格スコア | スケールスコア 720（100〜1,000） |
| 受験料 | 125 米ドル |
| 有効期間 | 認定日から 12 か月 |
| 結果 | 合否＋スケールスコア。分野別の正答率もスコアレポートに表示（合否判定には使われない） |

### 対象となる受験者

- ソフトウェアエンジニア、AI/ML エンジニア、フルスタック／バックエンド開発者、ソリューションエンジニア
- 想定経験：ソフトウェア開発 1〜5 年、Claude を使った実務経験 6 か月以上
- Python または TypeScript、REST API、JSON、CLI に習熟し、LLM の基礎、エージェント、コンテキスト管理、MCP を理解している
- Claude Developer Platform（Messages API、Claude Agent SDK、Claude Managed Agents）、Claude Code（CLI、デスクトップ、IDE、Web、モバイル）、Model Context Protocol を日常的に使う
- Git・GitHub Actions などの CI/CD や SDLC、制約の厳しい企業 IT 環境での開発に慣れている

### 試験の性質（重要）

公式ガイドのサンプル問題は、いずれも「**不具合の症状と実装の説明から、原因に直接効く修正を 1 つ選ぶ**」形式です。誤答には次のような「症状を和らげるだけの対処」が並びます。

- 上限を上げる（max_tokens を増やす、タイムアウトを延ばす）
- 方式ごと変える（ストリーミングをやめる、モデルを替える）
- 再試行する（決定的な失敗を一時的な失敗として扱う）
- プロンプトで念押しする（決定論的に強制すべきことを確率的な指示で済ませる）

「**原因はどこにあるか（統合層か、モデル出力か、設定か）**」を先に特定してから選択肢を見る癖をつけてください。

公式ガイドの出題範囲には、「失敗しているコードとそのエラー出力の分析」「トレースからの障害診断」が含まれます。エラーコードや用語の意味を覚えるだけでは足りません。数行のコード、ログ、設定ファイルを読み、**どの行が原因か**を言い当てる練習が必要です。[コード・ログ・設定の読み解き](#reading-code-and-logs)の章で、読む手順と典型的な不具合をまとめています。

---

## 出題範囲と配点

| 分野 | 内容 | 配点 |
|---|---|---|
| 1 | エージェントとワークフロー（Agents and Workflows） | 17% |
| 2 | アプリケーションと統合（Applications and Integration） | 20% |
| 3 | Claude Code | 8% |
| 4 | 評価・テスト・デバッグ（Eval, Testing, and Debugging） | 10% |
| 5 | モデル選択と最適化（Model Selection and Optimization） | 12% |
| 6 | プロンプトとコンテキストエンジニアリング（Prompt and Context Engineering） | 15% |
| 7 | セキュリティと安全性（Security and Safety） | 8% |
| 8 | ツールと MCP（Tools and MCP） | 10% |

配点は公式試験ガイド Version 1.1（2026年12月7日発効）の「Exam Content Outline (Blueprint)」によります。それ以前に配布されていた版（同じく「Version 1.1」と表記され、発効が「November 2026」のもの）は 53 問で、第 2 分野 33.1%、第 3 分野 3.1% など配点が大きく異なります。古い情報源や旧版の PDF の配点と混同しないでください。

第 2 分野（20%）と第 1 分野（17%）で全体の約 4 割を占めます。第 6 分野（15%）を加えた上位 3 分野で過半数です。

---

## この試験の「解き方」：判断原則 10 か条

公式ガイドの記述とサンプル問題の解説から読み取れる判断の軸です。

1. **最も単純で要件を満たす構成を選ぶ**：単発の分類・抽出は 1 回の API 呼び出し。手順が決まっていればワークフロー。範囲が読めない探索だけがエージェント。
2. **必ず実行させたいことはフックや権限で強制する**：プロンプトの指示はモデルの裁量に残る。「決定論的に」「敵対的な指示の下でも」とあればフック・拒否ルール・最小権限。
3. **終了・停止のシグナルを正しく読む**：ストリーミングの終端は `message_stop`、停止理由は `message_delta` の `stop_reason`。`max_tokens` は不完全、`tool_use` はループ継続、`pause_turn` は再送で継続。
4. **エラーは種類で扱いを分ける**：429・529・タイムアウトは待機して再試行（429 は `retry-after` を尊重）。400 は再試行せず要求を直す。
5. **キャッシュは接頭部の完全一致**：変わらないもの → 時々変わるもの → 毎回変わるもの、の順に並べ、変化の頻度ごとにブレークポイントを置く。
6. **ツールの直し方はツール定義で**：スキーマ、列挙、説明文、例、構造化されたエラー。システムプロンプトの一般論より、ツールに付いた具体的な説明が効く。
7. **ツールの結果は最小限で実用的に**：生データを全部返さず、判断に必要な項目に絞る。例外を握りつぶさず `is_error` で返す。
8. **評価は人手ラベルとゴールデンセットで裏付ける**：LLM-as-judge は人手ラベルとの一致率で校正。変更は前後で同じ評価セットを回して回帰を確認。
9. **信頼できない入力はデータとして扱い、能力を絞る**：外部コンテンツを読むエージェントには最小権限、送信先の制限、重大操作の人による承認を組み合わせる。
10. **鍵はサーバー側に、範囲は最小に**：API キーをクライアントに埋め込まない。環境ごと・ワークスペースごとに分け、ローテーションと監視を行う。

---

## 第 1 分野：エージェントとワークフロー（17%）

### 1.1 アーキテクチャと実行環境の選択（Architecture and Runtime Selection）

業務要件、誤りの許容度、監査要件から、ワークフローとエージェントのどちらが適するかを判断します。

| 観点 | ワークフロー（コードが制御） | エージェント（モデルが制御） |
|---|---|---|
| 手順 | 事前に確定している | 事前に決めきれない |
| 予測可能性・監査性 | 高い（各ステップを記録しやすい） | 低め（経路が実行ごとに変わる） |
| 誤りの許容度 | 低い業務に向く | 回復手段（テスト、レビュー、ロールバック）があること |
| コスト・遅延 | 小さい | 大きい |

エージェントを選ぶ前に、次の 4 点をすべて満たすか確認します。

- **複雑さ**：多段で、事前に仕様化しにくいか
- **価値**：コストと遅延の増加に見合うか
- **実現性**：Claude が得意とする種類の作業か
- **誤りのコスト**：誤りを検出・回復できるか

#### オーケストレーターとサブエージェント

- オーケストレーターが作業を分割し、サブエージェントが**独立したコンテキスト**で読み取りや調査を行い、**結論だけ**を返す
- 利点はコンテキストの分離。サブエージェントが生ログや全文を返すと利点が失われる
- サブエージェントには役割に必要なツールだけを与える

#### 実行環境

| 選択肢 | 向いている状況 |
|---|---|
| セルフホストのハーネス（Messages API の自前ループ、Tool Runner、Claude Agent SDK） | 自社インフラ内での実行、独自の制御フロー、既存基盤との統合が必要 |
| マネージドなエージェントランタイム（Claude Managed Agents） | ループとセッションごとの隔離された実行環境を Anthropic に任せたい、運用人員が少ない |

**Claude Agent SDK** は Claude Code のハーネスをライブラリ化したもので、ファイル操作、Bash、検索などの組み込みツール、エージェントループ、コンテキスト管理、フック、サブエージェント、権限、セッションを備えます。実行環境は利用者がホストします。

### 1.2 Agent SDK の構築とフック（Agent SDK Construction and Hooks）

**必ず実行させたい処理や、絶対に実行させたくない処理は、モデルの裁量ではなくフックで決定論的に実現する**のが中心テーマです。

| フック | 発火のタイミング | 典型的な用途 |
|---|---|---|
| PreToolUse | ツールの実行前 | 危険な操作のブロック、前提条件の検査、入力の検証 |
| PostToolUse | ツールの実行後 | フォーマッタやリンターの実行、結果の記録 |
| UserPromptSubmit | ユーザー入力の受付時 | 入力の検査、コンテキストの追加 |
| Stop | エージェントの応答終了時 | 完了条件の確認 |

- 「実行前に防ぐ」なら PreToolUse。PostToolUse は実行後なので防止にはならない
- 役割上不要な能力は、プロンプトで禁じるのではなく**ツールを与えない**（サブエージェントの使用可能ツールを限定する）

#### フックの終了コードと matcher {#hook-exit-codes}

| 終了コード | 挙動 |
|---|---|
| 0 | 成功。処理を続ける（標準出力の JSON があれば反映。何も出力しないことは「承認」を意味しない） |
| **2** | **ブロック**。PreToolUse ならツールを実行せず、標準エラーの内容を Claude に伝える |
| 1 などそのほか | ブロックしないエラー。**ツールはそのまま実行される** |

- 「検知のメッセージは出るのに止まらない」場合は、`exit 1` になっていないかを最初に確認する
- JSON で返す場合は、`hookSpecificOutput` の中に `permissionDecision: "deny"` と理由を入れる
- matcher は、英数字・`_`・縦棒だけなら**ツール名の完全一致**、ほかの記号を含むと正規表現として扱われる。MCP サーバーの全ツールを対象にするには `mcp__github__.*` と書く。`mcp__github` だけではどのツールにも一致しない
- イベント名は大文字と小文字を区別する（`PreToolUse`）

#### サブエージェントに渡るもの、渡らないもの

| 渡る | 渡らない |
|---|---|
| サブエージェント自身のシステムプロンプト、呼び出し時のプロンプト | 親の会話の履歴、親が読んだファイルの内容 |
| プロジェクトの CLAUDE.md、許可されたツールの定義 | 親のシステムプロンプト |

「さっきのバグを直して」では伝わりません。対象のファイル、エラー、決定事項を、呼び出し時のプロンプトに書いて渡します（会話を引き継ぐ fork を除く）。

#### 自作ループの基本形

```
応答を受け取る
  stop_reason == "tool_use"  → ツールを実行し、tool_result を user メッセージで返して次の呼び出しへ
  stop_reason == "end_turn"  → 終了
  stop_reason == "max_tokens"→ 不完全。上限の見直しや分割を検討
  stop_reason == "pause_turn"→ 応答をそのまま会話に加えて再送し、続きを実行させる
  stop_reason == "refusal"   → 拒否。専用の処理へ（再送のループに入れない）
```

ループを続ける条件は「`end_turn` 以外」ではなく「**`tool_use` のとき**」と書きます。前者では、`max_tokens` や `refusal` でもツールの結果を返そうとして、空の `user` メッセージを送る不具合になります。

最初の text ブロックだけを読んで終える、`stop_reason` を見ない、といった実装は典型的な不具合です。

### 1.3 エージェントパターンの診断（Agent Pattern Diagnosis）

トレースから「欠けている・誤って使われているパターン」を特定します。

| 症状 | 欠けているパターン | 修正 |
|---|---|---|
| 同じツール呼び出しを繰り返して止まらない | ループの終了条件 | 反復の上限、同一呼び出しの検出、結果で「該当なし」を明示 |
| オーケストレーターが後半で指示を見落とす | サブエージェントの分離 | サブエージェントは結論と根拠の参照だけを返す |
| セッションをまたぐと前回の決定を忘れる | メモリ | 決定事項や進捗をファイルなどに書き出し、次回に読み込む |
| 長時間の実行で初期条件を無視し始める | コンテキストウィンドウの管理 | 古いツール結果の整理、要約（コンパクション） |

---

## 第 2 分野：アプリケーションと統合（20%）

### 2.1 Messages API の仕組み（Messages API Mechanics）

#### メッセージの構造

- `system`：運用者の指示。`messages`：`user` と `assistant` の履歴
- Messages API は基本的にステートレス。会話を続けるには履歴をアプリ側で保持し、毎回送る

#### ツール使用

- モデルが `tool_use` ブロックを返す → アプリがツールを実行 → 次の `user` メッセージで `tool_result`（`tool_use_id` で対応付け）を返す
- 1 回の応答に複数の `tool_use` がある（並列呼び出し）場合は、**すべての `tool_result` を 1 つの `user` メッセージにまとめて返す**。分けて返すと並列呼び出しをしなくなる
- ツールが失敗したら、結果を捨てずに `is_error: true` を付けて内容を返す

#### assistant メッセージを追加する場所 {#where-to-append-assistant}

ツールを使う会話では、履歴に**必ず次の順序**で追加します。

```python
res = client.messages.create(model=MODEL, max_tokens=4096, tools=tools, messages=messages)

while res.stop_reason == "tool_use":
    # (1) モデルの応答を、contentごと変更せずに追加する
    messages.append({"role": "assistant", "content": res.content})

    # (2) すべてのtool_useに対するtool_resultを、1つのuserメッセージで返す
    results = [
        {"type": "tool_result", "tool_use_id": b.id, "content": run_tool(b.name, b.input)}
        for b in res.content if b.type == "tool_use"
    ]
    messages.append({"role": "user", "content": results})

    # (3) 同じtoolsで再度呼び出す
    res = client.messages.create(model=MODEL, max_tokens=4096, tools=tools, messages=messages)
```

| よくある誤り | 起きること |
|---|---|
| (1) を忘れ、`tool_result` だけを追加する | 対応する `tool_use` がないため 400 エラー |
| `res.content[0].text` だけを assistant として保存する | `tool_use` が履歴から消えて 400 エラー |
| `tool_use` が複数あるのに、最初の 1 件しか返さない | `tool_use ids were found without tool_result blocks immediately after` の 400 エラー |
| `tool_use` と `tool_result` の間に、別のメッセージを挟む | 同上 |
| `tool_result` を `assistant` や `tool` ロールで送る | 誤り。`tool_result` は `user` メッセージに入れる（`tool` というロールはない） |
| 同じ `user` メッセージで、テキストを `tool_result` より**前**に置く | 400 エラー。`tool_result` を先頭に並べ、テキストは後ろに置く |
| `tool_result` の後ろに、毎回「結果を使って答えて」などのテキストを足す | モデルが自分の番を終え、空の `end_turn` を返すことがある。`tool_result` だけを返す |

#### コンテンツブロック（message block）の種類 {#content-blocks}

`content` は**型の異なるブロックの配列**です。`content[0]` が `text` とは限らないため、位置ではなく `type` で選びます。

| ブロック | 現れる場所 | 意味と扱い |
|---|---|---|
| `text` | 両方 | 本文 |
| `thinking` | assistant | 思考。本文より前に現れる。ツールを使う会話では変更せずに返す |
| `tool_use` | assistant | **アプリが実行する**ツールの呼び出し。`tool_result` を返す |
| `tool_result` | user | ツールの結果。`tool_use_id` で対応付ける |
| `server_tool_use` と `web_search_tool_result` など | assistant | Anthropic が実行したツールの呼び出しと結果。アプリは結果を返さない |
| `mcp_tool_use` / `mcp_tool_result` | assistant | MCP コネクタが実行したツールの呼び出しと結果。アプリは結果を返さない |
| `image` / `document` | user | 画像／PDF やテキストの文書 |

出典：Anthropic「[Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)」「[Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)」（2026年12月22日確認）

#### クライアントツールとサーバーツール {#client-vs-server-tools}

ツールは「**コードがどこで実行されるか**」で 2 種類に分かれます。名前や定義の作り手ではなく、実行場所で区別するのがポイントです。

| 観点 | クライアントツール | サーバーツール |
|---|---|---|
| 例 | 自作のツール（`input_schema` を自分で定義）、Anthropic がスキーマを定義したツール（`bash`、`text_editor`、computer use、memory など） | `web_search`、`web_fetch`、`code_execution`、`tool_search`、MCP コネクタなど |
| 実行場所 | **自分のアプリケーション**（自社の環境） | **Anthropic のインフラ**（サーバー側のループで API が実行） |
| モデルの出力 | `tool_use` ブロック（ID は `toolu_` で始まる） | `server_tool_use` ブロック（ID は `srvtoolu_` で始まる）と、その結果ブロック（`web_search_tool_result` など） |
| `stop_reason` | `tool_use`（アプリの実行待ち） | 通常は結果込みで `end_turn` などに進む。長いターンは `pause_turn` |
| `tool_result` を返すのは | **アプリ**。次の `user` メッセージで `tool_use_id` を付けて返す | **誰も返さない**。結果ブロックは API が同じ応答の中に入れる |
| ハンドラーの実装 | 必要（実行・エラー処理・承認） | 不要。ツール定義を `tools` に入れるだけ |

**押さえるべき注意点**

- **「Anthropic 提供」＝「サーバーで実行」ではない**：`bash` や `text_editor`、computer use、memory は Anthropic がスキーマを定義し、モデルもその形式で訓練されていますが、実行するのはアプリです。`tool_result` もアプリが返します。
- **`pause_turn` はサーバーツール特有の停止理由**：サーバー側のループが反復上限（既定はリクエストあたり 10 回）に達すると、ターンが途中で一時停止します。続けるには、応答の `content` を**変更せずに** `assistant` メッセージとして追加し、**同じ `tools`** で再送します。「続けて」などの `user` メッセージは足しません。`container` が返っていればその ID も送り返します（送らないと新しいコンテナになり、それまでのファイルが失われる）。一時停止は繰り返し起こり得るので、再送の回数に上限を設けます。
- **クライアントツールの実行待ちで `pause_turn` になることはない**：アプリが実行すべきツールがあるときは必ず `tool_use` で止まります。
- **サーバーツールとクライアントツールが同じ並列呼び出しに含まれた場合**：API はサーバーツールを実行せずに `stop_reason: "tool_use"` で返します。応答には結果ブロックのない `server_tool_use` が残ります（これ以外の目印はない）。アプリはクライアントツールを実行し、**`tool_result` ブロックだけ**を含む `user` メッセージを同じ `tools` で送ります。API は次のリクエストの冒頭で保留中のサーバーツールを実行し、その結果ブロックから応答を始めます。`tool_result` の後ろにテキストを足すとターンが終わったと見なされ、未解決のサーバーツール呼び出しとして 400 エラーになります。
- **料金**：どちらも通常のトークン課金です。サーバーツールは利用量に応じた追加料金がかかることがあります（例：Web 検索は検索回数ごと）。

出典：Anthropic「[Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)」「[Server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools)」「[Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)」（2026年12月19日確認）

#### ストリーミングのイベント

| イベント | 意味 |
|---|---|
| `message_start` | メッセージの開始 |
| `content_block_start` / `content_block_delta` / `content_block_stop` | **個々のコンテンツブロック**の開始・差分・終了 |
| `message_delta` | `stop_reason` や使用量などメッセージ全体の更新 |
| `message_stop` | **メッセージの終端** |
| `error` | **HTTP 200 を返した後でも届く**エラー（`overloaded_error` など）。SDK の自動再試行の対象外 |
| `ping` | 接続の維持。無視してよい。未知のイベントも無視して続ける |

- ツールの入力は `input_json_delta` の `partial_json` として**文字列の断片**で届く。断片ごとにパースせず、ブロックごとに連結し、`content_block_stop` の後にパースする
- `message_delta` の `usage` は**累計値**。足し合わせずに、最後の値を使う
- HTTP ステータスだけで成否を決めない。`message_stop` まで届いたことを完了の条件にする

`content_block_stop` を応答の終わりとみなすと、複数ブロックの応答が途中で切れます。`stop_reason` を読まないと、上限で切れた応答を完成品として表示してしまいます。

#### 停止理由（stop_reason）

| 値 | 意味と対応 |
|---|---|
| `end_turn` | 正常終了 |
| `max_tokens` | 出力上限で打ち切り。不完全な出力として扱う |
| `stop_sequence` | 指定した停止シーケンスに到達 |
| `tool_use` | ツール呼び出し。結果を返してループを続ける |
| `pause_turn` | サーバーツールを実行するサーバー側ループが反復上限に達した一時停止。応答をそのまま `assistant` として加え、同じ `tools` で再送すると続きを実行（[クライアントツールとサーバーツール](#client-vs-server-tools)を参照） |
| `refusal` | 安全上の理由で応答を拒否。HTTP は 200 で返る。`content` を使う前に必ず確認 |
| `model_context_window_exceeded` | 入力と出力の合計がコンテキストウィンドウに達した。`max_tokens` を上げても解決しない。履歴の要約や整理で入力を減らす |
| `schema_enforcement_failed` | 構造化出力や strict ツールで、スキーマに合う出力を得られなかった（Claude 5.5 より後のモデル。HTTP 200）。応答を破棄し、ツールも実行しない |

- **停止理由は HTTP エラーではない**。上の値はすべて HTTP 200 の応答に含まれるので、例外処理だけでは検知できない
- `max_tokens` で止まった応答の `tool_use` は、入力が途中で切れている可能性がある。**ブロックの有無ではなく `stop_reason` で判断**し、実行せずに `max_tokens` を上げて要求し直す

#### その他の機能

- **ビジョン**：`image` ブロックで画像を渡す
- **思考（thinking）**：現行モデルでは適応型思考（adaptive thinking）と `effort` で深さを制御。思考に使うトークンも出力トークンとして `max_tokens` に含まれる。`budget_tokens` を使う拡張思考との違いは [5.1](#thinking-modes) を参照
- **構造化出力**：JSON スキーマで応答の形式を制約する。ツール定義に `strict: true` を付けると、ツールの入力をスキーマどおりにできる
- **リアルタイムとバッチの選択**：即時性が要らない大量処理は Message Batches API（非同期・割安）。結果の順序は保証されないため `custom_id` で照合する

### 2.2 アプリケーション境界とサーフェスの挙動（Application Boundary and Surface Behavior）

- **運用者の指示はシステムプロンプト、エンドユーザーの入力は user メッセージ**に入れる。ユーザー入力をシステムプロンプトに連結すると、入力が運用者の指示として扱われる
- **モデルに送った情報は応答に現れ得る**。境界を越えてよい情報（その利用者に開示してよい情報）だけを送る。プロンプトで「出すな」と言うのは保証にならない
- **スキーマとセッションの設計**：会話の永続化、端末をまたぐ再開、履歴の保存先を要件から判断する
- 同じモデルでも、claude.ai、Claude Code、API などのサーフェスによって、既定のシステムプロンプトや使えるツールが異なる。指示の解釈も変わり得る

### 2.3 構成と SDLC への統合（Configuration and SDLC Integration）

| 構成要素 | 押さえるポイント |
|---|---|
| モデルのバージョン固定 | 本番はモデル ID を明示して固定。新モデルへの切り替えは回帰評価の後 |
| プロンプトのバージョン管理 | コードと同様に管理し、変更ごとに評価してからデプロイ |
| CLAUDE.md | Claude Code に読ませる指示。共有はリポジトリ、個人はユーザーレベル |
| settings.json | 権限、フック、環境変数などの設定。チーム共有は `.claude/settings.json`、個人のローカル設定は `.claude/settings.local.json`（コミットしない） |
| プラグインの依存関係 | 配布する拡張のバージョンと更新 |
| CI 統合 | ヘッドレスモード（`-p`）と機械可読な出力形式で、GitHub Actions などから実行 |

設定を変更したら、それが開発、CI、本番の**どの環境に効くか**を必ず確認します。

### 2.4 統合の耐障害性（Integration Resilience）

| 状況 | 正しい扱い |
|---|---|
| 400 `invalid_request_error` | 要求の誤り。再試行しても直らないので要求を修正する |
| 401／403 | 認証・権限の問題。再試行ではなく認証情報や権限を確認する |
| 402 `billing_error` | 支払いの問題。再試行しても直らない |
| 404 `not_found_error` | モデル ID やファイル ID の誤り。別のワークスペースのファイルを参照した場合も含む |
| 409 `conflict_error` | リソースの競合。SDK の自動再試行の対象 |
| 413 `request_too_large` | 要求が大きすぎる。入力を減らすか分割する |
| 429 `rate_limit_error` | `retry-after` を尊重して待機・再試行。送信ペースを調整 |
| 500 `api_error` | サーバー側の一時的な不具合。バックオフで再試行 |
| 529 `overloaded_error` | 一時的な過負荷。指数バックオフで再試行し、上限に達したら代替モデルや退避経路へ |
| 504 `timeout_error`／接続のタイムアウト | 長い出力はストリーミングに切り替える |

#### 同じステータスでも原因が違う場合 {#same-status-different-cause}

| 見えているもの | 見分ける手掛かり | 対応 |
|---|---|---|
| 429（流量制限） | `retry-after` がある | 指定された時間だけ待って再試行 |
| 429（利用額の上限） | `retry-after` がなく、`enforced_spend_limit_reached` が付く | 待っても直らない。再試行を止めて通知し、上限を見直す |
| 400（要求の誤り） | 同じ要求で必ず再現する | 要求を直す。モデルを替えるフォールバックの対象にもしない |
| 200 の後の失敗 | ストリーム中の `error` イベント、`message_stop` が来ない | 未完了として扱い、要求し直す |

#### SDK の自動再試行

- 公式 SDK は**既定で 2 回**再試行する（最初の要求を含めて最大 3 回）。対象は接続エラー、タイムアウト、408、409、429、500 以上
- アプリ側で 3 回のループを重ねると、3 × 3 で最大 9 回の要求になる。どちらか一方に任せる（アプリ側で制御するなら `max_retries=0`）
- 待機は `retry-after` に従い、なければ指数バックオフ

#### モデル世代の違いによる 400 エラー

モデルを切り替えた直後に全要求が 400 になったら、要求の仕様の差を疑います。

| 要求の内容 | 400 になるモデル | 置き換え |
|---|---|---|
| 末尾の `assistant` メッセージで書き出しを指定する（プレフィル） | Claude 4.6 以降 | 構造化出力、またはプロンプトでの指示 |
| `thinking` の `budget_tokens` | Claude 4.7 以降 | 適応型思考と `effort` |
| `tool_choice` の `any`／`tool` による強制 | Claude Opus 5.6、Sonnet 5.6 など | `auto` とプロンプトでの条件の指示、または構造化出力 |

出典：Anthropic「[Errors](https://platform.claude.com/docs/en/api/errors)」「[Streaming](https://platform.claude.com/docs/en/build-with-claude/streaming)」（2026年12月22日確認）

#### Files API と複数形式の取り込み

- 一度アップロードしたファイルを `file_id` で何度も参照できる
- 参照するブロックの種類をファイルの形式に合わせる：PDF・テキストは `document`、画像は `image`
- ファイルは、アップロードに使った API キーのワークスペースに属する。環境ごとにワークスペースを分けているなら、`file_id` も環境ごとに管理する

---

## 第 3 分野：Claude Code（8%）

### 3.1 Claude Code の操作（Claude Code Operation）

#### CLAUDE.md の階層

| 場所 | 用途 |
|---|---|
| 組織の管理ポリシー | 組織全体に適用する指示 |
| `~/.claude/CLAUDE.md` | 個人の好み。全プロジェクトに適用 |
| プロジェクトの `CLAUDE.md`（または `.claude/CLAUDE.md`） | チームで共有するプロジェクトの指示。リポジトリにコミット |
| プロジェクトの `CLAUDE.local.md` | 個人用のプロジェクト固有の指示。コミットしない |
| サブディレクトリの `CLAUDE.md` | そのディレクトリのファイルを扱うときに読み込まれる |

#### CLAUDE.md が複数の場所にあるとき {#multiple-claude-md}

**上書きではなく、すべて連結されます**。`settings.json` の優先順位と混同しやすい点です。

```text
shop/
├── CLAUDE.md               (1) 起動時に読み込む（上位ディレクトリ）
├── web/CLAUDE.md               読み込まない（web/ のファイルを扱えば読み込む）
└── api/                    <- ここで claude を起動
    ├── CLAUDE.md           (2) 起動時に読み込む
    ├── CLAUDE.local.md     (3) 起動時に読み込む（同じ場所の CLAUDE.md の後）
    └── tests/CLAUDE.md         tests/ のファイルを扱った時点で読み込む
```

- 全体の順序は、管理ポリシー → ユーザー（`~/.claude/CLAUDE.md`）→ プロジェクト（上位から起動ディレクトリへ）→ ローカル
- **指示が矛盾すると、どちらに従うかは保証されない**。下位が必ず勝つわけではない。適用範囲を明記して矛盾をなくす
- CLAUDE.md はコンテキストとして渡される指示であり、強制力はない。必ず守らせたいことはフックや権限で強制する
- `@docs/style.md` で別のファイルを取り込める。相対パスは**記述したファイルの場所**が基準。コード表記の中では働かず、起動時に全文が読み込まれるのでコンテキストの節約にもならない
- `.claude/rules/*.md` に `paths:` を付けると、該当するファイルを扱うときだけ読み込まれる
- `--add-dir` で追加したディレクトリの CLAUDE.md は、既定では読み込まれない
- 実際に何が読み込まれたかは `/context all` で確認する

出典：Anthropic「[How Claude remembers your project](https://code.claude.com/docs/en/memory)」（2026年12月22日確認）

#### settings.json の優先順位（高い順）

1. 組織の管理設定（managed settings）
2. コマンドライン引数
3. プロジェクトのローカル設定 `.claude/settings.local.json`
4. プロジェクトの共有設定 `.claude/settings.json`
5. ユーザー設定 `~/.claude/settings.json`

権限ルールは、ほかの設定値と違って**全範囲のルールが結合**され、deny → ask → allow の順に評価されます。ユーザー設定の deny は、優先順位が上のプロジェクト設定の allow でも打ち消せません。また、「広い deny に、狭い allow で例外を作る」こともできません。

#### 権限モード

| モード | 挙動 | 使いどころ |
|---|---|---|
| default | 操作ごとに確認 | 通常の作業 |
| acceptEdits | ファイル編集を自動で受け入れる | 編集を任せてよい作業 |
| plan | 読み取りと計画のみ。編集しない | 大きな変更の前に方針を確認する |
| bypassPermissions | 確認をすべて省略 | 隔離された環境に限る |

#### ヘッドレスとストリーミング、セッション管理

- `claude -p "…"`：非対話で実行。`--output-format json` や `stream-json` で機械可読な出力
- `--continue`／`--resume`：直前のセッション、または指定したセッションを再開
- 組み込みコマンドの例：`/init`（CLAUDE.md の作成）、`/memory`、`/compact`（会話の要約）、`/clear`（会話のリセット）、`/permissions`、`/agents`

### 3.2 カスタマイズと拡張（Customization and Extension）

| 仕組み | 向いている用途 |
|---|---|
| Skill（`.claude/skills/<name>/SKILL.md`） | 特定の場面で使う手順、テンプレート、スクリプト。説明だけが常に読み込まれ、関連するときに本文が読まれる |
| ルールファイル（パス指定）／サブディレクトリの CLAUDE.md | 特定のパスでだけ適用したい規約 |
| フック | 毎回必ず実行・防止したい処理（決定論的） |
| サブエージェント（`.claude/agents/`） | 独立したコンテキストで行う専門的な作業。使えるツールを限定できる |
| スラッシュコマンド | 利用者が明示的に呼び出す定型の操作 |
| プラグイン | Skill、コマンド、サブエージェント、フック、MCP 設定を一式で配布。マーケットプレイス経由で導入・更新 |

#### プラグインの構成と、読み込まれないときの確認 {#plugin-debugging}

```text
review-kit/
├── .claude-plugin/
│   └── plugin.json          <- ここに置くのは定義ファイルだけ
├── skills/review/SKILL.md   <- 以下はすべてプラグインのルート直下
├── agents/security.md
├── hooks/hooks.json         <- 最上位に "hooks" キーが必要
├── scripts/format.sh
└── .mcp.json
```

| 症状 | 原因 | 修正 |
|---|---|---|
| プラグインは表示されるが、Skill やフックがない | `skills/` や `hooks/` を `.claude-plugin/` の中に置いた | プラグインのルート直下に移す |
| `Validation errors: name` | 必須の `name` がない、または不正 | `name` を空白なしのケバブケースで付ける（必須はこの項目だけ） |
| `JSON parse error` | `plugin.json` の構文が壊れている | カンマや括弧を直す |
| `path not found`、`path escapes plugin directory` | パスの誤り、`..` の使用 | `./` で始まる、プラグイン内の相対パスにする |
| `agents` を指定したら、既定の `agents/` が読まれなくなった | `commands`、`agents` の指定は既定フォルダを**置き換える**（`skills` は**追加**） | 既定のファイルも配列に加える |
| 手元では動くが、ほかのプロジェクトではフックのスクリプトが見つからない | `./scripts/...` が作業中のプロジェクトを基準に探される | `"${CLAUDE_PLUGIN_ROOT}/scripts/format.sh"` と書く |
| `--plugin-dir` では動くが、導入すると動かない | 導入時にキャッシュへコピーされ、プラグイン外のファイル（`../shared`）が含まれない | 必要なファイルをプラグインに含める |
| 修正を公開したのに、利用者に届かない | `version` が変わっていない | `version` を上げる |
| プラグインのルートに置いた CLAUDE.md が効かない | プラグインの CLAUDE.md は読み込まれない | Skill として書く |

確認の順序：`claude plugin validate <ディレクトリ>` → `/plugin` の Errors タブ → `/reload-plugins` → `claude --debug`

Skill 自体も、`skills/<名前>/SKILL.md` というディレクトリ構成が必須です。`skills/review.md` のような単独のファイルは認識されません。

出典：Anthropic「[Plugins reference](https://code.claude.com/docs/en/plugins-reference)」「[Troubleshoot plugins](https://code.claude.com/docs/en/plugins/troubleshooting)」「[Hooks](https://code.claude.com/docs/en/hooks)」（2026年12月22日確認）

---

## 第 4 分野：評価・テスト・デバッグ（10%）

### 4.1 評価設計（Evaluation Design）

- **ゴールデンセット**：実際の入力分布を代表する事例と難しい境界事例を集め、期待出力を人が確定させる。モデルが作った正解をそのまま使わない
- **LLM-as-judge**：人手ラベルとの一致率で校正してから使う。判定理由がもっともらしいことは正しさの証拠にならない
- **回帰テスト**：プロンプトやモデルの変更前後で同じ評価セットを回し、改善と悪化の両方を確認する
- **振る舞いのチェック**：形式、必須項目、禁止事項など、出力が満たすべき条件を機械的に検査する
- **擁護できる指標**：クラスが不均衡なら正解率だけでなく、適合率・再現率で見逃しと誤検知を区別する。出力は実行ごとに揺れるため、完全一致より条件による判定と複数回の実行を使う

### 4.2 障害モードの診断（Failure-Mode Diagnosis）

| 障害モード | 典型的な兆候 | 原因の所在を確かめる観点 |
|---|---|---|
| ハルシネーション | 根拠のない事実や数値 | 根拠の文書が渡っているか、引用を求めているか |
| 拒否 | `stop_reason: refusal` | 要求内容と安全上の分類 |
| 行動不足（under-acting） | 実行すべきツールを呼ばない | ツールの説明、指示の明確さ |
| コンテキストの喪失 | 初期の制約を忘れる | 制約の置き場所、履歴の長さ |
| 形式の崩れ | JSON にコードフェンスや前置きが付く | 構造化出力の有無、検証の有無 |
| 一貫しない出力 | 同じ入力で判定が揺れる | 判定基準の曖昧さ |

**統合層の問題か、モデル出力の問題か**を切り分けます。たとえば、ツールが例外を握りつぶして空の結果を返しているなら統合層の不具合です。この場合、モデルを替えても直りません。修正は「症状」ではなく「原因」に向けます。

---

## 第 5 分野：モデル選択と最適化（12%）

### 5.1 生成の仕組みとモデルオプション（Generation Mechanics and Model Options）

- **トークン**：入力と出力はトークン単位で数えられ、課金される。思考のトークンも出力に含まれる
- **コンテキストウィンドウ**：1 回の要求で扱える入力と出力の上限
- **サンプリングと非決定性**：同じ入力でも出力は揺れ得る。プロンプトキャッシュは入力処理の再利用であり、出力を固定しない
- **適応型思考と effort**：`effort`（low／medium／high／xhigh／max）で思考の深さとトークン消費を調整する。単純な処理は低く、難しい推論やコーディングは高くし、経路ごとに評価で確かめる。既定値はモデルによって異なるため、明示的に設定するのが安全

#### 思考の設定：適応型思考と拡張思考（budget_tokens） {#thinking-modes}

思考（thinking）には 2 つのモードがあります。**誰が「考える量」を決めるか**が本質的な違いです。

| 観点 | 適応型思考（adaptive thinking） | 拡張思考（extended thinking／手動モード） |
|---|---|---|
| 指定方法 | `thinking: {"type": "adaptive"}`（多くの現行モデルは省略時も適応型） | `thinking: {"type": "enabled", "budget_tokens": N}` |
| 考える量を決めるのは | **Claude**。リクエストごとに考えるか・どれだけ考えるかを判断する | **開発者**。リクエストごとに思考トークンの目安（予算）を指定する |
| 深さの調整 | `output_config.effort`（low／medium／high／xhigh／max）。`thinking` の中ではなく `output_config` に置く | `budget_tokens` の値 |
| 思考の省略 | 簡単な入力では思考ブロックが出ないことがある（低い effort ほど省略しやすい） | 毎ターンの冒頭で予算に沿って考える |
| ツール呼び出しの間の思考（インターリーブ） | 自動 | 一部モデルでベータヘッダーが必要（Claude Opus 4.6 の手動モードでは不可） |
| 位置付け | 推奨。現行モデルの標準 | **レガシー（非推奨）**。Claude 4.7 以降のモデルは 400 エラーで拒否 |

**`budget_tokens` のルール（拡張思考）**

- 最小 1,024 トークン。`max_tokens` より小さくする（思考トークンも `max_tokens` に数えられるため。インターリーブ思考の手動モードだけは例外で、予算がターン全体にかかるため `max_tokens` を超えてよい）
- 予算は**目安であって厳密な上限ではない**。総出力の硬い上限は `max_tokens`
- 32k を超える予算は、長時間のリクエストによるタイムアウトを避けるため Message Batches API を使う
- `budget_tokens` を変えるとプロンプトキャッシュのブレークポイントが無効になる。会話中は値を固定する
- 手動モードでは、思考を有効にしたリクエストの最後の assistant ターンが思考ブロックで始まっている必要がある（適応型にはこの制約がない）

**モデルごとの扱い（代表例）**

| モデル | `thinking` 省略時 | `"adaptive"` | `"enabled"` ＋ `budget_tokens` | `"disabled"` |
|---|---|---|---|---|
| Claude Opus 5.6／Sonnet 5.6／Opus 5.5 | 適応型 | 適応型 | 400 エラー | 400 エラー（思考は常に有効。減らすなら effort を下げる） |
| Claude Haiku 5.5 | 適応型 | 適応型 | 400 エラー | effort が high 以下なら無効化できる |
| Claude Opus 4.8／4.7 | 思考なし | 適応型 | 400 エラー | 思考なし |
| Claude Opus 4.6／Sonnet 4.6 | 思考なし | 適応型 | 動作するが非推奨 | 思考なし |
| Claude Haiku 4.5 | 思考なし | 400 エラー | 拡張思考（このモードのみ） | 思考なし |

effort の既定値は Claude Opus 5.6、Sonnet 5.6、Opus 5.5、Haiku 5.5 が `medium`、それ以外の対応モデルは `high` です。既定値に依存せず明示的に設定します。

**使い分けの判断**

| 状況 | 選ぶもの |
|---|---|
| 簡単な依頼と難しい依頼が混在する、エージェントの各ステップで必要な推論量が変わる | 適応型思考。effort で全体の水準を決め、必要な推論は Claude に配分させる |
| コストや遅延を下げたい | まず effort を下げる（思考を含む応答全体が縮む） |
| もっと頻繁・深く考えさせたい | effort を上げる。足りなければプロンプトで「よく考えてから答えて」と促す |
| 1 リクエストの出力量を確実に抑えたい | `max_tokens`（硬い上限）。effort は目安にすぎない |
| 拡張思考しか使えないモデル（Claude Haiku 4.5 など）を使い続ける | `budget_tokens` を維持し、モデル移行時に適応型へ移す |
| 新規開発で「思考トークン予算を指定したい」 | `budget_tokens` は選ばない。適応型＋effort＋`max_tokens` で制御する |

適応型でコストを抑える手段は、硬い上限の `max_tokens` と、目安の effort の 2 つです。思考を有効にすると `stop_reason: "max_tokens"` で回答本文が切れやすくなります。その場合は、推論が必要な要求なら `max_tokens` を上げ、考えすぎなら effort を下げます。

**拡張思考から適応型への移行手順**

1. `thinking: {"type": "adaptive"}` にして `budget_tokens` を削除する
2. `output_config.effort` で深さを明示する
3. （任意）`interleaved-thinking-2025-05-14` ベータヘッダーを外す。適応型は自動でインターリーブする

移行後は、簡単な入力で思考が省略されることがある、最初のリクエストはキャッシュに当たらないことがある、の 2 点を前提に評価し直します。

**課金とツール使用時の注意**

- 思考トークンは出力トークンとして課金される。`display: "omitted"`（Claude 4.7 以降の既定）で思考テキストを返さなくても課金は同じで、短くなるのは遅延だけ。思考に使った量は `usage.output_tokens_details.thinking_tokens` で確認できる
- ツール使用中は、assistant メッセージの思考ブロックを**完全かつ無変更で**返す（改変すると 400 エラー）
- 思考と併用できる `tool_choice` は `auto` と `none`。ツールの強制（`any`／`tool`）はエラーになるか思考が省略される
- 思考の有効・無効やモードは、ツール使用のループ（1 つの assistant ターン）の途中で切り替えない。切り替えはターンの区切りで行う。モードや effort、`budget_tokens` を変えるとプロンプトキャッシュも無効になり得るため、1 つの会話の中では固定する

出典：Anthropic「[Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking)」「[Extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)」「[Steering thinking](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost)」「[Effort](https://platform.claude.com/docs/en/build-with-claude/effort)」（2026年12月19日確認）

### 5.2 モデルティアの選択とリリース計画（Model Tier Selection and Release Planning）

| ティア | 特徴 | 向く用途 |
|---|---|---|
| Opus 系 | 高い能力、高コスト | 複雑な推論、長時間のエージェント、難しいコーディング |
| Sonnet 系 | 能力と速度・コストのバランス | 日常的なコーディング、エージェント、業務処理 |
| Haiku 系 | 高速・低コスト | 大量・低遅延の単純な処理、サブエージェント |

- 遅延や予算などの**拘束条件**をまず満たし、品質要件は評価セットで確認して選定を正当化する
- 新モデルの公開時は、既存の評価セットと回帰テストで差分を確認してから段階的に切り替える。旧モデルの提供終了を待たない

### 5.3 コストの診断と最適化（Cost Diagnosis and Optimization）

**支配的なコスト要因から手を付ける**のが原則です。使用量データで入力・出力・キャッシュの内訳を確認します。

#### プロンプトキャッシュ

- `tools` → `system` → `messages` の順に並んだ**接頭部の完全一致**で再利用される。1 バイトでも変われば、それ以降は一致しない
- ブレークポイントは 1 要求あたり最大 4 つ。変化の頻度ごとに置く（例：固定のシステムプロンプトとツールの後、数時間ごとに変わる文書の後）
- 多ターンの会話では、履歴の末尾のブレークポイントを毎ターン進める（ローリング）
- 時刻やリクエスト ID などの可変要素は、ブレークポイントより後ろに置く
- 効果は使用量の `cache_read_input_tokens` で確認する。一定の長さに満たない接頭部はキャッシュされない（最小長はモデルによる）
- 使用量の 2 つの値から原因を切り分ける：

| `cache_creation` | `cache_read` | 考えられる原因 |
|---|---|---|
| 0 | 0 | `cache_control` がない、または接頭部が最小長に満たない（エラーにはならない） |
| 毎回 0 より大きい | 0 | 接頭部が毎回変わっている（時刻、UUID、順序が揺れるツール定義や JSON）、または期限切れ |
| 小さい | 大きい | 正常に効いている |

- キャッシュの書き込みは通常の入力より割高で、読み取りは大幅に割安。5 分と 1 時間の有効期間がある

#### その他の手段

- **Message Batches API**：即時性が不要な大量処理を非同期・割安で実行
- **出力の制約**：使われない説明文を生成させない
- **トークン予算と effort**：思考や出力の量を処理の難しさに合わせる
- **モデルティアの見直し**：評価で品質を確認したうえで、より小さなモデルへ

---

## 第 6 分野：プロンプトとコンテキストエンジニアリング（15%）

### 6.1 長時間セッションのコンテキスト管理（Context Management for Long-Running Sessions）

| 手法 | 使いどころ |
|---|---|
| コンパクション（要約） | 連続性が必要な長い会話。決定事項を保ったまま履歴を圧縮 |
| ツール結果の整理 | 処理済みの大量のツール出力が残っている |
| サブエージェントによる分離 | 大量の読み取りを本筋のコンテキストから切り離す |
| 新しいセッション | 前の作業と無関係なタスクに移る。残った履歴が判断を乱している |

古いメッセージを先頭から機械的に削除すると、初期の決定事項が失われます。

### 6.2 プロンプトの改訂（Prompt Revision）

回帰評価で見つかった「意図と実際の出力の差」を閉じ、閉じたままに保ちます。

- **指示の明確さ**：埋もれた指示を独立した制約として書き直す。強調語の繰り返しは根本的な解決にならない
- **システムとユーザーの配置**：全体に適用する役割や規則はシステムプロンプト、各回の入力は user メッセージ
- **例示**：ゼロショット、単一例、複数例を使い分ける。期待する形式は複数の例で示すと安定する
- **出力の制約**：形式、長さ、必須項目を明示する
- **入力のサニタイズ**：区切りに使うタグなどを入力内でエスケープし、区切りの内側はデータであると明示する
- 失敗例ごとに個別の指示を足すと過剰適合する。改訂後は同じ評価セットで再確認する

### 6.3 構造化出力と防御的パース（Structured Output and Defensive Parsing）

- 構造化出力で JSON スキーマを指定し、受信後もスキーマで検証してから下流に渡す
- 拒否（`refusal`）や上限での打ち切り（`max_tokens`）など、スキーマどおりの完全な応答が得られない場合がある。`stop_reason` を確認し、想定外の応答は例外経路で処理する
- 失敗を空のオブジェクトで隠す、推測で項目を補う、上限なしで再送する、はいずれも誤り
- ツール入力の JSON は必ず JSON パーサーで解析し、文字列照合をしない

### 6.4 グラウンディングと出典の明示（Grounding and Source Citation）

- 回答を提供文書の範囲に限定し、根拠の箇所を引用させ、根拠がなければ「見つからない」と返させる
- API の引用（citations）機能を使うと、文書のどの箇所に基づくかが応答に構造化されて付く。**構造化出力（`output_config.format`）とは併用できず**、400 エラーになる
- **全文を渡すか、検索で一部を渡すか**の判断：

| 条件 | 適した方式 |
|---|---|
| 文書が小さく、ほとんど変わらない | 全文をコンテキストに入れ、プロンプトキャッシュで再利用 |
| 文書が大量、または頻繁に更新される | 検索で関連部分だけを取得し、出典情報を付けて渡す |

---

## 第 7 分野：セキュリティと安全性（8%）

### 7.1 プロンプトインジェクションとジェイルブレイク対策（Prompt Injection and Jailbreak Defense）

信頼できない内容（メール、Web ページ、ファイル、ツールの結果）を処理するエージェントは、そこに仕込まれた指示に従ってしまう危険があります。対策は**多層**で組み合わせます。

- 外部コンテンツをデータとして扱い、運用者の指示と区別する
- 機密データへのアクセスと外部への通信手段を同じエージェントに持たせない。送信先を許可リストで制限する
- 送信・削除・支払いなどの重大な操作は人の承認を必須にする
- 分類器などの検出は有効だが、単独では破られ得る
- 本文を読ませないなど、エージェントの機能を壊す対策は選ばない

### 7.2 決定論的ガードレールと最小権限（Deterministic Guardrails and Least Privilege）

- **最小権限**：必要な権限だけを持つ認証情報とツールを与える（読み取りだけなら読み取り専用）
- **決定論的な強制**：PreToolUse フックや権限の拒否ルールで、危険なコマンドを内容に関係なく拒否する
- プロンプトでの禁止、モデル自身による再確認、事後の監視は、いずれも「敵対的な指示の下でも実行させない」要件を満たさない

### 7.3 API キーと認証情報の管理（API Key and Credential Handling）

| 原則 | 内容 |
|---|---|
| サーバー側での代理実行 | キーをモバイルアプリやブラウザに埋め込まない。自社のバックエンド経由で呼び出す（難読化は対策にならない） |
| ワークスペース単位のキー | アプリにはワークスペースに限定したキーを使う。組織の管理用キー（Admin API キー）をアプリに持たせない |
| 環境の分離 | 開発・ステージング・本番でキー（とワークスペース）を分け、漏えい時の影響範囲を限定する |
| ローテーション | 定期的に、また漏えいの疑いがあれば直ちに更新する |
| アクセスの監視 | 使用量や異常なアクセスを監視する |
| 保管 | リポジトリやコードに書かない。シークレット管理の仕組みを使う |

---

## 第 8 分野：ツールと MCP（10%）

### 8.1 ツール設計とレスポンス整形（Tool Design and Response Shaping）

- **スキーマ**：引数の型、必須項目、取り得る値（列挙）を定義する
- **説明文**：モデルが呼び出し方を決めるために読む。何をするツールか、各引数の意味と形式、例、値が不足している場合の対応（利用者に尋ねる）を書く
- **レスポンス整形**：判断に必要な項目だけを、扱いやすい形で返す。生データを丸ごと返さない
- **エラー処理**：期待する形式を示した構造化エラーを返し、モデルが回復できるようにする。例外を空の結果に変えない
- **実行場所と承認**：影響の大きい操作はアプリケーション側で実行し、閾値を超えるものは人の承認を挟む
- **ツールセットの構成**：似たツールを増やしすぎない。ツールが多い場合は、必要なときに読み込む仕組み（ツール検索）も検討する

### 8.2 MCP サーバーの開発と統合（MCP Server Development and Integration）

| 要素 | 制御する主体 | 用途 |
|---|---|---|
| ツール（tools） | モデルが呼び出す | 操作や問い合わせ |
| リソース（resources） | アプリケーションが選んで渡す | 参照されるデータ（文書、ファイルなど） |
| プロンプト（prompts） | 利用者が選んで使う | 定型の依頼テンプレート |

| トランスポート | 向いている構成 |
|---|---|
| stdio | ローカルでプロセスとして起動する個人用のサーバー |
| HTTP（Streamable HTTP） | リモートで共有するサーバー。OAuth などで利用者ごとに認証する |

Claude Code では、MCP サーバーの設定をローカル、プロジェクト（`.mcp.json` でチームと共有）、ユーザーの範囲で登録できます。

#### stdio・Streamable HTTP・MCP コネクタの違い {#mcp-transports}

stdio と Streamable HTTP は**通信方式**、MCP コネクタは**どこから接続するか**の違いです。

| 観点 | stdio | Streamable HTTP | MCP コネクタ（Messages API、ベータ） |
|---|---|---|---|
| 接続するのは | 手元のクライアント（Claude Code、自作アプリ） | 手元のクライアント | **Anthropic のサーバー** |
| サーバーの場所 | 同じマシンの子プロセス | リモート（またはローカル）の HTTP エンドポイント | インターネットから到達できる HTTP のみ。`localhost` と stdio は不可 |
| 通信 | stdin／stdout に改行区切りの JSON-RPC | 1 つのエンドポイントへの POST。応答は JSON または SSE | 左の HTTP を API が代行 |
| 認証 | 環境変数などで渡す | OAuth、ヘッダー。サーバーは `Origin` を検証する | `authorization_token` を要求に含める |
| 使える機能 | ツール、リソース、プロンプト | 同左 | **ツールのみ** |
| ツールの実行と結果 | クライアントが実行を仲介 | 同左 | 応答に `mcp_tool_use` と `mcp_tool_result` が含まれる。アプリは結果を返さない |

以前の HTTP+SSE トランスポートは非推奨です。

#### MCP の典型的な不具合

| 症状 | 原因 | 修正 |
|---|---|---|
| stdio サーバーで JSON の解析エラー | `print` や `console.log` が **stdout** に出ている | ログは stderr に出す |
| `.mcp.json` のリモートサーバーが使えない | `url` だけで `type` がない（stdio と見なされ、読み飛ばされる） | `"type": "http"` を加える |
| `claude mcp add` で、サーバー用のオプションがエラーになる | 起動コマンドの前に `--` がない | `claude mcp add devdb -- npx devdb-mcp --port 5432` |
| 共有の設定を更新したのに、1 人だけ古い接続先のまま | 同名のローカル定義が優先される（ローカル → プロジェクト → ユーザー。項目ごとの結合はしない） | 古いローカル定義を `claude mcp remove` で消す |
| `${TOKEN}` がそのままの文字列で送られる | 環境変数が設定されていない | 変数を設定する。共有ファイルにトークンを直接書かない |
| Agent SDK で接続済みなのに、ツールが拒否される | `allowed_tools` の名前が違う | `mcp__<サーバー>__<ツール>` の形で書く。`acceptEdits` は MCP ツールを承認しない |
| CI で OAuth の認証ができない | 非対話では認証画面を出せない | ヘッダーのトークンなどで認証する |
| コネクタの要求が検証エラーになる | `mcp_servers` に対応する `mcp_toolset` が `tools` にない | サーバーごとに、ちょうど 1 つの `mcp_toolset` を置く |

コネクタの要求の形（ベータヘッダーが必要）：

```json
{
  "mcp_servers": [
    { "type": "url", "name": "crm", "url": "https://crm.example.com/mcp", "authorization_token": "..." }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "crm",
      "default_config": { "enabled": false },
      "configs": { "search_customers": { "enabled": true } }
    }
  ]
}
```

`default_config` を無効にし、必要なツールだけを有効にすると、許可リスト方式の最小権限になります。

出典：Anthropic「[MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector)」「[Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)」、Model Context Protocol「[Specification](https://modelcontextprotocol.io/specification)」（2026年12月22日確認）

### 8.3 機能メカニズムの選択（Capability Mechanism Selection）

「**機能がどこにあるべきか、誰が保守するか、Claude がどう発見して呼び出すか**」で選びます。

| 仕組み | 向いている状況 |
|---|---|
| 組み込みツール（Web 検索、Web 取得、コード実行など） | Anthropic が提供する機能で足りる。自社で実行環境を運用したくない（これらはサーバーツールで、Anthropic 側で実行される。`bash` や `text_editor` のように Anthropic がスキーマだけを定義し、実行はアプリが担うクライアントツールもある点に注意） |
| カスタムツール | 1 つのアプリ固有の処理。アプリ側のコードで実行する |
| Skills | 手順、知識、テンプレート、スクリプトをまとめて、必要なときに読み込ませる |
| MCP サーバー | 外部システムへの接続を、複数のクライアント（Claude Code、claude.ai、自社エージェント）から一元的に提供・保守する |

---

## コード・ログ・設定の読み解き（診断演習） {#reading-code-and-logs}

公式ガイドの出題範囲にある「失敗しているコードとエラー出力の分析」「トレースからの診断」に備える章です。例はすべて、公開されている公式ドキュメントの仕様をもとに作った学習用のものです。

### 読む手順

1. **最初に異常が現れた行を探す**。最後のエラーは結果であり、原因はその前の行にあることが多い
2. **どの層の問題かを決める**：要求の組み立て（400）、認証や設定、一時的な障害（429・529・500）、モデルの出力、ツールの実装
3. **`stop_reason` と HTTP ステータスを別々に読む**。200 でも失敗していることがある
4. **「同じ要求で必ず再現するか」を考える**。必ず再現するなら、再試行もモデルの変更も誤答
5. 選択肢を、**原因の行を直接変えるもの**と、症状を和らげるだけのものに分ける

### 例 1：ログから原因を特定する

```text
1 REQ  messages=1
2 RES  stop_reason=tool_use content=[text, tool_use(toolu_01), tool_use(toolu_02)]
3 EXEC toolu_01 -> ok
4 REQ  messages=3 -> 400 tool_use ids were found without tool_result blocks
```

- 見えている失敗は 4 行目、**原因は 3 行目**。2 件の呼び出しのうち 1 件しか実行していない
- 誤答になる対応：400 を再試行する、並列呼び出しを理由にモデルを替える、`max_tokens` を増やす

### 例 2：数行のコードから原因を特定する

```python
calls = [b for b in res.content if b.type == "tool_use"]
if calls:
    results = [execute(c) for c in calls]
```

- **見ていないもの**を探す。このコードは `stop_reason` を確認していない
- `max_tokens` で止まると、途中で切れた入力のままツールを実行してしまう
- 修正は `if res.stop_reason == "tool_use":` で分岐すること

### 例 3：再試行のログを読む

| ログの並び | 診断 |
|---|---|
| 429（`retry-after: 12`）→ 12 秒後に 200 | 正常な再試行 |
| 429（`retry-after` なし、`enforced_spend_limit_reached`）が続く | 利用額の上限。再試行しても直らない |
| モデル A で 400 → B で 400 → C で 400 | 要求の誤り。フォールバックの対象が広すぎる |
| 1 操作で 9 回の要求 | SDK（3 回）とアプリ（3 回）の再試行の重複 |
| 200 → 差分を受信 → `error` イベント | ストリーム途中の失敗。200 だけで成功と判断している |

### 例 4：エージェントのトレースを読む

```text
1 main  Read src/auth/session.ts
2 main  原因を特定（期限切れ判定のタイムゾーン）
3 main  Agent(prompt="さっき見つけたバグを直して")
4 sub   Grep "bug|TODO" -> 無関係な箇所を修正
```

- 3 行目で渡した情報だけが、サブエージェントの知っていること。ファイル名も原因も渡っていない
- モデルの能力ではなく、**情報の受け渡し**の問題

### 例 5：統合層の問題か、モデルの問題か

| トレースで確認すること | 分かること |
|---|---|
| ツールの結果と回答が一致しているか | 一致していて内容が誤りなら、検索やデータの問題 |
| ツールの結果に正しい情報があるのに、回答が違うか | モデルの出力やプロンプトの問題 |
| ツールの結果が空、または単に「Error」か | ツールの実装の問題（例外の握りつぶし、情報の足りないエラー） |
| 要約（コンパクション）の前後で、制約が残っているか | 残っていなければ、制約の置き場所の問題 |

### 症状から引く早見表

| 症状 | 最初に疑うところ |
|---|---|
| 2 回目の要求だけが 400 | assistant の追加漏れ、`tool_result` の不足や順序 |
| 回答が途中で終わるが、エラーはない | `stop_reason`、終端イベントの読み違い |
| `content[0].text` で例外 | 先頭のブロックが `thinking` や `tool_use` |
| ツールの結果を返した後の応答が空 | `tool_result` の後ろに足したテキスト |
| モデルを替えた直後から、すべて 400 | プレフィル、`budget_tokens`、ツールの強制 |
| 手元では動き、CI では動かない | `settings.local.json`、`CLAUDE.local.md`、`~/.claude/` にしかない設定 |
| 指示が守られたり、守られなかったりする | 複数の CLAUDE.md の矛盾 |
| フックは動くが、止まらない | `exit 1`（正しくは `exit 2`） |
| プラグインはあるが、中身がない | `.claude-plugin/` の中に置いたフォルダ |
| MCP サーバーが接続できない | stdio の stdout 汚染、`type` の抜け、コネクタからの `localhost` |

練習問題では、「出題形式」で「コード・ログ・設定の読み解きのみ」を選ぶと、この種の問題だけを演習できます。

---

## サンプル問題から読み取れる出題パターン

公式ガイドのサンプル問題 3 問（問題文の転載はしていません）から読み取れるパターンです。

| 分野 | 問われている判断 | 正解の方向性 | 誤答の典型 |
|---|---|---|---|
| 第 2 分野（ストリーミング） | 応答が途中で切れるのに、エラーが出ない不具合の原因 | 終端イベントと停止理由を正しく読む | 上限を上げる、ストリーミングをやめる、再試行する |
| 第 5 分野（キャッシュ） | キャッシュがほとんど効かない原因と、最大のコスト削減策 | 変化の頻度ごとにブレークポイントを置く | 有効期間を延ばす、小さいモデルに替える、プロンプトを削る |
| 第 8 分野（ツール設計） | モデルがツールに誤った引数を渡す問題の修正 | ツールの説明文と構造化エラーを直す | システムプロンプトの一般論、ツールの強制呼び出し、ツールの追加 |

共通点は、**原因に直接効く修正が正解で、症状を和らげる・隠す・回避する選択肢が誤答**であることです。

---

## 試験ポリシー（受験手続き・再受験・更新）

| 項目 | 内容 |
|---|---|
| 登録 | Anthropic Partner Academy の認定ページから登録し、Pearson で日時・方式を選択 |
| 変更・キャンセル | OnVUE は予約の 1 時間前まで、テストセンターは 48 時間前まで。期限後は受験料没収 |
| 本人確認 | 有効期限内の政府発行の写真付き身分証。登録名と完全一致が必要 |
| 再受験 | 1 回目不合格後 14 日、2 回目後 30 日、3 回目後 90 日の待機期間。12 か月間で最大 4 回。毎回受験料が必要 |
| 欠席・遅刻 | 受験料没収、再登録が必要 |
| 禁止事項 | 携帯電話、スマートウォッチ、スマートグラス、ヘッドホン、学習資料、録音機器。試験内容の記録・複製・開示 |
| 機密保持契約 | 試験開始前に同意が必要。同意しない場合は終了・返金なし |
| 有効期間と更新 | 12 か月。期限内に Partner Academy で無料・監督なしの更新評価を受ける。失効した場合はフル試験を正規料金で再受験 |
| 異議申し立て | 通知日または受験日から 14 日以内に Pearson サポートへ。合格基準の設定結果や個々の問題内容は対象外 |

---

## 参考資料

- Anthropic「[Claude Certified Developer – Foundations Exam Guide](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf)」Version 1.1（2026年12月7日発効。Anthropic Partner Academy の「[Claude Certification Exam Prep Courses](https://anthropic-partners.skilljar.com/page/claude-certification-exam-prep-courses)」ページからリンク。[日本語版](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946795/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7_Japanese.pdf)もあり）。出題範囲と配点は同ガイド「5. Exam Content Outline (Blueprint)」による（2026年12月19日確認）
- [Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)／[Server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools)／[Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)（クライアントツールとサーバーツール、`pause_turn`）
- [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking)／[Extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)／[Steering thinking](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost)／[Effort](https://platform.claude.com/docs/en/build-with-claude/effort)（適応型思考、拡張思考、effort）
- [Claude Developer Platform ドキュメント](https://platform.claude.com/docs)（Messages API、ツール使用、ストリーミング、プロンプトキャッシュ、Message Batches、Files API、構造化出力、エラー）
- [Claude Code ドキュメント](https://code.claude.com/docs)（CLAUDE.md、設定、権限モード、フック、Skills、プラグイン、サブエージェント、ヘッドレスモード）
- [Claude Agent SDK ドキュメント](https://code.claude.com/docs/en/agent-sdk)
- [Model Context Protocol](https://modelcontextprotocol.io)
