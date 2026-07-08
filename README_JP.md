# naka-api-mcp

[English](README.md) | 日本語 | [繁體中文](README_ZH-TW.md) | [한국어](README_KO.md)

<p align="center">
  <em>A server-side MCP tool for Naka platform staking operations, provided by <strong>BitDanceLabs</strong></em>
</p>

<p align="center">
  <a href="https://mcp.bitdance.network/sse">https://mcp.bitdance.network/sse</a>
</p>

## ガイド

`naka-api-mcp` は、Naka プラットフォーム向けのサーバーサイド MCP Server です。SSE 経由で Naka のステーキング機能を MCP ツールとして公開し、AI Agent がステーキング対象プロジェクトの照会、設定確認、ユーザー資格確認、署名ペイロード作成、署名済みメッセージの送信、ステーキングポジション照会を統一されたツールインターフェースで実行できるようにします。

この MCP Server は、`bitpocket-local-mcp` のようなローカル署名 MCP と組み合わせて使うことを想定しています。`naka-api-mcp` は認証済みのサーバー側 API アクセス、プラットフォーム状態、レート制限、トークン更新、ステーキング注文送信を担当します。秘密鍵の操作はユーザーのマシン上のローカルウォレット MCP が担当するため、秘密鍵をサーバーや LLM コンテキストへ渡す必要はありません。

典型的な連携フローは次のとおりです。

```text
  AI Agent (Claude / Cursor / OpenCode / ...)
        |
        |-- naka-api-mcp
        |     ステーキングプロジェクト一覧、資格確認、
        |     ステーキング署名準備、署名済み注文送信
        |
        |-- bitpocket-local-mcp
              ユーザーウォレットで messageToSign をローカル署名
```

ステーキングフローでは、`naka-api-mcp` が一回限りの `messageToSign` と `signContextId` を生成します。Agent は `messageToSign` をローカルウォレット MCP に渡して署名し、その後 `signContextId` と Base64 署名を `naka-api-mcp` に送信します。

## MCP Server のツール

`naka-api-mcp` は現在、以下の project staking ツールを提供しています。

- プロジェクト検索ツール：`naka_get_eligible_projects`。ステーキング可能なプロジェクトを一覧します。ページ指定を省略した場合、デフォルトは page `1`、size `20` です。
- ステーキング設定ツール：`naka_get_project_staking_config`。`decimalDisplay`、APR、クォータ、最小ステーキング額、対応ステーキング期間などを返します。
- 資格確認ツール：`naka_get_user_project_staking_eligibility`。現在の API key ユーザーが特定プロジェクトにステーキングできるか確認します。
- ポジション一覧ツール：`naka_get_my_project_staking_positions`。現在のユーザーのプロジェクト別ステーキングポジションを一覧します。
- ポジション詳細ツール：`naka_get_project_staking_position_detail`。`positionId` に基づいて 1 件のポジション詳細を返します。
- 署名準備ツール：`naka_prepare_project_staking_signature`。一回限りの署名コンテキストを作成し、`messageToSign` と `signContextId` を返します。
- 署名送信ツール：`naka_submit_project_staking_signature`。ローカルウォレット署名を送信し、ステーキングポジションを作成します。

### `naka_get_eligible_projects`

ステーキング可能なプロジェクトを一覧します。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `currentPage` | number | いいえ | 現在ページ。`1` から開始し、省略時は `1` |
| `pageSize` | number | いいえ | ページサイズ。省略時は `20` |

### `naka_get_project_staking_config`

プロジェクトのステーキング設定を取得します。署名準備前にこのツールで `decimalDisplay` と `periodOptions` を確認してください。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `projectAssetId` | string | はい | プロジェクトトークンの一意識別子 |

### `naka_get_user_project_staking_eligibility`

現在の API key ユーザーが特定プロジェクトにステーキングできるか確認します。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `projectAssetId` | string | はい | プロジェクトトークンの一意識別子 |

### `naka_get_my_project_staking_positions`

現在のユーザーのプロジェクト別ステーキングポジションを一覧します。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `projectAssetId` | string | はい | プロジェクトトークンの一意識別子 |
| `currentPage` | number | いいえ | 現在ページ。`1` から開始し、省略時はデフォルト値を使用 |
| `pageSize` | number | いいえ | ページサイズ。省略時はデフォルト値を使用 |

