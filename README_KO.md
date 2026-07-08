# naka-api-mcp

[English](README.md) | [日本語](README_JP.md) | [繁體中文](README_ZH-TW.md) | 한국어

<p align="center">
  <em>A server-side MCP tool for Naka platform staking operations, provided by <strong>BitDanceLabs</strong></em>
</p>

<p align="center">
  <a href="https://mcp.bitdance.network/sse">https://mcp.bitdance.network/sse</a>
</p>

## 가이드

`naka-api-mcp`는 Naka 플랫폼을 위한 서버 측 MCP Server입니다. SSE를 통해 Naka 스테이킹 기능을 MCP 도구로 노출하므로, AI Agent가 통합된 도구 인터페이스로 스테이킹 프로젝트 조회, 설정 확인, 사용자 자격 확인, 서명 페이로드 준비, 서명된 메시지 제출, 스테이킹 포지션 조회를 수행할 수 있습니다.

이 MCP Server는 `bitpocket-local-mcp` 같은 로컬 서명 MCP와 함께 사용하도록 설계되었습니다. `naka-api-mcp`는 인증된 서버 측 API 접근, 플랫폼 상태, rate limit, token refresh, 스테이킹 주문 제출을 담당합니다. 개인 키 작업은 사용자의 머신에서 실행되는 로컬 지갑 MCP가 처리하므로, 개인 키가 서버나 LLM 컨텍스트에 들어갈 필요가 없습니다.

일반적인 협업 흐름은 다음과 같습니다.

```text
  AI Agent (Claude / Cursor / OpenCode / ...)
        |
        |-- naka-api-mcp
        |     스테이킹 프로젝트 목록, 자격 확인,
        |     스테이킹 서명 준비, 서명된 주문 제출
        |
        |-- bitpocket-local-mcp
              사용자 지갑으로 messageToSign을 로컬 서명
```

스테이킹 흐름에서 `naka-api-mcp`는 일회용 `messageToSign`과 `signContextId`를 준비합니다. Agent는 `messageToSign`을 로컬 지갑 MCP에 전달해 서명한 뒤, `signContextId`와 Base64 서명을 다시 `naka-api-mcp`로 제출합니다.

## MCP Server 도구

`naka-api-mcp`는 현재 다음 project staking 도구를 제공합니다.

- 프로젝트 탐색 도구: `naka_get_eligible_projects`. 스테이킹 가능한 프로젝트를 나열합니다. 페이지 매개변수를 생략하면 기본값은 page `1`, size `20`입니다.
- 스테이킹 설정 도구: `naka_get_project_staking_config`. `decimalDisplay`, APR, quota, 최소 스테이킹 수량, 지원되는 스테이킹 기간을 반환합니다.
- 자격 확인 도구: `naka_get_user_project_staking_eligibility`. 현재 API key 사용자가 특정 프로젝트에 스테이킹할 수 있는지 확인합니다.
- 포지션 목록 도구: `naka_get_my_project_staking_positions`. 현재 사용자의 프로젝트별 스테이킹 포지션을 나열합니다.
- 포지션 상세 도구: `naka_get_project_staking_position_detail`. `positionId`로 단일 포지션 상세 정보를 반환합니다.
- 서명 준비 도구: `naka_prepare_project_staking_signature`. 일회용 서명 컨텍스트를 생성하고 `messageToSign`과 `signContextId`를 반환합니다.
- 서명 제출 도구: `naka_submit_project_staking_signature`. 로컬 지갑 서명을 제출하고 스테이킹 포지션을 생성합니다.

### `naka_get_eligible_projects`

스테이킹 가능한 프로젝트를 나열합니다.

| 매개변수 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `currentPage` | number | 아니요 | 현재 페이지. `1`부터 시작하며 생략 시 `1` |
| `pageSize` | number | 아니요 | 페이지 크기. 생략 시 `20` |

### `naka_get_project_staking_config`

프로젝트의 스테이킹 설정을 가져옵니다. 서명 준비 전에 이 도구를 사용해 Agent가 `decimalDisplay`와 `periodOptions`를 확인해야 합니다.

| 매개변수 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `projectAssetId` | string | 예 | 프로젝트 토큰의 고유 식별자 |

### `naka_get_user_project_staking_eligibility`

현재 API key 사용자가 특정 프로젝트에 스테이킹할 수 있는지 확인합니다.

| 매개변수 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `projectAssetId` | string | 예 | 프로젝트 토큰의 고유 식별자 |

### `naka_get_my_project_staking_positions`

현재 사용자의 프로젝트별 스테이킹 포지션을 나열합니다.

