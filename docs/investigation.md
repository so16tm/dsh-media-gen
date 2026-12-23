# 段階0 接続調査メモ

> 調査日：2026-10-14  
> 対象：DeepSeek Harness `deepseek-ai/deepseek-harness` master（commit `d743267`、`0.2.1-alpha.2`）、OpenRouter 公式ドキュメント  
> 方針書：[`docs/policy.md`](./policy.md)（v1.1）  
> パスは DSH リポジトリのルートからの相対パス。「推測」と書いた箇所は未検証。

## 1. 結論

方針書の設計は **おおむねそのまま実現できる**。ただし次の 4 点は方針書の想定と違うため、段階1の前に設計へ反映する。

1. **DSH 本体に日本語はない。** 同梱ロケールは `zh` と `en` だけ。ロケール ID も `ja-JP` ではなく `ja` 形式。日本語にするには、プラグインが DSH に「日本語」言語パックを登録する必要がある（§4）。
2. **プロバイダーの baseURL と接続方式を返す専用 API はない。** `ctx.llm` は ID と名前しか返さない。設定サービス経由でプロファイルを読む方式になる（§2）。
3. **動画は attachment の対象外。** 画像は既存の添付・画像ギャラリーに乗るが、動画は保存と表示を自前で用意する（§5）。
4. **jobs サービスは再起動で消える。** 動画ジョブの永続化は `storage-domain` で自前実装し、再開と通知は `schedule` パッケージの方式をまねる（§6）。

## 2. プロバイダー設定の共有（方針書 §4）

| 項目 | 結果 | 根拠 |
|---|---|---|
| プロバイダー一覧 | `ctx.llm.listProviders()` は `{id, name}` のみ。`listConfigurableProviders()` は `{provider, displayName, settingsNs, settingsPath}` を返す | `packages/llm/llm/src/index.ts:470-473, 542-545` |
| OpenRouter の表現 | **専用アダプターはない**。`llm-pi-ai` の汎用プロファイル（ルートキー `openrouter`、`api: 'openai-completions'`） | `packages/llm/llm-pi-ai/tests/config.spec.ts:25` |
| baseURL / 接続方式 | `llm-pi-ai` のプロファイル `{apiKeyEnv, api, baseURL}` の中にしかない。`settingsNs` + `settingsPath`（例 `['providers','openrouter']`）で `ctx.settings.describe()` から読める（**推測、要実機確認**） | `llm-pi-ai/src/config.ts:92-104`、`src/index.ts:131-135`、`settings/settings/src/index.ts:302-338` |
| 秘密値の取得 | プロファイルの `apiKeyEnv`（CredentialRef）を `ctx.credentials.resolve(ref)` で解決。**キャッシュ禁止、毎回 resolve** | `credentials/credentials/src/index.ts:277-284`、手本は `llm-pi-ai/src/index.ts:186-204` |
| 変更通知 | `llm/adapters-updated`、`settings/document-updated`、`credentials/reference-updated` | `llm/llm/src/types.ts:12-24` ほか |
| 生成 API の既存サポート | **なし**。llm の出力はテキスト専用で、画像専用モデルはルートから除外される | `llm/llm/src/types.ts:74-77, 452-463`、`llm-pi-ai/src/catalog.ts:168-178` |

**設計への反映**
- `ProviderBridge` は「`listConfigurableProviders` → settings でプロファイルを読む → `credentials.resolve`」の 3 段にする。読み取り箇所はこのクラスに閉じ込め、`llm-pi-ai` の設定形式が変わったときの影響をここだけに限定する。
- 生成リクエストは llm の stream を使わず、自前の HTTP 呼び出しにする。Base URL は `https://openrouter.ai/api/v1` を前提に、プロファイルの baseURL から組み立てる。
- 将来は DSH 本体に「プロバイダー接続情報の参照 API」を提案する余地がある（方針書 §3 の「小さな共通サービス」）。
- 注意：プロセス内のプラグインは任意の CredentialRef を resolve できる（呼び出し元ごとのアクセス制御はない、`credentials/README.md:177`）。本プラグインは、選んだプロバイダーの `apiKeyEnv` 以外を読まない。

## 3. プラグインの構成とツール登録（方針書 §3, §7）

