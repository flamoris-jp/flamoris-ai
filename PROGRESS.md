# FLAMORIS AI：公開ソースの進捗と引継ぎ

更新日：2026-12-10（JST）

本書は汎用仕様・実装・レビュー・CIの記録です。インストール済みの版、ホスト状態、
接続先、アカウント設定、実機JOB、試聴・目視評価、運用バックアップの記録は扱いません。
環境固有の記録はその環境の非公開運用資料で管理し、本書から稼働状態を推定しません。

公開仕様の正本は[Architecture](docs/ARCHITECTURE.md)、将来のソース課題は
[Roadmap](docs/ROADMAP.md)、責務の調整は[AI #18](https://github.com/flamoris-jp/flamoris-ai/issues/18)です。

## 1. 作業の目的

制作側が必要な知能・生成機能を使えるように、各リポジトリの責務と接続を整理します。MV制作などの利用に戻れる基盤を作り、単純な推論や生成のために不要な人格・中継・実行エンジンを必須にしないことが目的です。

| 整理する点 | 到達したい状態 |
| --- | --- |
| 外部と内部の通信 | MCPはChatGPTなど外部クライアントの入口。内部サービス・アプリは小さな非MCP契約を使う |
| Hubの役割 | 外部MCPのcatalog・connection・routingを担当。内部サービスバスや実行エンジンにしない |
| Agentの役割 | 人格・会話・memory・principal/session・context policyが必要な場合だけ使う。通常推論・生成はAgentなしで使える |
| 推論の実行 | 共通のprovider adapterを再利用し、StudioやAgentに同じ通信実装を複製しない。新しい中央gatewayサービスも作らない |
| Runtimeの役割 | 推論、ExecuteFlow、コンパイル済みExecutionPlan、Job/Continuation/resource制御を維持する |
| Generationの整理 | 保持された基本/native生成・generic recipe・Job/Input/Assetの責務を明確にする。対応PRの非MCP契約・main受け入れ・実機設定を区別する |
| 状態の所有者 | 会話・生成Job/Input/Asset・GPU lifecycleごとに一つのauthorityを保つ。複数frontendが別々の予約や状態を作らない |
| 既存の保護 | ユーザー分離、送信同意、上限、provenance、不確定処理の予約、保存済みデータを保持する |

この作業は、native kernelやMaidionis・Arbitrium・Oblivionisのモデル研究、人格DBの再設計、新しい生成providerの追加をまとめて行う計画ではありません。それぞれの独立した課題は維持します。

## 2. 固定した名称と責務

| 名称 | 意味 | 所有者 |
| --- | --- | --- |
| `ExecuteFlow` | 推論の依存・データ・制御フロー | AI Runtime |
| `ExecutionPlan` | 既存のコンパイル済みRuntime表現。ExecuteFlowへ改名しない | AI Runtime |
| `ComfyWorkFlow` | ComfyUI実行グラフ・API-format JSON | generation領域。実際のグラフ実行はComfyUI |

新しい設計文では単独のWorkflowという語を避けます。一方、既存の `WorkflowStore`、`workflows.*`、`workflow_id`、型・wire field・設定・ファイル名や歴史的引用は、実装と一致する綴りを保ちます。文書だけでAPIや設定を改名したことにしません。ComfyUI以外のrequest/recipeを一律にComfyWorkFlowとは呼びません。

GPU Node Managerがhost-wideなruntime起動停止・GPU handoff・transition lockを担当します。Studio、Agent、Runtime、Controllerに別のhost state machineを作りません。lifecycle READY、モデルの利用可能性、特定グラフのqualification、呼出し元の認可は別の判断です。

## 3. 現在のソース接続と将来の目標

以下はソースが提供する経路です。稼働中の設定・接続を実測した表ではありません。

| 利用経路 | 現在のソース | 将来・保持する境界 |
| --- | --- | --- |
| Studioの素のIntelligence | Studio `IntelligenceGateway` → shared `flamoris_intelligence` → 設定されたlocal llama.cpp/vendor HTTP API | AgentやIntelligence MCP listenerは不要。provider詳細は共通adapterに閉じる |
| Studio Agent Support | Studio `AgentGateway` → Agent JSON HTTP `/api/v1` → Agentのapproved execution client → shared adapter | Agentがprincipal・人格・会話・モデル/送信同意を所有する |
| 外部Intelligence MCP | 外部クライアント → Hub等の外部入口 → Intelligence MCP facade → shared adapter | 外部のtool/schema/transport・結果変換を維持する |
| 外部Agent MCP | Agentの既存inbound MCP surfaceを保持 | 内部HTTPへの置換とは別の互換面。実際の外部登録・稼働状態は別途確認する |
| Studio generation | main受け入れ済みのStudio → 認証付きController HTTP v1 → 一つのController → provider | Studioがuser ownership・request/publication fenceを保持。main反映済み。2026-10-07にgateway経路確認、実生成は未確認（4.12） |
| 外部Generation MCP | main受け入れ済みの外部client → Hub → Generation MCP facade → 同じController → provider | 保持23tool＋comfy.register/getの25tool。signed ingress／SDK変換を保持し、Studioとは同じruntime／予約を利用（4.9） |
| Runtime | native推論・ExecuteFlow・ExecutionPlan・Job/Continuationを保持 | 必要なら将来、生成能力への任意の内部連携を別scopeで設計する |
| GPU lifecycle | 既存RuntimeManagerと共通lock。CLI/HTTP/MCPは同じmanagerを利用する | 既存authorityを維持する |

shared libraryのdistribution名は `flamoris-intelligence-mcp`、内部import namespaceは `flamoris_intelligence` です。base wheelと任意のMCP extraを分離しました。名前にMCPを含むdistributionを使うことと、内部通信をMCPにすることは別です。StudioのAgent Python package依存は接続テスト用extraだけで、production StudioはHTTP契約を使います。

## 4. 完了した作業と根拠

### 4.1 設計・用語・Issue整理

2026-10-04の設計決定を [AI #18](https://github.com/flamoris-jp/flamoris-ai/issues/18) に集約しました。旧内部MCP図とmandatory bridgeの指示を置き換え、Controllerを今は実装しないこと、旧custom subsystemを移植せず削除することを固定しました。

文書PRは [AI #19](https://github.com/flamoris-jp/flamoris-ai/pull/19)、[Controller #2](https://github.com/flamoris-jp/flamoris-generation-controller/pull/2)、[Intelligence #11](https://github.com/flamoris-jp/flamoris-intelligence-mcp/pull/11)、[Agent #39](https://github.com/flamoris-jp/flamoris-ai-agent/pull/39)、[Runtime #24](https://github.com/flamoris-jp/flamoris-ai-runtime/pull/24)、[Generation #68](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/68)。過去の設計と証拠は [固定した履歴](docs/LEGACY_DESIGN.md) に残しています。

### 4.2 内部接続・削除・main反映

以下は2026-10-05に再確認した受け入れ基準です。実装6PRはすべてmerged、最終PR CIはsuccessです。コミットは完了時点の固定基準で、将来の最新mainを表すものではありません。

| リポジトリ | 完了内容 | PR / merge commit | 検証の記録 |
| --- | --- | --- | --- |
| Intelligence | neutral provider libraryを分離。外部6toolを保持し、MCPを任意extraへ分離 | [#12](https://github.com/flamoris-jp/flamoris-intelligence-mcp/pull/12) / [5da9736](https://github.com/flamoris-jp/flamoris-intelligence-mcp/commit/5da9736e60c29ed549d16656ff7acac5d54bdb83) | ローカル103件。Python 3.11/3.12、base/extras・installed packaging・Docker CI成功 |
| Agent | outbound Intelligence MCP clientを削除。approved直接推論と内部JSON HTTP APIを追加。外部inbound MCPを保持 | [#40](https://github.com/flamoris-jp/flamoris-ai-agent/pull/40) / [c6adca2](https://github.com/flamoris-jp/flamoris-ai-agent/commit/c6adca2727805a62348e2aade219ea20a8e2ee99) | PostgreSQLを含むCI 202件。lint/format・installed wheel・Docker成功 |
| Studio | raw直接adapter・Agent HTTP接続。custom/v3 Image discovery/dispatchを廃止 | [#63](https://github.com/flamoris-jp/flamoris-studio/pull/63) / [abba596](https://github.com/flamoris-jp/flamoris-studio/commit/abba5963a5e680f74b7fda717de5c7dc96a7d571) | PostgreSQLを含むCI 320件、画面100件、TypeScript/Vite build・production Docker成功 |
| Generation MCP | custom登録/版管理・v3合成/qualification・Runtime evidence/delegation/cleanupを削除。基本/native生成と状態保護を保持 | [#69](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/69) / [c3f8eee](https://github.com/flamoris-jp/flamoris-generation-mcp/commit/c3f8eee64283aab3e148c20ec737bc8002edb66a) | ローカル444件。lint/format・wheel/sdist・installed wheel・Docker CI成功 |
| AI Runtime | Generation専用media loweringと依存テスト/文書だけを削除。native ExecuteFlow/ExecutionPlanを維持 | [#25](https://github.com/flamoris-jp/flamoris-ai-runtime/pull/25) / [f5a3de5](https://github.com/flamoris-jp/flamoris-ai-runtime/commit/f5a3de5a1f53622f0fc8ca9124901ee7d1345e7d) | ローカル27 CTest。Developer/native・警告をerror扱いするbuildとC++ CI成功 |
| MCP Hub | v3例と7custom toolをcatalogから削除。保持23toolと整合。外部routingを維持 | [#37](https://github.com/flamoris-jp/flamoris-mcp-hub/pull/37) / [e529145](https://github.com/flamoris-jp/flamoris-mcp-hub/commit/e529145fe3ee3b35281715b6e74d9b329630dc7c) | ローカル157件。lint/format・wheel/sdistとCI成功 |
| 全体文書 | 実装済み内部接続・Generation互換経路・将来Controllerを区別し、親/子Issueへ証拠を記録 | [AI #20](https://github.com/flamoris-jp/flamoris-ai/pull/20) / [b105fb1](https://github.com/flamoris-jp/flamoris-ai/commit/b105fb1164b7bcbe0797c4f3aa707f70e6be9ca7) | 変更7文書のレビュー、diff/local link検証。このrepoにはCI workflowなし |

GPU Node Managerは [#11](https://github.com/flamoris-jp/flamoris-gpu-node-manager/issues/11) で境界監査だけを行いました。基準は [e2de4bd](https://github.com/flamoris-jp/flamoris-gpu-node-manager/commit/e2de4bd4e24502dede6f0446c99de309f9ca9afa)。共通RuntimeManager/host lockと任意evidence安全portを保持し、ファイル・profile・実機・evidenceは変更していません。この監査で新しいテストやlive runtime確認を行ったとはしていません。

### 4.3 接続と保存データについて確認した範囲

Studioの5件の接続テストは、実際のGateway → Agent HTTP app → Agent session → shared provider adapterを通します。principal/conversation storeとprovider HTTPはsynthetic fixtureです。二principal、messageのtrusted/untrusted role、request/session/conversation identity、public provenance、送信前の拒否、権限失効、異常/partial結果と自動再送しない動作を確認しました。durable DBの保証は各repoのPostgreSQL suiteで別に検証しました。

保持したgenerationは、元のschema-1 Image/LoRAと、schema-4 Speech・schema-5 Music・schema-6 transcriptionのnative recipeです。設定やCIの成功は、実際のモデル/GPUでの品質・生成成功を証明しません。

旧custom recipeの実行は明示的に拒否します。旧custom/delegatedのactive debtは元の `active.json` とunknown/busy予約を保持し、新packageからpoll・resubmit・cancel・clearしません。固定エラーは `retired_feature_requires_reconciliation`。保存済み定義・input・asset・会話・grant・evidenceをソース削除で消していません。

Studioの元のbuiltin Imageは参照画像を受け付けません。古いcustom/v3選択は、利用者が対応builtinを明示的に選び直すまで実行不可です。既存input/upload/assetと未確定executionの削除防止は残っています。これはcleanup受け入れ時の記録です。後続の外部ChatGPT向け参照画像実装は4.9を参照し、Studio Image UIの追加とは区別します。

詳細なinventoryと互換条件は [Generation retirement](https://github.com/flamoris-jp/flamoris-generation-mcp/blob/main/docs/LEGACY_RETIREMENT.md)、[Agent internal execution](https://github.com/flamoris-jp/flamoris-ai-agent/blob/main/docs/INTERNAL_EXECUTION.md)、[Studio cleanup](https://github.com/flamoris-jp/flamoris-studio/blob/main/docs/ARCHITECTURE_CLEANUP.md) にあります。

### 4.4 追加の全体レビュー（2026-10-05、main反映）

| リポジトリ | 追加修正 | 受け入れmerge commit |
| --- | --- | --- |
| Generation | [#70](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/70)：旧runbook 9本とdefinition/evidence request seamを削除。native／data／unknown保護を保持 | [02ce5e2](https://github.com/flamoris-jp/flamoris-generation-mcp/commit/02ce5e23f2c6cd311181169e36e58a0eb6eb6ff4) |
| Studio | [#64](https://github.com/flamoris-jp/flamoris-studio/pull/64)：旧runbook 4本と参照／固定サイズ実行分岐を削除。Imageの認可・設定再確認と異常応答のunknown保存を追加 | [deb0dd9](https://github.com/flamoris-jp/flamoris-studio/commit/deb0dd9f796e3f47b3eb35ed631ea9cacb18ebdd) |
| Agent | [#41](https://github.com/flamoris-jp/flamoris-ai-agent/pull/41)：現行HTTP／shared direct executionへphase・運用文書を一致 | [4b8245a](https://github.com/flamoris-jp/flamoris-ai-agent/commit/4b8245a32d093d91ac737cb70cf5396050bd3bca) |
| Controller | [#3](https://github.com/flamoris-jp/flamoris-generation-controller/pull/3)：削除済みscopeと将来の最小contractを区別 | [c29d5cf](https://github.com/flamoris-jp/flamoris-generation-controller/commit/c29d5cff565669c6e0c771e5923f211cdbd0b26f) |
| Runtime | [#26](https://github.com/flamoris-jp/flamoris-ai-runtime/pull/26)：実装済みPhase Cと将来external facadeを区別 | [8227502](https://github.com/flamoris-jp/flamoris-ai-runtime/commit/8227502c77ac6cf13b1a412c984f429787b77963) |
| Hub | [#38](https://github.com/flamoris-jp/flamoris-mcp-hub/pull/38)：Studio GenerationだけのMCP互換例外を明記 | [5b54c77](https://github.com/flamoris-jp/flamoris-mcp-hub/commit/5b54c77d3df97613723b53eb5ce1931c93833268) |
| GPU Node Manager | [#12](https://github.com/flamoris-jp/flamoris-gpu-node-manager/pull/12)：独立host portと廃止済みGeneration consumerを区別 | [2f55fb7](https://github.com/flamoris-jp/flamoris-gpu-node-manager/commit/2f55fb74b986b7fa9c0eceb00cab2bd94187fdca) |
| Intelligence | 現行source／103 testsを再確認。追加ソース変更なし | 追加PRなし。4.2の基準を維持 |
| AI | [#23](https://github.com/flamoris-jp/flamoris-ai/pull/23)：レビュー記録に加え、README／AGENTS／現行設計から完了済み削除手順・旧機構の説明を整理。ROADMAPを残作業中心へ更新 | 本記録を含むPRのmerge commitを参照 |
| 組織 `.github` | [#28](https://github.com/flamoris-jp/.github/pull/28)：組織READMEの日英責務マップを現行接続へ一致。曖昧なWorkflow説明・旧階層図を整理し、Controller未実装とGeneration互換経路を明記 | [94d40e8](https://github.com/flamoris-jp/.github/commit/94d40e8a4f5f5628591c1fddef9f7ae0303bb438) |

2026-10-05の「全部マージ」指示に基づき、レビュー済みheadを指定してowner7PRと組織READMEをsquash mergeしました。各merge treeが検証済みheadと一致することも確認。AI #23に全体の受け入れ記録を集約しています。マージ前の6 owner workflowは正確なPR headで全て成功。ローカル検証との差は[レビュー記録](docs/REVIEW_2026-10-05.md#ci受け入れ記録)を参照。Controller／実機操作／新しいreference featureは再開していません。

組織READMEの追補確認とAI文書整理では、完了したソース監査を繰り返さず、現行案内の記述だけを更新しました。開発ステータスの生成領域は変更せず、既存sync helperのoffline idempotence・日英リンク・相対／ownerリンク・見出し・diffを確認。受け入れ履歴、実機の互換／回復条件と保存データの保護は保持しています。

### 4.5 Controller実装準備の再開（2026-10-05）

この節は準備scopeの受け入れ履歴です。続くコード実装と現在の状態は4.6を参照します。

ユーザーはControllerを共通の生成制御層として進める方針を選び、まずControllerのREADME・AGENTSとAI全体の実装方針の更新を指示しました。Fの一律保留を今回の文書整備へ変更します。Controllerコード、Generation/Studioソースの切り出しと実機cutoverはまだ行っていません。

今回の文書PRで、[Controller実装方針](https://github.com/flamoris-jp/flamoris-generation-controller/blob/ba9f3856517b56dad509f757b73cdcdc00ed5b6e/docs/IMPLEMENTATION.md)にretained sourceのclass/module inventory、MCP/Studioに残す責務、単一state owner、未決定のDTO/auth/hosting、段階的な受け入れを記録します。Generation `02ce5e23f2c6cd311181169e36e58a0eb6eb6ff4`、Studio `deb0dd9f796e3f47b3eb35ed631ea9cacb18ebdd`を確認した準備基準で、将来のcode taskでは最新ソースを再照合します。

[Controller #4](https://github.com/flamoris-jp/flamoris-generation-controller/pull/4) と [AI #24](https://github.com/flamoris-jp/flamoris-ai/pull/24) が今回の更新です。両PRはmergedです。Controller main `4b6babf08cf7613fc15d71b541a57296790fa4a0`、AI main `bebbe3d753b4b3f3544b1393def7947c8c8c9932`で準備を受け入れました。以前のcleanup受け入れは4.2／4.4のままです。具体的なコード実装はFの最小契約・状態所有者の決定に続くscopeとし、live作業や新しい参照画像を自動追加しません。

検証：変更したMarkdown 13文書、相対リンク50件・見出しanchor 7件、inventoryのソースpath 29件とdiff whitespaceを確認しました。runtime/live providerテストはこの文書更新では実行していません。

### 4.6 Controller実装と対応するcallerソース（2026-10-05）

この節は初回実装・検証の固定記録です。続くレビュー修正後の最新headと検証は4.7を参照します。

続く「controllerの実装お願い」というユーザー指示で、文書準備からコード実装と対応caller接続へ進みました。抽出前にController #1へpackage／最小契約／service permission／同居hosting／一つのreservation ownerを記録し、最新mainのGeneration・Studioソースと保存形式を照合しました。

| リポジトリ | 実装した内容 | open PR / 固定head |
| --- | --- | --- |
| Controller | retained domainを一度だけ抽出。MCP-free package、shared runtime／close、output-root lifetime lock、strict authenticated HTTP API | [#5](https://github.com/flamoris-jp/flamoris-generation-controller/pull/5) / `640a5bd48c76e4bf736e9a3589c216123ccd18b3` |
| Generation MCP | 23tool／signed ingress／SDK変換を保持し、同じControllerへdelegate。内部HTTPを同居。秘密・transport設定をcoreから分離、固定依存とoffline Docker wheel install | [#71](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/71) / `15a7b203b9149c11967acaf59bcec9273bdd553d` |
| Studio | MCP client／Hub namespaceを削除し、直接JSON／binary HTTPへ変更。既存認可・history・opaque mapping・unknown fenceを保持。DB migrationなし | [#65](https://github.com/flamoris-jp/flamoris-studio/pull/65) / `5f059c6b1e28f69865fbd488da31a1f1f9ca9147` |
| AI | 本書とREADME／AGENTS／architecture／roadmap／ecosystem／Studio案内を実装PRと整合 | 本記録を含む文書PR。旧cleanupの受け入れ記録は保持 |

Generation／Studio test extraはControllerの上記commitを正確にpinします。最初のhostは既存Generation MCP HTTP processで、一つのControllerを外部MCPと内部HTTPから共有します。独立daemon／port／JobStoreを追加しません。`controller-authority/owner.lock`はprovider構築・recoveryの前に取得し、別processも拒否します。dispatchではroot／namespace／lock identityを確認し、shutdownでもjob journalを消しません。違うroot／hostや旧pre-lock binaryの排他は保証しないため、実機では旧ownerをdrain/reconcile・停止してから切り替えます。

内部APIはPOST `/api/v1/generation/{operation}`。32–512文字のprivate service tokenで認証し、trusted Studio backendにbounded operation surfaceを許可します。Studio user identity／provenance／upstream IDをアクセス権に変換しません。JSON／headersからtrusted contextを注入できず、Studioがuser ownershipと送信前／公開前の再確認を維持します。設定のない内部APIはunavailable、外部MCPは利用可能です。外部Hub credential／signed provenance secretとは別の設定です。

保持するschema 1/4/5/6、recipe/job/input/asset ID、provider/storage key、active.json／archive／lease／copy ledgerの形式を変更せず、旧custom/v3を復活させていません。timeout／未確定acknowledgement／journal commit／restartをresubmitの根拠にせず、ControllerとStudioがそれぞれのunknown reservationを保持します。

ローカル検証：Controller 276件、MCP facade／ingress 194件、Studio PostgreSQL backend 362件に加えてmalformed response 3件、HTTP／実adapter接続32件、画面101件とTypeScript/Vite buildが成功。元のGeneration domain 444件を移動先込みで維持し、新しい単一所有者／認証／共有admissionを追加しました。core／facadeのlint/format・sdist/wheel build、MCP/Starletteなしのinstalled coreとinstalled MCP stdio／HTTP smokeが成功しています。実GPU／provider／本番DB／有料APIは使っていません。

CI：上記の正確な最終headですべて成功。[Controller CI](https://github.com/flamoris-jp/flamoris-generation-controller/actions/runs/37264463332) はPython 3.11/3.12とMCP-free installed wheel、[Generation CI](https://github.com/flamoris-jp/flamoris-generation-mcp/actions/runs/37265896760) は194 tests・lint/format・installed stdio/HTTP・Docker、[Studio CI](https://github.com/flamoris-jp/flamoris-studio/actions/runs/37265651569) はPostgreSQL 17の365 tests・画面101 tests・build・production Dockerを確認しました。Generationの初回CIはdomain移動後のDocker smoke import残存とprivate lock directoryのtest cleanupで失敗し、follow-up headで修正済みです。AI文書にはCI workflowがなく、変更8文書の差分・相対リンク42件と見出し・実装との整合を確認しました。ソースのmergeと実機受け入れは未完了です。

### 4.7 Controllerのレビュー・修正ループ（2026-10-05）

この節は初回レビュー修正の固定記録です。後続の再レビュー・main受け入れは4.8を参照します。

ユーザーのレビュー・修正ループ指示に基づき、4つのopen PRの正確なhead、core／HTTP／MCP／Studioの責務・lifecycle・認証・保存形式・不確定処理と文書を再確認しました。[詳細レビュー記録](docs/CONTROLLER_REVIEW_2026-10-05.md) に再現・修正・検証を記録しています。

3件を修正しました。終了時に実行中の呼び出しより先に所有権lockを解放する問題は、admitted callのdrainと一つのshield付きcleanup taskで解消。Studioのslow responseは、接続／headers／全streamの絶対期限とupload exchangeの期限で制限。モデル一覧に出る長いIDの取得拒否は、保持された1024 UTF-8 byteのmodel nameとkind prefixを受け付けるDTOで解消しました。新しい型名や保存形式への移行ではありません。

| PR | レビュー修正後の固定head | 最終CI |
| --- | --- | --- |
| [Controller #5](https://github.com/flamoris-jp/flamoris-generation-controller/pull/5) | `b57140954c8bc8176d882a053df70f00fad2be31` | [Controller CI](https://github.com/flamoris-jp/flamoris-generation-controller/actions/runs/37287862226)：success |
| [Generation #71](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/71) | `a580b15fe9f29ec31d50558744d33858c309181a` | [Python CI](https://github.com/flamoris-jp/flamoris-generation-mcp/actions/runs/37288168566)：success |
| [Studio #65](https://github.com/flamoris-jp/flamoris-studio/pull/65) | `e7c050c9f8067f7f976703ada139cdaf5301b7a8` | [Python Studio CI](https://github.com/flamoris-jp/flamoris-studio/actions/runs/37288175782)：success |
| [AI #25](https://github.com/flamoris-jp/flamoris-ai/pull/25) | 本記録とレビュー文書を含むPR | CI workflowなし。文書・リンク・source整合を検証 |

ローカルでController 280件、Generation 194件、Studio PostgreSQL 16で372件が成功。11件の境界／回帰テストを追加し、lint/format、3 packageのsdist/wheel、MCP/Starletteなしのinstalled core lifecycleとinstalled MCP stdio／HTTP smokeも成功しました。両dependentのcore pinは `b57140954c8bc8176d882a053df70f00fad2be31` へ揃えています。最新headのCIは全てsuccessで、StudioのPostgreSQL 17・画面101件・build・production Docker、Generationのinstalled wheelとDocker、ControllerのPython 3.11/3.12も確認しました。レビュー修正は完了し、merge／実機受け入れは未実施のまま区別します。

AI側は変更9文書、相対リンク45件と見出し、固定source／CI記録、文書と実装の整合、diff whitespaceを確認しました。初回の受け入れ履歴と今回の修正結果を分け、親／担当Issueと4PRへ最新head・検証を記録します。

### 4.8 Controllerの再レビューとソース受け入れ（2026-10-05）

ユーザーの「レビュー・修正ループと、問題なくなったらマージ」指示に基づき、4.7の修正後head、CI全job／step、競合とレビュー指摘を再確認しました。core lifecycle／strict HTTP／MCP同居runtime／Studio期限・認証・共有状態を再レビューし、追加の修正必須事項は見つかっていません。重点テストを再実行し、Controller 26件、GenerationのMCP／HTTP 27件、Studioの接続／実契約39件、合計92件が成功しました。全suiteとpackaging／Docker／画面の最終CIは4.7の正確なheadでsuccessのままです。

Controller → Generation MCP → Studioの順にexpected head SHAを指定してsquash mergeしました。全merge treeが検証済みheadのtreeと一致することをGitHubで確認しています。

| 対象 | accepted merge commit | 検証済みtree |
| --- | --- | --- |
| [Controller #5](https://github.com/flamoris-jp/flamoris-generation-controller/pull/5) | [bbabc38](https://github.com/flamoris-jp/flamoris-generation-controller/commit/bbabc38240e3af2bf4b2093951da90273b5659d8) | `ca27eaab5f84207d753e811a2f7932b65521f553` |
| [Generation #71](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/71) | [e592457](https://github.com/flamoris-jp/flamoris-generation-mcp/commit/e59245723ca0208b69cc8d3de4461a1eace596c9) | `99b0aea20abe630b4dec6a76ab6b30141de3876a` |
| [Studio #65](https://github.com/flamoris-jp/flamoris-studio/pull/65) | [cf11ef4](https://github.com/flamoris-jp/flamoris-studio/commit/cf11ef421bef4c944bb2aca51378ec21200d8a9a) | `f0b2f255ef33a4663a1d72608e28974eb30a6186` |
| 全体文書 | 本記録・active設計・レビュー履歴を含む[AI #25](https://github.com/flamoris-jp/flamoris-ai/pull/25)のmerge commitを参照 | CI workflowなし。変更9文書・相対リンク46件／見出し・source整合とdiffを検証 |

両dependentとDockerのcore pinは、CIで検証した`b57140954c8bc8176d882a053df70f00fad2be31`を維持します。マージ後も同じsource artifactを導入でき、履歴上のsquash commitへ依存を再指定する必要はありません。Controller #1のソースscopeを受け入れ、運用工程は本書Eと親AI #18へ引き継ぎます。既存Issue履歴・旧cleanup証拠は保持します。

F/Gのソース作業は完了です。この節の受け入れ時点では実機作業は未着手でした。後続の明示リリース指示に基づく固定成果物切替・gateway経路確認と、残るprovider／UI等の受け入れは4.12を参照します。任意custom構成の拡張は別scopeです。

### 4.9 実機投入前の2機能（2026-10-05、main反映）

ユーザーの「PROGRESS.mdを前提に、ChatGPTによるComfyWorkFlow登録と参照画像生成、LLM切替時の会話引継ぎ」という依頼に基づくソース実装です。当初は実装・テスト・レビュー可能なDraft PRまで進め、続く「マージもお願い」の明示指示でmainへ反映しました。最新headとbase、全CI成功、競合なし・レビュー指摘なしを再確認し、検証済みheadを指定してsquash mergeしました。実機deploy／restart、migration適用、grant／credential変更やlive推論は行っていません。既存main受け入れ記録4.8はそのまま保持します。

| 担当 | merged PR | 検証対象head | 最終CI |
| --- | --- | --- | --- |
| Controller | [#7](https://github.com/flamoris-jp/flamoris-generation-controller/pull/7) | `69b05d0897a94f5d174335f8d849ca9e1f9488ac` | Python 3.11/3.12各291件、lint/format・build・installed MCP-free core成功 |
| Generation MCP | [#72](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/72) | `bdc043f75db4455b59c3c08f94fe71b7ae4bd967` | 195件、lint/format・wheel/sdist成功 |
| Hub | [#39](https://github.com/flamoris-jp/flamoris-mcp-hub/pull/39) | `6d23bd1fb695349e21f27963963485bb949b68c7` | 159件、lint/format成功。25 schema/annotationの実MCP export一致を確認 |
| Agent | [#43](https://github.com/flamoris-jp/flamoris-ai-agent/pull/43) | `be43e282843c787544a481fccf60c548951e2b23` | PostgreSQLを含む206件、lint/format・wheel/sdist・installed wheel・container成功 |
| Studio | [#66](https://github.com/flamoris-jp/flamoris-studio/pull/66) | `87bb2ce2396ecb9347858432298be0e29b987c26` | PostgreSQL backend 376件、web 103件、TypeScript/Vite・container成功 |

最終headの成功run：[generation-controller](https://github.com/flamoris-jp/flamoris-generation-controller/actions/runs/37305721265)、[generation-mcp](https://github.com/flamoris-jp/flamoris-generation-mcp/actions/runs/37305804278)、[ai-agent](https://github.com/flamoris-jp/flamoris-ai-agent/actions/runs/37304935183)、[studio](https://github.com/flamoris-jp/flamoris-studio/actions/runs/37304326508)、[mcp-hub](https://github.com/flamoris-jp/flamoris-mcp-hub/actions/runs/37305563302)。ログから上記件数を確認しました。これらはsynthetic image／fake providerとPostgreSQL／UIのソース検証で、実GPU・live APIの受け入れではありません。

| 担当 | main受け入れcommit | 完全なmerge SHA |
| --- | --- | --- |
| generation-controller | [`8997cef`](https://github.com/flamoris-jp/flamoris-generation-controller/commit/8997cef0b575fec3657337dc97a9f90094279b13) | `8997cef0b575fec3657337dc97a9f90094279b13` |
| generation-mcp | [`962090a`](https://github.com/flamoris-jp/flamoris-generation-mcp/commit/962090ab73ccbe44d29744f279e0eb7418f0a918) | `962090ab73ccbe44d29744f279e0eb7418f0a918` |
| mcp-hub | [`a2aa33a`](https://github.com/flamoris-jp/flamoris-mcp-hub/commit/a2aa33adeb37f5fb43b1b5bf91ae8843f3080731) | `a2aa33adeb37f5fb43b1b5bf91ae8843f3080731` |
| ai-agent | [`78e5b92`](https://github.com/flamoris-jp/flamoris-ai-agent/commit/78e5b92fe474f7b05d12c6cbbc5569dfbaa22c1e) | `78e5b92fe474f7b05d12c6cbbc5569dfbaa22c1e` |
| studio | [`df8a2f0`](https://github.com/flamoris-jp/flamoris-studio/commit/df8a2f045554d05b62a176857aec0fc833c6bfaf) | `df8a2f045554d05b62a176857aec0fc833c6bfaf` |

各merge treeと上記CI検証済みheadのtreeが一致し、main refもmerge SHAと一致することを確認しました。Generation package／Dockerは検証済みController artifact `69b05d0897a94f5d174335f8d849ca9e1f9488ac`のpinを維持します。受け入れ記録を含む文書は[AI #26](https://github.com/flamoris-jp/flamoris-ai/pull/26)のmerge commitを参照します。このrepoにはCI workflowがなく、変更6文書の相対リンク・見出し・文書整合を確認しました。

**ComfyWorkFlowと参照画像：** 外部Generationに`comfy.register/get`を追加し、Hubの公開catalogを保持23tool＋2toolの25に整合しました。登録対象は標準checkpointを用いるbounded txt2img／img2imgのAPI graphです。参照画像はinit-imageとして受け取り、IPAdapter／ControlNet／任意custom nodeへの対応は含みません。新schema 7の不変・digest IDの定義を専用`comfy-definitions-v1`に保存し、`workflows.list`のdescriptorから選んで既存build/save/submitを利用します。旧schema 2/3、custom版管理、v3、qualification/Runtime bridgeは復活させません。

既存managed input契約でPNG/JPEG/WebP（8 MiB上限、pixel上限付き）を受け、leaseとComfyUI input-copy ledgerを共通Controllerが管理します。実機ではComfyUIと一致する`COMFYUI_INPUT_ROOT`が必要です。未確定submitはcopyと予約を保持し、自動replayしません。descriptorの`validated`と`live_provider_verified:false`は静的確認で、実GPU上の生成成功とは区別します。Studio Imageは既存builtinのままです。Hubはgraphを解釈せず、25toolのschema/annotationを実際のMCP exportと一致させ、古い23tool upstreamとの混在をforward前に拒否します。

**LLM切替と会話：** Studio Agent assistantの同じlogical session key、既存の応答、未送信質問を維持します。Agent内部`POST /api/v1/sessions/continue`で同じ認証principalの不変な子sessionを作り、元sessionを同一transactionでrevokeします。元の人格snapshotと発言provenanceを保持し、新しい発言には切替先modelを記録します。履歴は最大12message／64 KiBのrolling windowで、保存済み会話を削除しません。既存15分認可期限・session容量と最大31handoffは維持します。raw Intelligenceはone-shot、外部Agent MCP契約は変更しません。

切替先の利用許可、current membershipとremoteへの全context送信同意を再確認します。未確定／進行中turnは引き継ぎません。Studioはmetadata-onlyのdurable switch fenceをdispatch前に保存し、不確定時は新質問を止め、利用者の「切替確認」で同じrequest IDだけを再確認します。availability確認失敗後も新conversationを開始しないよう修正しました。definite reject後の再確認も再dispatch前にuncertainへ戻し、publicationではrow lock後にbindingを再照合します。Agent shutdownはhandoff worker失敗でもdrainを完了します。

Agent migration `005`とStudio Alembic revision `20261005_12`はソースのみ追加しました。Agentのlineageをretentionで失わないよう子から削除し、Studio downgradeは保存済みfenceを黙って消しません。MCP schema export用の一時CI workflowは最終差分から削除済みです。

この節は検証済みソース・CI・merge treeの記録です。互換なController/facade/catalogとAgent/Studioのmigration契約を保持し、保存データとunknown/no-replayを維持します。環境ごとの採用状況は本書で管理しません。


### 4.22 Real-ESRGAN単画像拡大のソース契約（1.4.0）

[Controller #38](https://github.com/flamoris-jp/flamoris-generation-controller/pull/38)と
[Generation #95](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/95)は、
upscale_model→upscale_modelsの正規分類、catalog IDに結び付くモデルSHA-256/native_scale承認、
宣言v1・画像recipe 10・記述子3による単画像拡大を実装します。モデル例は
RealESRGAN_x4plus.pthとrealesr-animevideov3.pthです。既存25ツール、管理入力、
単一Controller、出力検証とunknown/no-replayを維持し、汎用実行基盤は追加しません。

[Generation #96](https://github.com/flamoris-jp/flamoris-generation-mcp/pull/96)の
operator helperは、明示されたホスト設定を対象に、既存image/runtime設定の保持、
モデルhash確認、バックアップと安全な復旧を行います。14件の合成試験は、変更前拒否、
応答喪失時の照合、active/unknown予約の保持を検証します。CIは実機の構成や画質の証明ではありません。

汎用の制約と検証条件は[単画像拡大契約](https://github.com/flamoris-jp/flamoris-generation-controller/blob/main/docs/IMAGE_UPSCALE.md)
を参照してください。Studioは既存の宣言記述子・管理入力の契約を再利用します。
このソース対応は、特定の導入環境、写実的な質感、動画や別モデルの動作認定を意味しません。

## 5. 詳細ロードマップ

[Roadmap](docs/ROADMAP.md)はソースの残課題と必要なテストを記録します。
モデル・provider・宣言profileごとに要件を定義し、既存の所有者・認可・上限・不確定処理を保持します。
ソースの機能追加と、環境別の配置・設定・受け入れ作業は別々に認可・記録します。

## 6. 次のソース作業の開始条件

現行mainと対象Issueを読み、既存実装・未実装・CIの根拠を区別します。過去のPRや候補名だけで
新規機能の作業範囲を広げません。将来のSeedVR2・動画高画質化・RIFE・LTX連携は、それぞれの
モデル分類、管理入力、処理量・時間・保存上限、出力検証を定める独立したソース課題です。
完成済みの機能を再実装したり、独立した予約所有者や汎用schedulerを追加したりしません。

## 7. 担当Issueと読む文書

| 所有者 | 仕様・実装の入口 |
| --- | --- |
| AI調整 | [AI #18](https://github.com/flamoris-jp/flamoris-ai/issues/18)、[Architecture](docs/ARCHITECTURE.md) |
| Controller | [Controller #1](https://github.com/flamoris-jp/flamoris-generation-controller/issues/1)、[API](https://github.com/flamoris-jp/flamoris-generation-controller/blob/main/docs/API.md) |
| Generation facade | [Generation #67](https://github.com/flamoris-jp/flamoris-generation-mcp/issues/67)、[README](https://github.com/flamoris-jp/flamoris-generation-mcp) |
| 単画像拡大 | [Controller #37](https://github.com/flamoris-jp/flamoris-generation-controller/issues/37)、上記4.22 |
| Studio | [Studio](https://github.com/flamoris-jp/flamoris-studio)、[UI境界](docs/MULTIMODAL_STUDIO_ARCHITECTURE.md) |
| Agent / Intelligence | [Agent](https://github.com/flamoris-jp/flamoris-ai-agent)、[Intelligence](https://github.com/flamoris-jp/flamoris-intelligence-mcp) |
| Runtime / GPU lifecycle | [Runtime](https://github.com/flamoris-jp/flamoris-ai-runtime)、[GPU Node Manager](https://github.com/flamoris-jp/flamoris-gpu-node-manager) |

## 8. 別スレッドでのソース作業の再開

1. current mainの本書・AGENTS.md・対象仕様とIssueを読む。
2. 対象PRのhead・CI・mergeを確認し、現行ソースと照合する。
3. 利用者の現在の認可範囲と、他の作業との重複を確認する。
4. 仕様変更、実装、CI、ソース受け入れと未実装事項だけを公開資料へ反映する。
5. 環境固有の状態確認・受け入れが必要なら、非公開運用資料と正規の観測手段を別途利用する。
   結果を公開PROGRESS・Issue・PRへ転記しない。

## 9. 文書の境界

2026-12-10に環境固有の導入・実行記録を非公開運用資料へ移し、本書をソース記録に整理しました。
既存のソースレビューとCIの節番号・参照は維持しています。Gitの過去履歴は書き換えていません。
