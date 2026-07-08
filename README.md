# naka-api-mcp

English | [日本語](README_JP.md) | [繁體中文](README_ZH-TW.md) | [한국어](README_KO.md)

<p align="center">
  <em>A server-side MCP tool for Naka platform staking operations, provided by <strong>BitDanceLabs</strong></em>
</p>

<p align="center">
  <a href="https://mcp.bitdance.network/sse">https://mcp.bitdance.network/sse</a>
</p>

## Guide

`naka-api-mcp` is a server-side MCP Server for the Naka platform. It exposes Naka staking capabilities as MCP tools over SSE, so AI Agents can query staking projects, inspect staking configuration, check user eligibility, prepare signature payloads, submit signed messages, and read staking positions through a unified tool interface.

This MCP Server is designed to work with a local signing MCP such as `bitpocket-local-mcp`. `naka-api-mcp` handles authenticated server-side API access, platform state, rate limits, token refresh, and staking order submission. The local wallet MCP handles private-key operations on the user's machine. The private key does not need to enter the server or the LLM context.

A typical collaboration flow looks like this:

```text
  AI Agent (Claude / Cursor / OpenCode / ...)
        |
        |-- naka-api-mcp
        |     list staking projects, check eligibility,
        |     prepare staking signature, submit signed staking order
        |
        |-- bitpocket-local-mcp
              sign messageToSign locally with the user's wallet
```

In the staking flow, `naka-api-mcp` prepares a one-time `messageToSign` and `signContextId`. The Agent passes `messageToSign` to the local wallet MCP for signing, then submits `signContextId` and the Base64 signature back to `naka-api-mcp`.

## MCP Server Tools

`naka-api-mcp` currently provides the following project staking tools:

- Project discovery tool: `naka_get_eligible_projects`, which lists staking-eligible projects. Pagination defaults to page `1` and size `20` when omitted.
- Staking config tool: `naka_get_project_staking_config`, which returns project staking configuration such as `decimalDisplay`, APR, quota, minimum stake amount, and supported staking periods.
- Eligibility tool: `naka_get_user_project_staking_eligibility`, which checks whether the current API key user can stake a specific project.
- Position list tool: `naka_get_my_project_staking_positions`, which lists the current user's staking positions for a project.
- Position detail tool: `naka_get_project_staking_position_detail`, which returns the detail of one staking position by `positionId`.
- Signature preparation tool: `naka_prepare_project_staking_signature`, which creates a one-time signing context and returns `messageToSign` plus `signContextId`.
- Signature submission tool: `naka_submit_project_staking_signature`, which submits the local wallet signature and creates the staking position.

### `naka_get_eligible_projects`

Lists staking-eligible projects.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `currentPage` | number | No | Current page, starts from `1`; defaults to `1` when omitted |
| `pageSize` | number | No | Page size; defaults to `20` when omitted |

### `naka_get_project_staking_config`

Gets staking configuration for a project. Use this before preparing a staking signature so the Agent can read `decimalDisplay` and `periodOptions`.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectAssetId` | string | Yes | Project token unique identifier |

### `naka_get_user_project_staking_eligibility`

Checks whether the current API key user is eligible to stake a specific project.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectAssetId` | string | Yes | Project token unique identifier |

### `naka_get_my_project_staking_positions`

Lists the current user's staking positions for a project.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectAssetId` | string | Yes | Project token unique identifier |
| `currentPage` | number | No | Current page, starts from `1`; defaults apply when omitted |
| `pageSize` | number | No | Page size; defaults apply when omitted |

### `naka_get_project_staking_position_detail`

Gets one staking position detail for the current user.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `positionId` | string | Yes | Staking position ID |

### `naka_prepare_project_staking_signature`

Prepares the staking signature payload. The response includes `messageToSign` and `signContextId`.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectAssetId` | string | Yes | Project token unique identifier |
| `amount` | number/string | Yes | Staking amount in the smallest unit. Example: `decimalDisplay=8`, `10` tokens -> `1000000000` |
| `periodMonths` | number | Yes | Staking period in months; must be selected from `periodOptions` |

`signContextId` is one-time and expires in 5 minutes. If submission fails, prepare a new signature context before retrying.

### `naka_submit_project_staking_signature`

Submits the local wallet signature and creates the staking position.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `signContextId` | string | Yes | One-time signing context returned by `naka_prepare_project_staking_signature` |
| `signedBase64` | string | Yes | Base64-encoded signature generated by the local wallet |

## Response Format

All tools return a unified JSON string:

```json
{
  "code": "200|401|403|500",
  "message": "...",
  "data": {}
}
```

Agents should parse the response as JSON and check `code` first. Only `code = "200"` should be treated as success. For the two-step signing flow, a failed submit consumes or invalidates the current attempt, so the Agent should call `naka_prepare_project_staking_signature` again to obtain a fresh `signContextId`.

## Quick Start

### for Claude Code

Use the following command to add the hosted SSE MCP Server:

```bash
claude mcp add naka-api-mcp https://mcp.bitdance.network/sse -t sse -H "X-Mcp-Api-Key: <YOUR API KEY>"
```

### Authentication

`naka-api-mcp` requires the `X-Mcp-Api-Key` request header. The API key is used for caller authentication, user binding, rate limiting, and audit logging.

## Example Interactions

After the MCP Server is activated, the Agent can respond to natural-language staking requests such as:

```text
List staking-eligible projects.

# Calls naka_get_eligible_projects
```

```text
Show me the staking config for ta122601.

# Calls naka_get_project_staking_config
```

```text
Can I stake ta122601?

# Calls naka_get_user_project_staking_eligibility
```

```text
Stake 1000 ta122601 tokens for 6 months.

# Calls naka_get_project_staking_config
# Calls naka_get_user_project_staking_eligibility
# Calls naka_prepare_project_staking_signature
# Calls bitpocket_wallet_sign_message through a local wallet MCP
# Calls naka_submit_project_staking_signature
```

```text
Show my staking positions for ta122601.

# Calls naka_get_my_project_staking_positions
```

```text
Show details for staking position PSP-20260707-D1F953.

# Calls naka_get_project_staking_position_detail
```

## Staking Workflow

1. Use `naka_get_eligible_projects` to discover stakeable projects.
2. Use `naka_get_project_staking_config` to read `decimalDisplay`, minimum amount, quota, APR, and supported periods.
3. Use `naka_get_user_project_staking_eligibility` to confirm the current user can stake.
4. Convert the user-entered token amount to the smallest unit using `decimalDisplay`.
5. Use `naka_prepare_project_staking_signature` to get `messageToSign` and `signContextId`.
6. Use a local wallet MCP, such as `bitpocket-local-mcp`, to sign `messageToSign`.
7. Use `naka_submit_project_staking_signature` with `signContextId` and `signedBase64` to create the staking position.
8. Use `naka_get_my_project_staking_positions` or `naka_get_project_staking_position_detail` to confirm the result.