- **エントリ**：`export const name` / `export const inject` / `export const Config = Schema.object(...)` / `export function apply(ctx, config)`（`docs/user/develop/basic/index.md:17-27`、`config.md:19-45`）。
- **配布**：`package.json` の `"dsh": { "bundle": { "patch": "./cordis.patch.yml" } }` と patch の `insert` 行（`docs/user/develop/basic/publish.md:35-62`）。`@deepseek-ai/dsh-*` は peerDependencies と devDependencies の両方に書く。読み込み時に peer の範囲がバージョン照合される。
- **インストール**：`dsh plugin add ./pkg | github:u/r#sha | npm名`、または Web の Plugins 画面。
- **最小実例**：`packages/experimental/cot-translation-bundle`（host + client 構成）。
- **ツール登録**：`ctx.tools.register(defineTool({ name, description, parameters, output: {schema, render}, execute, timeoutMs }))`（`docs/cookbook/adding-a-tool.md:9-35`）。
- **ツール説明の言語**：モデル向けの `description` は単一文字列で、ローカライズ機構はない。英語固定にする。ユーザー向けの表示はクライアントの `tool.call.toolview` スロットで翻訳する。
- **承認**：`ctx.approval.request()`。`allowed-once` だけを許可として扱う（`interaction/user-approval/src/index.ts:215`）。課金を伴う生成の前確認に使える。
- **実行上限**：回数やレートを制限する汎用機構はない。上限は本プラグインの Config で持つ。
- **設定画面**：Config スキーマからフォームは自動生成されない（`settings/settings/README.md:39`）。`plugins.bundle.config` スロットに自前のフォームを登録し、client 側を別にビルドする（`docs/cookbook/adding-a-settings-card.md`）。

## 4. 日本語・英語ロケール（方針書 §8）

| 項目 | 結果 | 根拠 |
|---|---|---|
| ロケール機構 | クライアント側の `ctx.locale` のみ。Host 側は設定値 `locale.preference` を保存するだけ | `packages/client/locale/src/` |
| 同梱言語 | `LOCALE_IDS = ['zh', 'en']`。**日本語なし** | `client/locale/src/locale-settings.ts:47` |
| 現在ロケール・変更通知 | `getSnapshot().active`、イベント `locale/change`、`subscribe()` | `client/locale/src/client/index.ts:74-96, 227-238` |
| 言語の追加 | `ctx.locale.addLanguage({ id: 'ja', label: '日本語', fallback: 'en' })`。追加すると設定画面の言語一覧に出る。同じ ID が既にあると throw | 同 `:275-279` |
| 辞書登録 | `ctx.locale.register(ns, 'en', dict)` / `register(ns, 'ja', dict)`。キーはフラット、`{name}` で差し込み | 同 `:388-423`、実例 `extensions/ui-cordis/src/client/locales.ts` |
| フォールバック | 名前空間内で ja→en、次に `common` 名前空間、最後はキー文字列そのもの | 同 `:466-472` |
| 書式化 | 共通ユーティリティはない。辞書に `'time.locale': 'ja-JP'` を持たせて `Intl` に渡す方式が既存実例 | `client/ui-schedule/src/client/frequency-locales.ts:15` |
| プラグイン名の翻訳 | `locale/en.json`（必須）と `locale/ja.json` に `{"meta": {"title","description"}}` | `boot/app-boot/src/package-meta.ts:124-179` |