| 매개변수 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `projectAssetId` | string | 예 | 프로젝트 토큰의 고유 식별자 |
| `currentPage` | number | 아니요 | 현재 페이지. `1`부터 시작하며 생략 시 기본값 적용 |
| `pageSize` | number | 아니요 | 페이지 크기. 생략 시 기본값 적용 |

### `naka_get_project_staking_position_detail`

현재 사용자의 스테이킹 포지션 상세 정보를 하나 가져옵니다.

| 매개변수 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `positionId` | string | 예 | 스테이킹 포지션 ID |

### `naka_prepare_project_staking_signature`

스테이킹 서명 페이로드를 준비합니다. 응답에는 `messageToSign`과 `signContextId`가 포함됩니다.

| 매개변수 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `projectAssetId` | string | 예 | 프로젝트 토큰의 고유 식별자 |
| `amount` | number/string | 예 | 최소 단위의 스테이킹 수량. 예: `decimalDisplay=8`, `10` tokens -> `1000000000` |
| `periodMonths` | number | 예 | 스테이킹 기간(개월). `periodOptions` 중 하나여야 합니다 |

`signContextId`는 일회용이며 5분 후 만료됩니다. 제출에 실패하면 새 서명 컨텍스트를 준비한 뒤 다시 시도해야 합니다.

### `naka_submit_project_staking_signature`

로컬 지갑 서명을 제출하고 스테이킹 포지션을 생성합니다.

| 매개변수 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `signContextId` | string | 예 | `naka_prepare_project_staking_signature`가 반환한 일회용 서명 컨텍스트 |
| `signedBase64` | string | 예 | 로컬 지갑이 생성한 Base64 인코딩 서명 |

## 응답 형식

모든 도구는 통합 JSON 문자열을 반환합니다.

```json
{
  "code": "200|401|403|500",
  "message": "...",
  "data": {}
}
```

Agent는 응답을 JSON으로 파싱하고 먼저 `code`를 확인해야 합니다. `code = "200"`만 성공으로 처리해야 합니다. 2단계 서명 흐름에서 submit이 실패하면 Agent는 `naka_prepare_project_staking_signature`를 다시 호출해 새 `signContextId`를 받아야 합니다.

## 빠른 시작

### for Claude Code

다음 명령으로 호스팅된 SSE MCP Server를 추가합니다.

```bash
claude mcp add naka-api-mcp https://mcp.bitdance.network/sse -t sse -H "X-Mcp-Api-Key: <YOUR API KEY>"
```

### 인증

`naka-api-mcp`는 `X-Mcp-Api-Key` 요청 헤더가 필요합니다. API key는 호출자 인증, 사용자 바인딩, rate limit, 감사 로그에 사용됩니다.

## 예시 상호작용

MCP Server가 활성화되면 Agent는 다음과 같은 자연어 스테이킹 요청에 응답할 수 있습니다.

```text
스테이킹 가능한 프로젝트를 나열해 주세요.

# naka_get_eligible_projects 호출
```

```text
ta122601의 스테이킹 설정을 보여 주세요.

# naka_get_project_staking_config 호출
```

```text
ta122601에 스테이킹할 수 있나요?

# naka_get_user_project_staking_eligibility 호출
```

```text
ta122601 토큰 1000개를 6개월 동안 스테이킹해 주세요.

# naka_get_project_staking_config 호출
# naka_get_user_project_staking_eligibility 호출
# naka_prepare_project_staking_signature 호출
# 로컬 지갑 MCP를 통해 bitpocket_wallet_sign_message 호출
# naka_submit_project_staking_signature 호출
```

```text
ta122601의 내 스테이킹 포지션을 보여 주세요.

# naka_get_my_project_staking_positions 호출
```

```text
스테이킹 포지션 PSP-20260707-D1F953의 상세 정보를 보여 주세요.

# naka_get_project_staking_position_detail 호출
```

## 스테이킹 흐름

1. `naka_get_eligible_projects`로 스테이킹 가능한 프로젝트를 찾습니다.
2. `naka_get_project_staking_config`로 `decimalDisplay`, 최소 수량, quota, APR, 지원 기간을 확인합니다.
3. `naka_get_user_project_staking_eligibility`로 현재 사용자가 스테이킹할 수 있는지 확인합니다.
4. `decimalDisplay`를 사용해 사용자가 입력한 token 수량을 최소 단위로 변환합니다.
5. `naka_prepare_project_staking_signature`로 `messageToSign`과 `signContextId`를 가져옵니다.
6. `bitpocket-local-mcp` 같은 로컬 지갑 MCP로 `messageToSign`에 서명합니다.
7. `naka_submit_project_staking_signature`에 `signContextId`와 `signedBase64`를 전달해 스테이킹 포지션을 생성합니다.
8. `naka_get_my_project_staking_positions` 또는 `naka_get_project_staking_position_detail`로 결과를 확인합니다.
