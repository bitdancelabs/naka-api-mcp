# naka-api-mcp

[English](README.md) | [日本語](README_JP.md) | 繁體中文 | [한국어](README_KO.md)

<p align="center">
  <em>A server-side MCP tool for Naka platform staking operations, provided by <strong>BitDanceLabs</strong></em>
</p>

<p align="center">
  <a href="https://mcp.bitdance.network/sse">https://mcp.bitdance.network/sse</a>
</p>

## 指南

`naka-api-mcp` 是面向 Naka 平台的服務端 MCP Server。它透過 SSE 將 Naka 質押能力公開為 MCP 工具，讓 AI Agent 可以透過統一的工具介面查詢質押專案、檢視質押設定、檢查使用者資格、準備簽名資料、提交已簽名訊息，以及讀取質押倉位。

此 MCP Server 設計上會與 `bitpocket-local-mcp` 這類本地簽名 MCP 搭配使用。`naka-api-mcp` 負責已認證的服務端 API 存取、平台狀態、限流、token 續期與質押訂單提交；本地錢包 MCP 則在使用者機器上處理私鑰操作。私鑰不需要進入服務端或 LLM 上下文。

典型協作流程如下：

```text
  AI Agent (Claude / Cursor / OpenCode / ...)
        |
        |-- naka-api-mcp
        |     列出質押專案、檢查資格、
        |     準備質押簽名、提交已簽名訂單
        |
        |-- bitpocket-local-mcp
              使用使用者錢包在本地簽署 messageToSign
```

在質押流程中，`naka-api-mcp` 會準備一次性的 `messageToSign` 與 `signContextId`。Agent 將 `messageToSign` 交給本地錢包 MCP 簽名，再把 `signContextId` 和 Base64 簽名提交回 `naka-api-mcp`。

## MCP Server 的工具

`naka-api-mcp` 目前提供以下 project staking 工具：

- 專案探索工具：`naka_get_eligible_projects`，列出可質押專案。省略分頁參數時，預設為 page `1`、size `20`。
- 質押設定工具：`naka_get_project_staking_config`，回傳 `decimalDisplay`、APR、額度、最低質押量與支援的質押期限。
- 資格檢查工具：`naka_get_user_project_staking_eligibility`，檢查目前 API key 使用者是否可質押指定專案。
- 倉位列表工具：`naka_get_my_project_staking_positions`，列出目前使用者在指定專案下的質押倉位。
- 倉位詳情工具：`naka_get_project_staking_position_detail`，根據 `positionId` 回傳單一倉位詳情。
- 簽名準備工具：`naka_prepare_project_staking_signature`，建立一次性簽名上下文，並回傳 `messageToSign` 與 `signContextId`。
- 簽名提交工具：`naka_submit_project_staking_signature`，提交本地錢包簽名並建立質押倉位。

### `naka_get_eligible_projects`

列出可質押專案。

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `currentPage` | number | 否 | 目前頁碼，從 `1` 開始；省略時預設為 `1` |
| `pageSize` | number | 否 | 每頁筆數；省略時預設為 `20` |

### `naka_get_project_staking_config`

取得專案的質押設定。準備簽名前應先呼叫此工具，讓 Agent 讀取 `decimalDisplay` 與 `periodOptions`。

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `projectAssetId` | string | 是 | 專案 token 唯一識別符 |

### `naka_get_user_project_staking_eligibility`

檢查目前 API key 使用者是否可質押指定專案。

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `projectAssetId` | string | 是 | 專案 token 唯一識別符 |

### `naka_get_my_project_staking_positions`

列出目前使用者在指定專案下的質押倉位。

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `projectAssetId` | string | 是 | 專案 token 唯一識別符 |
| `currentPage` | number | 否 | 目前頁碼，從 `1` 開始；省略時使用預設值 |
| `pageSize` | number | 否 | 每頁筆數；省略時使用預設值 |

### `naka_get_project_staking_position_detail`