### `naka_get_project_staking_position_detail`

現在のユーザーのステーキングポジション詳細を 1 件取得します。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `positionId` | string | はい | ステーキングポジション ID |

### `naka_prepare_project_staking_signature`

ステーキング署名ペイロードを準備します。レスポンスには `messageToSign` と `signContextId` が含まれます。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `projectAssetId` | string | はい | プロジェクトトークンの一意識別子 |
| `amount` | number/string | はい | 最小単位のステーキング額。例：`decimalDisplay=8`、`10` tokens -> `1000000000` |
| `periodMonths` | number | はい | ステーキング期間（月）。`periodOptions` から選択する必要があります |

`signContextId` は一回限りで、有効期限は 5 分です。送信に失敗した場合は、新しい署名コンテキストを準備してから再試行してください。

### `naka_submit_project_staking_signature`

ローカルウォレット署名を送信し、ステーキングポジションを作成します。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `signContextId` | string | はい | `naka_prepare_project_staking_signature` が返した一回限りの署名コンテキスト |
| `signedBase64` | string | はい | ローカルウォレットが生成した Base64 エンコード署名 |

## レスポンス形式

すべてのツールは統一された JSON 文字列を返します。

```json
{
  "code": "200|401|403|500",
  "message": "...",
  "data": {}
}
```

Agent はレスポンスを JSON として解析し、まず `code` を確認してください。成功として扱うのは `code = "200"` のみです。二段階署名フローで submit に失敗した場合は、`naka_prepare_project_staking_signature` を再度呼び出して新しい `signContextId` を取得してください。

## クイックスタート

### for Claude Code

ホスト済み SSE MCP Server を追加するには、次のコマンドを使用します。

```bash
claude mcp add naka-api-mcp https://mcp.bitdance.network/sse -t sse -H "X-Mcp-Api-Key: <YOUR API KEY>"
```

### 認証

`naka-api-mcp` は `X-Mcp-Api-Key` リクエストヘッダーを必要とします。API key は呼び出し元認証、ユーザー紐付け、レート制限、監査ログに使用されます。

## 対話例

MCP Server が有効になると、Agent は次のような自然言語のステーキングリクエストに応答できます。

```text
ステーキング可能なプロジェクトを一覧してください。

# naka_get_eligible_projects を呼び出します
```

```text
ta122601 のステーキング設定を表示してください。

# naka_get_project_staking_config を呼び出します
```

```text
ta122601 にステーキングできますか？

# naka_get_user_project_staking_eligibility を呼び出します
```

```text
ta122601 を 1000 tokens、6 か月ステーキングしてください。

# naka_get_project_staking_config を呼び出します
# naka_get_user_project_staking_eligibility を呼び出します
# naka_prepare_project_staking_signature を呼び出します
# ローカルウォレット MCP 経由で bitpocket_wallet_sign_message を呼び出します
# naka_submit_project_staking_signature を呼び出します
```

```text
ta122601 のステーキングポジションを表示してください。

# naka_get_my_project_staking_positions を呼び出します
```

```text
ステーキングポジション PSP-20260707-D1F953 の詳細を表示してください。

# naka_get_project_staking_position_detail を呼び出します
```

## ステーキングフロー

1. `naka_get_eligible_projects` でステーキング可能なプロジェクトを探します。
2. `naka_get_project_staking_config` で `decimalDisplay`、最小額、クォータ、APR、対応期間を確認します。
3. `naka_get_user_project_staking_eligibility` で現在のユーザーがステーキング可能か確認します。
4. `decimalDisplay` を使って、ユーザー入力の token 額を最小単位へ変換します。
5. `naka_prepare_project_staking_signature` で `messageToSign` と `signContextId` を取得します。
6. `bitpocket-local-mcp` などのローカルウォレット MCP で `messageToSign` に署名します。
7. `naka_submit_project_staking_signature` に `signContextId` と `signedBase64` を渡してステーキングポジションを作成します。
8. `naka_get_my_project_staking_positions` または `naka_get_project_staking_position_detail` で結果を確認します。