**設計への反映**
- 内部の言語 ID は DSH の流儀に合わせて `ja` / `en` とする。方針書の `ja-JP` / `en-US` は、`Intl` に渡す書式ロケールとして使う。
- **決定（2026-10-14）**：本プラグインは日本語の言語パックを **追加しない**（`addLanguage` は呼ばない）。辞書は `en` と `ja` を登録する。DSH 側に `ja` 言語が登録されていて、それが選ばれているときだけ日本語で表示し、それ以外（`zh` を含む）は `en` にフォールバックする。
- **前提（2026-10-14）**：DSH 本体の日本語ロケール（言語 ID `ja`）は別リポジトリ [so16tm/dsh-locale-ja](https://github.com/so16tm/dsh-locale-ja) で開発中。本プラグインは `ja` が存在する前提で、`en` と `ja` の辞書を常に登録する。
- 方針書 §8 の「日本語は MVP 必須」は、「日本語辞書を MVP から同梱し、DSH に日本語が入っていれば日本語で動く」と読み替える。

## 5. 成果物の保存と表示（方針書 §6, §7）

- **画像**：`ctx.attachments.saveImage({data, mediaType, name})` で保存し、ツール結果に `{type:'image', attachment: ref}` を返すと、既存の画像表示に乗る。参照実装は `fs/tool-fs/src/read-image.ts:191-271`。PNG / JPEG / WebP / GIF に対応し、サイズ上限あり。OpenRouter の応答は Base64 なので、そのままデコードして渡せる。
- **動画**：attachment は動画を扱わない（`attachment/README.md:12`）。サイドバーのプレビューでも mp4 は非対応。案は次の 2 つ。
  - 作業ディレクトリに mp4 を書き、組み込みの `present` ツールで成果物カードとして示す（`deliverables/tool-present/src/index.ts`）。
  - `ctx.documentPreviews.register({extensions: ['mp4','webm'], ...})` で動画プレビューを追加する。
  - 段階2では、まず前者で保存と提示を行い、プレビュー追加は段階3以降にする。
- **バイナリ書き込み**：`ctx.fs` はテキスト書き込みしか持たない。ローカル実行前提で Node の fs を使う（SSH / サンドボックス環境での挙動は未検証）。

## 6. 動画ジョブの永続化と再開（方針書 §6）

- `ctx.jobs` はプロセス内のみで、再起動すると消える（`jobs/jobs/README.md:55, 126`）。
- 永続化には `ctx.storageDomain.open(defineDomain({...}))` を使う（`storage/storage-domain/README.md:34-56`）。
- 再起動後にセッションへ結果を届ける手本は `schedule` パッケージ。`sessionController.resolveAgent` でセッションを復元し、`agent.followup()` で通知する（`schedule/schedule/src/runtime.ts:123`）。
- 構成：ジョブ ID・providerId・条件を storage-domain に保存し、`apply` 時に未完了ジョブのポーリングを再開する。完了したら followup で通知する。

## 7. OpenRouter API の最新仕様（方針書 §5, §6）

| 項目 | 内容 |
|---|---|
| 画像モデル一覧 | `GET /api/v1/images/models` → `{data: [{id, name, architecture, supported_parameters, endpoints}]}`。`supported_parameters` は enum / 範囲 / 真偽値。料金は一覧になく、`/images/models/{id}/endpoints` の `pricing[]`（`billable, unit, cost_usd, variant`）にある |
| 動画モデル一覧 | `GET /api/v1/videos/models` → `supported_resolutions / aspect_ratios / durations / frame_images`、`generate_audio`、`seed`、`pricing_skus`（文字列マップ、キーの種類は固定でない） |
| 一覧の認証 | 仕様上は Bearer 認証。実際はキーなしでも 200 が返る（明記はない） |
| 画像生成 | `POST /api/v1/images`、**同期**。応答は `{data: [{b64_json, media_type}], usage: {cost}}`。**Base64 のみ**。`n` は 1〜10、`input_references` は最大 16。残高が $1 以下だと 402 |
| 旧方式 | chat/completions の画像出力も使えるが、**新しい画像モデルは Image API にのみ追加**される。Image API を採用する |
| 動画生成 | `POST /api/v1/videos` が 202 を返す → `GET /videos/{id}` でポーリング（推奨例 30 秒）→ `GET /videos/{id}/content?index=0`（要 Authorization） |
| ジョブ状態 | `pending / in_progress / completed / failed / cancelled / expired`（終端は後ろの 4 つ）。方針書の 4 状態に `cancelled` と `expired` を追加する |
| 取消 API | **確認できず**。方針書どおり、ローカル監視の停止を「キャンセル」と表示しない |
| webhook | `callback_url`（HTTPS、HMAC 署名付き）。ローカル DSH では受けにくいので、MVP はポーリングにする |
| 未記載 | 成果物の保持期間、失敗ジョブの課金有無。完了後すぐにダウンロードして保存する |

出典：[画像モデル一覧](https://openrouter.ai/docs/api/api-reference/images/list-image-models)、[画像生成](https://openrouter.ai/docs/api/api-reference/images/generate-an-image)、[Image API 告知](https://openrouter.ai/blog/announcements/image-api/)、[動画モデル一覧](https://openrouter.ai/docs/api/api-reference/video-generation/list-all-video-generation-models)、[動画ジョブ登録](https://openrouter.ai/docs/api/api-reference/video-generation/create-videos)、[ジョブ状態](https://openrouter.ai/docs/api/api-reference/video-generation/get-videos)、[動画取得](https://openrouter.ai/docs/api/api-reference/video-generation/list-videos-content)、[動画生成ガイド](https://openrouter.ai/docs/guides/overview/multimodal/video-generation)

## 8. 方針書 §11 チェックリストの回答

- [x] プロバイダー設定・資格情報参照の正式 API → **一部あり**。一覧と秘密値の解決は正式 API。baseURL・接続方式は settings 経由で読む（§2）。
- [x] ロケール / i18n API → **あり（クライアント側）**。日本語は同梱されていないので、言語パックを登録する（§4）。
- [x] 日英ローカライズの範囲とフォールバック → UI・通知・エラーは辞書で翻訳できる。モデル向けのツール説明は英語固定（§3, §4）。
- [x] OpenRouter の設定表現と生成 API パス → `llm-pi-ai` の `openrouter` プロファイル。生成 API は baseURL から組み立てる（§2, §7）。
- [~] モデル一覧の権限・アカウント別の利用可否 → 一覧 API はキーなしでも返るため、アカウント別の可否は判定できない。実行時の 401/402/403 で扱う。
- [x] ツール結果での画像・動画の表現 → 画像は attachment。動画は自前で保存して `present` で提示する（§5）。
- [x] ジョブ永続化・再起動時の回復 → storage-domain と schedule 方式（§6）。
- [x] 画像・動画 API の最新仕様 → §7。
- [x] 対象 DSH バージョンと互換性方針 → `0.2.0-rc.2` 以上 `0.3.0` 未満（2026-10-14 決定。2026-12-23 に `0.4.0` 未満へ広げた、§15）。調査は `0.2.1-alpha.2` で行ったため、`0.2.0-rc.2` との差分は §10 に記録する。

## 9. 段階1に進む前に決めること

1. ~~日本語言語パックの扱い~~ → 追加しない（§4 の決定）。
2. **実機確認**：§2 の「settings からプロファイルを読む」経路と、OpenRouter への実通信は、DSH を動かせる環境と OpenRouter の API キーで確認する必要がある。この作業環境からは openrouter.ai へ直接通信できなかった。

## 10. 0.2.0-rc.2 との差分（2026-10-14）

実機確認に使う DSH が `0.2.0-rc.2` だったため、対象をこのバージョンに合わせた。本プラグインが使う API のうち、差分があったのは次の 1 点だけだった。

- `workingDirectory` サービス（`@deepseek-ai/dsh-working-directory`）は `0.2.0-rc.2` に存在しない。`present` ツールは `exec.agent.session.header.cwd` から作業ディレクトリを得ている（`packages/deliverables/tool-present/src/index.ts`）。本プラグインは、サービスがあればそれを使い、なければセッションヘッダーの `cwd`、それもなければ Host プロセスの作業ディレクトリを使う。
- `llm.listConfigurableProviders()`、`settings.describe()`、`credentials.resolve()`、`attachments.saveImage()`、`tools/pre-execute` の `displayReason`、`llm-pi-ai` のプロファイル形式は `0.2.0-rc.2` でも同じだった。

## 11. 0.2.1-rc.2 との差分（2026-10-18）

DSH の最新版 `0.2.1-rc.2` に対し、本プラグインが使う API を `dsh-v0.2.0-rc.2` と `dsh-v0.2.1-rc.2` のタグの差分で確かめた。壊れる変更はなく、コードの修正は要らなかった。peer の範囲 `>=0.2.0-rc.2 <0.3.0` は、DSH が `includePrerelease: true` で照合するため `0.2.1-rc.2` を含む（`packages/boot/app-boot/src/plugin-compatibility.ts`）。

- `workingDirectory` サービスが既定で入るようになった（`packages/bundle/base/cordis.patch.yml`）。本プラグインは §10 のとおりサービスを優先するので、`cd` 後の作業ディレクトリに保存する。
- 資格情報は、保存した値が環境変数より優先されるようになった。本プラグインも `credentials.resolve()` を通すので DSH と同じ値を使う。
- Connection の fetch ルートは所有者だけが使えるようになった。ブラウザーは所有者なので、本プラグインの `/api/media-gen.*` はそのまま使える。
- `tool.call.toolview` のスロットから `hookContext` / `inject` がなくなり、入力欄の下書きにコマンドのチップが入った。本プラグインはどちらも使っていない。
- `listConfigurableProviders()` に `defaultBaseURL` などの任意項目が増えた（OpenRouter は `https://openrouter.ai/api/v1`）。本プラグインは今の定数で足りるので使っていない。
- 動画は今も attachment の対象外。

クラウドで `@deepseek-ai/dsh@0.2.1-rc.2` の web プロファイルに `main`（`f1caca6`）を `dsh plugin --profile web add git+https://...` で入れ、模擬 OpenRouter で次を確かめた：エージェントからの画像生成（承認カード・保存・表示・料金）、動画ジョブの登録・完了の保存とセッションへの通知、`/image`（`--yes` なしの見積もりと生成）、生成カードからの生成、「チャットに使う」、設定画面の表示と保存。

## 12. 0.2.1-rc.3 との差分（2026-10-24）

DSH の最新版 `0.2.1-rc.3`（npm の `next`）に対し、`dsh-v0.2.1-rc.2` と `dsh-v0.2.1-rc.3` のタグの差分で、本プラグインが使う API を確かめた。壊れる変更はなく、コードの修正は要らなかった。

- 差分は、ナビゲーションの項目をピン留め・解除できる「More」メニュー（`sidebar.panellist.actions`、`sidebar.right.tab.guide.actions` の追加と `entry-customization` プラグインの同梱）、DeepSeek の API キー経路が公式の `/models` 一覧に従う変更、ツールチップの見た目の修正が中心。
- 本プラグインが使うサービス（`llm`・`settings`・`credentials`・`attachment`・`tools`）と、スロット（`sidebar.right.tab.document`・`plugins.row.config`・`tool.call.toolview`・`conversation.chat.commandview`・`conversation.chat.turnTail`・`conversation.input.left`）の定義に変更はない。追加された 2 つのスロットは `list` 型で、既存の登録に影響しない。
- 動画は今も attachment の対象外。

クラウドで `@deepseek-ai/dsh@0.2.1-rc.3` の web プロファイルに、`git+https://github.com/so16tm/dsh-media-gen.git#228b5d1`（開発用の依存を rc.3 に上げた版）を `dsh plugin --profile web add` で入れ、模擬 OpenRouter（`mock.openrouter.ai` を `/etc/hosts` で一時的にローカルへ向けた。確認後に戻した）で次を確かめた：プラグインの読み込みとツール 6 個の登録、エージェントからの画像生成（承認カード・保存・サムネイル・料金 0.04 USD・「画像生成に使う」などのボタン）、動画ジョブの登録・完了の保存・セッションへの通知、設定画面の表示と保存（既定の画像モデルが `cordis.patch.yml` に書かれる）、チャット欄の「Media」メニュー、`/image`（`--yes` なしの見積もりと、`--yes` ありの生成）。

## 13. 0.2.2-rc.1 との差分（2026-11-11）

DSH の最新版 `0.2.2-rc.1`（npm の `latest` / `next`）に対し、`dsh-v0.2.1-rc.3` からの差分と、npm の公開物（型定義と実行時の挙動）で、本プラグインが使う API を確かめた。コードの修正は要らなかった。

- 型：開発用の依存を `0.2.2-rc.1` に上げて `pnpm typecheck`（ホスト側とブラウザ側）が通る。`pnpm build` で `lib/` に差分が出ない。テスト 115 件が通る。
- 依存の更新：DSH は cordis `4.1.0`、schemastery `3.19.0` を使う（schemastery は `vendor/schemastery` の版表記が上がっただけでコード差分なし）。peer の cordis（`~4.0.4`）が DSH の `4.1.0` を含まないため、`>=4.0.4 <4.2.0` に広げた。DSH の互換判定（`packages/boot/app-boot/src/plugin-compatibility.ts`）は `@deepseek-ai/dsh` と `@deepseek-ai/dsh-*` の peer だけを見るので、cordis の peer は起動を止めない。`dsh-*` の peer（`>=0.2.0-rc.2 <0.3.0`）は `0.2.2-rc.1` を含む。
- 使うサービス・イベントは型定義に残っている：`llm`（`llm/adapters-updated`）、`settings`、`credentials`、`attachment`、`tools`（`tools/pre-execute`、`tools.guard`、`defineTool`）、`agent/pre-step`。`dsh-tools` の内部は大きく組み替えられた（`pipeline.ts`・`batch.ts`・`executor.ts` などに分割、`ptc` 系を削除）が、本プラグインが使う公開 API の形は変わっていない。
- 動画は今も attachment の対象外。
- 動作確認：クラウドで `@deepseek-ai/dsh@0.2.2-rc.1` の web プロファイルに、この変更を含む作業ツリーを `dsh plugin --profile web add file:<dir>` で入れ、模擬 OpenRouter（`mock.openrouter.ai` を `/etc/hosts` で一時的にローカルへ向け、DSH の設定画面で OpenRouter の Base URL に指定した。確認後に戻した）で次を確かめた：プラグインの読み込みと画像・動画モデルの取得、エージェントからの画像生成（承認カード・保存・サムネイル・料金 0.04 USD・「画像生成に使う」などのボタン）、動画ジョブの登録・完了の保存・セッションへの通知（通知で始まったターンでの再生成は、承認カードが出る）、`/image`（`--model` 指定の生成）、チャット欄の「Media」メニュー、設定画面の表示と保存（既定の画像モデルが `cordis.patch.yml` に書かれる）。
- `0.2.2-rc.2` はタグ（`dsh-v0.2.2-rc.2`、2026-11-11）だけで、npm には未公開（確認時点）。公開されたら同じ手順で確かめる。

## 14. 0.2.2-rc.5 との差分（2026-12-02）

DSH の最新版 `0.2.2-rc.5`（npm の `latest` / `next`、2026-11-18 公開）に対し、`dsh-v0.2.2-rc.1` からの差分と npm の公開物で、本プラグインが使う API を確かめた。コードの修正は要らなかった。§13 の「`0.2.2-rc.2` は npm に未公開」は、その後 `rc.2`〜`rc.5` が公開されて解消した。

- 型：開発用の依存を `0.2.2-rc.5` に上げて `pnpm check`（型チェック、ビルド、テスト 115 件、CHANGELOG の検査）が通る。`pnpm build` で `lib/` に差分が出ない。
- 依存：DSH は引き続き cordis `4.1.0`、schemastery `3.19.0` を使う。peer の範囲（cordis `>=4.0.4 <4.2.0`、`dsh-*` `>=0.2.0-rc.2 <0.3.0`）は `0.2.2-rc.5` を含むので変えていない。
- ホスト側：`tools` の `ToolGuard` は文字列のほかに `ToolGuardDenial` オブジェクトも返せるようになった（`checkGuards` の戻り値も `ToolGuardDenial | undefined` に変わった）。本プラグインは文字列を返すだけなので影響しない。`llm/adapters-updated`、`agent/pre-step`、`tools/pre-execute`、`settings`、`credentials`、`attachment` の使い方に変更はない。
- ブラウザ側：使っているスロット（`sidebar.right.tab.document`、`plugins.row.config`、`tool.call.toolview`、`conversation.chat.commandview`、`conversation.chat.turnTail`、`conversation.input.left`）は種類・スコープとも同じ。`ui-slots` に `hoc` 種別が加わるなど追加だけで、既存の登録方法は変わっていない。`dsh.client.inject` に書いたパッケージはすべて残っている。
- 動作確認：クラウドで `@deepseek-ai/dsh@0.2.2-rc.5` の web プロファイル（`DSH_HOME` は一時ディレクトリ）に、`git+https://github.com/so16tm/dsh-media-gen.git#5cb93d0`（依存を上げた版）を `dsh plugin --profile web add` で入れ、模擬 OpenRouter で確かめた。模擬は `mock.openrouter.ai` を `/etc/hosts` で一時的にローカルへ向け、自己署名証明書を `NODE_EXTRA_CA_CERTS` で信頼させた。プロファイルの `cordis.patch.yml` で `llm-pi-ai` の `openrouter` に `baseURL`・`api: openai-completions`・モデルを、`agent-default-model` にそのモデルを指定した（`rc.5` の pi-ai は、カタログにないモデルに `api` の指定を求める）。確かめたこと：プラグインの読み込みと画像・動画モデルの取得、チャット欄の「Media」メニューでの会話ごとのモデル選択、エージェントからの画像生成（承認カード・料金 0.04 USD・保存・サムネイル・「画像生成に使う」などのボタン）、動画ジョブの登録・完了の保存・セッションへの通知、動画のプレビュー（右のサイドバーで mp4 が再生できる状態になる）、`/image --yes`、設定画面の表示と保存（既定の画像モデルが `cordis.patch.yml` に書かれる）。確認後に `/etc/hosts` とプロセスを元に戻した。
- 対象外：`0.2.3-alpha.3`（npm の `alpha`）は確かめていない。cordis `4.2.0-alpha.2` を使うので、`0.2.3` の正式版が出たら peer の cordis の上限を見直す。

## 15. 0.3.0-rc.5 との差分（2026-12-23）

DSH の最新版 `0.3.0-rc.5`（npm の `next`、2026-12-23 公開。`latest` は `0.3.0-rc.4`）に対し、npm の公開物（型定義、実行時のコード、同梱の `docs/upgrade-guide/`）で、本プラグインが使う API を確かめた。コードの修正は要らなかった。§14 の「`0.2.3-alpha.3` は確かめていない」は、`0.2.3` の正式版が出ないまま `0.3.0` の系列に移ったので対象外になった。

- 互換チェック：DSH は `engines.dsh` があればそれを、なければ `@deepseek-ai/dsh-*` の peer を、実行中の版と照合して導入を断る（`dsh-app-boot` の `evaluatePluginCompatibility`、prerelease も範囲に含める）。変更前の `<0.3.0` は `0.3.0-rc.4` と `rc.5` を通すが `0.3.0` を断る。`<0.4.0` にした後は `0.2.0-rc.2`、`0.2.2-rc.5`、`0.3.0-rc.4`、`0.3.0-rc.5`、`0.3.0` のすべてを通すことを、この関数を直接呼んで確かめた。
- 依存：DSH は cordis `4.2.1`、schemastery `3.20.1` を使う。schemastery `3.19.0` と `3.20.1` は `lib/index.mjs` が同じで、依存する cosmokit の版が違う。`pnpm-workspace.yaml` の `overrides` も `3.20.1` にした。
- ブラウザ側：`0.3.0` の画面は React 19 で動く。使う API に削除されたものはなく、`@types/react` 19.3 で型チェックが通り、`lib/` に差分は出ない。`ui-primitives` は動的プラグインになったが、パッケージ名での読み込みは引き続き使える。使っているスロットは残っている。
- 動作確認：クラウドで `@deepseek-ai/dsh@0.3.0-rc.5` の web プロファイル（`DSH_HOME` は一時ディレクトリ）に `#b9a14d1` を `dsh plugin --profile web add` で入れ、模擬 OpenRouter で確かめた。画像と動画のモデル選択、承認カードと概算料金、画像生成と保存、サムネイルと「チャットに使う」、生成カード（動画の最初のフレーム指定と概算料金）からの画像入力つき動画の送信、動画ジョブの完了保存と通知、`present` した mp4 の右サイドバーでの再生、`/media-jobs`、`/image --yes`、設定画面の表示と既定の画像モデルの保存。`0.3.0-rc.4` と `0.2.2-rc.5` では、モデル選択から承認つきの画像生成までを確かめた。`0.2.0` 系と `0.2.1` 系は、依存を上げた後は確かめていない。
- 画面の変化（DSH 側）：動画ジョブの完了通知は、会話では「Execution requested」の折りたたみ行になり、開くと本文が読める。