取得目前使用者的一筆質押倉位詳情。

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `positionId` | string | 是 | 質押倉位 ID |

### `naka_prepare_project_staking_signature`

準備質押簽名資料。回應包含 `messageToSign` 與 `signContextId`。

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `projectAssetId` | string | 是 | 專案 token 唯一識別符 |
| `amount` | number/string | 是 | 以最小單位表示的質押數量。例：`decimalDisplay=8`，`10` tokens -> `1000000000` |
| `periodMonths` | number | 是 | 質押期限（月），必須從 `periodOptions` 中選擇 |

`signContextId` 為一次性上下文，有效期 5 分鐘。若提交失敗，請重新準備新的簽名上下文再重試。

### `naka_submit_project_staking_signature`

提交本地錢包簽名並建立質押倉位。

| 參數 | 類型 | 必填 | 說明 |
| --- | --- | --- | --- |
| `signContextId` | string | 是 | `naka_prepare_project_staking_signature` 回傳的一次性簽名上下文 |
| `signedBase64` | string | 是 | 本地錢包產生的 Base64 編碼簽名 |

## 回應格式

所有工具都會回傳統一 JSON 字串：

```json
{
  "code": "200|401|403|500",
  "message": "...",
  "data": {}
}
```

Agent 應將回應解析為 JSON，並先檢查 `code`。只有 `code = "200"` 才應視為成功。在兩段式簽名流程中，如果 submit 失敗，Agent 應再次呼叫 `naka_prepare_project_staking_signature` 取得新的 `signContextId`。

## 快速開始

### for Claude Code

使用以下命令新增託管的 SSE MCP Server：

```bash
claude mcp add naka-api-mcp https://mcp.bitdance.network/sse -t sse -H "X-Mcp-Api-Key: <YOUR API KEY>"
```

### 認證

`naka-api-mcp` 需要 `X-Mcp-Api-Key` 請求標頭。API key 會用於呼叫方認證、使用者綁定、限流與審計日誌。

## 範例互動

MCP Server 啟用後，Agent 可回應以下自然語言質押請求：

```text
列出可質押的專案。

# 呼叫 naka_get_eligible_projects
```

```text
顯示 ta122601 的質押設定。

# 呼叫 naka_get_project_staking_config
```

```text
我可以質押 ta122601 嗎？

# 呼叫 naka_get_user_project_staking_eligibility
```

```text
幫我質押 1000 個 ta122601 token，期限 6 個月。

# 呼叫 naka_get_project_staking_config
# 呼叫 naka_get_user_project_staking_eligibility
# 呼叫 naka_prepare_project_staking_signature
# 透過本地錢包 MCP 呼叫 bitpocket_wallet_sign_message
# 呼叫 naka_submit_project_staking_signature
```

```text
顯示我在 ta122601 的質押倉位。

# 呼叫 naka_get_my_project_staking_positions
```

```text
顯示質押倉位 PSP-20260707-D1F953 的詳情。

# 呼叫 naka_get_project_staking_position_detail
```

## 質押流程

1. 使用 `naka_get_eligible_projects` 探索可質押專案。
2. 使用 `naka_get_project_staking_config` 讀取 `decimalDisplay`、最低數量、額度、APR 與支援期限。
3. 使用 `naka_get_user_project_staking_eligibility` 確認目前使用者可質押。
4. 使用 `decimalDisplay` 將使用者輸入的 token 數量換算為最小單位。
5. 使用 `naka_prepare_project_staking_signature` 取得 `messageToSign` 與 `signContextId`。
6. 使用 `bitpocket-local-mcp` 等本地錢包 MCP 簽署 `messageToSign`。
7. 使用 `naka_submit_project_staking_signature` 提交 `signContextId` 與 `signedBase64`，建立質押倉位。
8. 使用 `naka_get_my_project_staking_positions` 或 `naka_get_project_staking_position_detail` 確認結果。
