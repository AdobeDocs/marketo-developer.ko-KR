---
title: Marketo Engage MCP 서버
description: AI 어시스턴트를 Marketo Engage MCP 서버에 연결하고 클라이언트 자격 증명을 구성하는 방법에 대해 알아봅니다.
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2548'
ht-degree: 1%
---

# [!DNL Marketo Engage] MCP 서버

모델 컨텍스트 프로토콜(MCP)은 AI 도구를 외부 서비스에 연결하는 개방형 표준이다. [!DNL Marketo Engage] MCP 서버가 AI 도우미를 [!DNL Marketo]에 연결합니다. 이 페이지에서는 연결을 구성하고 확인할 수 있습니다. 도구 검색, 가용성 요구 사항 및 마케팅 프롬프트 예제는 [MCP 작업 및 프롬프트 예제](mcp-server-operations.md)를 참조하십시오.

AI 도구가 MCP 서버를 호출하면 서버는 해당 요청의 자격 증명을 사용하여 해당 REST API 호출을 실행합니다. 서버측 소프트웨어를 설치, 배포 또는 실행할 필요가 없습니다.

>[!IMPORTANT]
>
>MCP(Model Context Protocol)는 새롭게 부상하고 있는 오픈소스 표준으로서 보안이나 신뢰성 위험을 제시하고 있다. Adobe MCP 서버 통합 및 관련 설명서는 어떠한 종류의 보증도 없이 &quot;있는 그대로&quot; 제공됩니다.
>MCP 클라이언트 또는 서버를 Adobe 제품에 연결하는 것은 고객이 선택한 구성이며 고객은 MCP 통합의 보안 및 적합성을 평가할 책임이 있습니다. Adobe은 잘못된 구성, MCP 오용, 서드파티 구현의 취약점 또는 MCP 지원 워크플로우를 통해 수행된 의도하지 않은 작업으로 인해 발생하는 문제에 대해 책임을 지지 않습니다.
>위험을 줄이기 위해 Adobe에서는 생산적인 사용을 시작하기 전에 샌드박스 환경에서 통합을 테스트하고, 이를 확인하거나 의존하기 전에 모든 MCP에서 시작한 작업과 응답을 주의 깊게 검토하고 확인하는 것을 권장합니다.

## 사용 사례

역할에 대한 프롬프트를 찾으려면 [성향별 프롬프트 예제](mcp-server-operations.md#prompt-examples)를 참조하십시오.

서버에서 [!DNL Marketo]개의 데이터 및 작업에 대한 액세스를 제공합니다. AI 비서는 반환된 데이터를 사용하여 결과를 분석하거나 워크플로우를 조정합니다. 해당 예는 다음과 같습니다.

| 역할 | 목표 | 예제 워크플로우 |
| ---- | ---- | ---------------- |
| 마케팅 사용자 | 인스턴스 이해 | 프로그램, 폴더, 채널 및 잠재 고객의 기록된 활동을 검사합니다. |
| 마케팅 사용자 | 성능 분석 | 정의된 보고 기간에 이메일 참여를 비교하고 다운로드 가능한 보고서를 준비합니다. |
| 마케팅 사용자 | 마케팅 자산 준비 | 프로그램을 만들거나, 대상자를 만들거나, 검토할 등록 양식을 준비하십시오. |
| 관리자 | 공유 에셋 관리 | 프로그램 태그, 지역 프로그램 사본 및 여러 캠페인에서 사용하는 스마트 목록을 검토한 다음 변경합니다. |
| Developer | 캠페인 구성 업데이트 | 스마트 목록 규칙 또는 캠페인 흐름 설정을 검사하고 승인된 변경 사항을 적용합니다. |
| 관리자 또는 개발자 | 시스템 간 데이터 결합 | 마케팅 활동을 CRM 결과와 비교하거나 승인된 [!DNL Slack] 대상에 대한 잠재 고객 요약을 준비합니다. |

CRM 액세스, [!DNL Slack] 메시징 및 파일 생성에는 AI 도우미에 별도의 도구와 권한이 필요합니다. [!DNL Marketo] MCP 서버에서 제공하는 기능이 아닙니다. 워크플로우를 시도하기 전에 사용 가능한 도구를 검색하고 변경 사항 및 데이터 공유 대상을 승인하기 전에 검토하십시오.

## [!DNL Marketo Engage] MCP가 수행하는 작업과 수행하지 않는 작업

MCP의 범위를 이해하면 AI 도구를 연결하기 전에 기대치를 설정하는 데 도움이 됩니다.

**MCP:**

* 표준 REST API를 통해 [!DNL Marketo] 데이터 및 기능에 대한 액세스 제공
* 각 요청과 함께 제공한 자격 증명을 사용하여 사용자를 대신하여 API 호출 실행
* 각각 고유한 자격 증명으로 연결된 여러 동시 사용자 지원
* OAuth 토큰 새로 고침을 자동으로 처리합니다. 토큰 만료를 관리할 필요가 없습니다.
* 테넌트가 격리된 환경 내에서 작동하여 데이터가 다른 사용자의 세션과 교차하지 않도록 합니다

**MCP:**

* AI 또는 머신 러닝 모델을 사용, 호스팅 또는 실행합니다. AI 도구는 MCP가 아닌 모든 AI 처리를 수행합니다
* 고객 데이터를 포함한 모든 데이터를 교육하거나 학습합니다.
* 예측, 권장 사항 또는 의사 결정을 생성합니다. 의사 결정은 다운스트림 AI 도구 또는 사용자의 책임입니다
* 자격 증명, 요청 데이터 또는 요청 간 세션 상태 저장 또는 유지
* 서버 측 소프트웨어를 설치, 배포 또는 관리해야 함

MCP 요청 및 응답에는 리드 수준 데이터와 개인 정보가 포함될 수 있습니다. 데이터를 내보내거나 다른 서비스와 공유하기 전에 작업에 필요한 필드만 요청하고 조직의 정책을 따르십시오.

## 필요 조건

* REST API 액세스가 활성화된 [!DNL Marketo] 인스턴스
* Munchkin 계정 ID에 대해 MCP 액세스가 활성화됨
* [!DNL Marketo] LaunchPoint에서 API 자격 증명을 만드는 관리자 액세스
* 확장 가능한 HTTP 및 사용자 지정 요청 헤더를 지원하는 MCP 호환 AI 클라이언트
* MCP 서버 URL에 대한 네트워크 액세스: `https://marketo-mcp.adobe.io/mcp`

## Marketo 자격 증명 가져오기

[!DNL Marketo] 인스턴스에서 다음 값이 필요합니다.

* **클라이언트 ID**
* **클라이언트 암호**
* **Munchkin 계정 ID**

이미 있는 경우 [AI 도구 구성](#configure-your-ai-tool)으로 건너뜁니다.

### 클라이언트 ID 및 클라이언트 암호

1. **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**(으)로 이동합니다.
1. API 서비스를 선택합니다. 계정이 없는 경우 **[!UICONTROL New]** > **[!UICONTROL New Service]**&#x200B;을(를) 선택하고 **[!UICONTROL Custom]**&#x200B;을(를) 서비스 유형으로 선택한 다음 전용 API 사용자를 지정하십시오.
1. **[!UICONTROL View Details]**&#x200B;을(를) 선택하고 **[!UICONTROL Client ID]** 및 **[!UICONTROL Client Secret]** 값을 복사합니다.

### Munchkin 계정 ID

1. **[!UICONTROL Admin]** > **[!UICONTROL Munchkin]**(으)로 이동합니다.
1. **[!UICONTROL Munchkin Account ID]** 복사 형식은 `XXX-XXX-XXX`이며 인스턴스 URL의 접두사와 일치합니다.

## AI 도구 구성

구성은 도구에 따라 약간 다릅니다. 이 섹션에서는 일반적인 도구에 대한 연결 예를 제공합니다.

>[!TIP]
>
>여러 [!DNL Marketo] 인스턴스에 연결하려면 MCP 구성에 고유한 이름을 가진 개별 항목 `marketo-prod` 및 `marketo-staging`을(를) 추가하십시오. 각 항목에는 해당 자격 증명이 있습니다.

>[!BEGINTABS]

>[!TAB 클라우드 데스크톱]

### 클라우드 데스크탑/웹 {#claude-desktop}

클라우드는 호스팅된 MCP 서버에 직접 연결합니다. Node.js를 설치하거나 브리지를 다운로드하거나 `claude_desktop_config.json`을(를) 편집할 필요가 없습니다.

1. **[!UICONTROL Customize]** > **[!UICONTROL Connectors]**(으)로 이동합니다.
1. **[!UICONTROL Add]** > **[!UICONTROL Add custom connector]**&#x200B;을(를) 선택합니다.
1. `https://marketo-mcp.adobe.io/mcp`을(를) 입력한 다음 **[!UICONTROL Continue]**&#x200B;을(를) 선택합니다.
1. 커넥터 이름을 입력하고 로그인 방법에 대해 **[!UICONTROL No sign-in]**&#x200B;을(를) 선택하십시오.
1. **[!UICONTROL Other options]**&#x200B;에서 **[!UICONTROL Add extra header]**&#x200B;을(를) 선택하고 Custom Header...로 스크롤한 다음 각 필수 헤더를 추가합니다.

   | Header | 값 |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | 클라이언트 ID |
   | `X-Marketo-Client-Secret` | 클라이언트 암호 |
   | `X-Marketo-Munchkin-Id` | Munchkin 계정 ID |

1. **[!UICONTROL Add]**&#x200B;를 선택합니다.

팀 및 엔터프라이즈 플랜의 경우, 구성원이 해당 커넥터에 연결하려면 소유자 또는 권한 있는 관리자가 **[!UICONTROL Organization settings]** > **[!UICONTROL Connectors]** 아래에 커넥터를 추가해야 합니다. Claude가 사용자 정의 헤더 이름을 승인하지 않는 경우 Anthropic 지원 팀에 문의하여 승인을 요청하십시오.

커넥터를 추가한 후 사용할 각 대화에 대해 채팅 작성기에서 커넥터를 활성화합니다. [클라우드의 원격 MCP 커넥터 도움말](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}을 참조하세요.

>[!TAB 커서]

### 커서 {#cursor}

`~/.cursor/mcp.json`의 `mcpServers` 아래에 사용자 계정 또는 프로젝트 디렉터리의 `.cursor/mcp.json`에 대한 `marketo` 항목을 추가하십시오. 기존 서버를 보존하고 자격 증명 자리 표시자를 값으로 바꿉니다.

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

클라이언트의 MCP 설정에서 서버가 켜져 있는지 확인합니다. [커서의 MCP 도움말](https://docs.grok.com/build/agents-window/mcp){target="_blank"}을 참조하세요.

>[!TAB 코드 CLI]

### 클라우드 코드(CLI) {#claude-code}

터미널에서 다음 명령을 실행하여 자격 증명을 대체하십시오.

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

이 명령은 현재 프로젝트에 대한 서버와 사용자 계정을 추가합니다. 프로젝트 전체에서 사용할 수 있도록 하려면 `--scope user`을(를) 추가하십시오. 클라우드 코드에서 연결을 확인하려면 `/mcp`을(를) 실행하십시오. [클라우드 코드의 MCP 도움말](https://code.claude.com/docs/en/mcp){target="_blank"}을 참조하세요.

명령은 제공된 헤더 값을 클라이언트 구성에 저장합니다.

>[!TAB OpenAI 코드]

### OpenAI 코드 {#codex}

기존 구성을 유지하면서 `~/.codex/config.toml`에 다음 내용을 추가하십시오.

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

Codex를 실행하는 프로세스의 환경에서 `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` 및 `MARKETO_MUNCHKIN_ID`을(를) 설정합니다. `env_http_headers`의 값은 자격 증명이 아닌 환경 변수 이름입니다.

새 Codex 세션을 시작하고 `/mcp`을(를) 실행하여 연결을 확인하세요. [OpenAI의 Codex MCP 도움말](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}을 참조하십시오.

>[!TAB Gemini CLI]

### Gemini CLI

[!DNL Marketo Engage] MCP 서버를 사용자 구성에 추가하려면 셸 환경에서 `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` 및 `MARKETO_MUNCHKIN_ID`을(를) 설정합니다. 그런 다음 다음 다음 명령을 실행합니다.

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

저장된 헤더 값은 환경 변수 참조가 아닌 자격 증명입니다. 구성 파일을 보호하고 버전 제어에 커밋하지 않습니다.

대신 하나의 프로젝트에 서버를 추가하려면 `-s user`을(를) 생략하고 프로젝트 디렉터리에서 명령을 실행합니다. 서버를 수동으로 구성하려면 `.gemini/settings.json` 또는 `~/.gemini/settings.json`의 `mcpServers` 아래에 동일한 서버 및 헤더 값을 추가하십시오.

세션을 다시 시작하고 `/mcp`을(를) 실행하여 연결을 확인하십시오. [Gemini CLI의 MCP 도움말](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}을 참조하십시오.

>[!TAB GitHub Copilot이 포함된  VS 코드]

### GitHub Copilot이 포함된 VS 코드 {#vscode}

안내가 있는 설정으로 Copilot에 서버를 추가하려면:

1. Copilot 채팅 세션에서 Copilot 인터페이스를 선택합니다.
1. **[!UICONTROL Chat: Open Customizations]**&#x200B;을(를) 실행한 다음 **[!UICONTROL MCP Servers]** > **[!UICONTROL Add Server]**&#x200B;을(를) 선택합니다.
1. 서버 이름과 `https://marketo-mcp.adobe.io/mcp`을(를) 입력하십시오.
1. **[!UICONTROL HTTP]**&#x200B;을(를) 선택하고 **[!UICONTROL Global]** > **[!UICONTROL Copilot Global]**&#x200B;을(를) 선택합니다.
1. 다음 세 가지 필수 헤더를 추가합니다.

   | Header | 값 |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. VS 코드 또는 원격 호스트를 실행하는 환경에서 세 가지 환경 변수를 설정합니다.
1. 구성을 저장하고 새 Copilot 세션을 시작합니다.

서버 신뢰 프롬프트를 검토합니다. 그런 다음 Copilot에게 연결 확인을 위해 사용 가능한 [!DNL Marketo] 채널을 나열하도록 요청하십시오.

안내 설정 없이 서버를 구성하려면 `~/.copilot/mcp-config.json`의 `mcpServers` 또는 `COPILOT_HOME`을(를) 설정한 경우 `$COPILOT_HOME/mcp-config.json`에 이 항목을 추가하십시오. 기존 서버 유지:

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

기본 Copilot 구성은 `mcpServers` 및 `${MARKETO_CLIENT_ID}` 참조를 사용합니다. `.vscode/mcp.json`과(와) 같은 편집기 관리 파일은 별도의 `servers` 형식과 `${env:MARKETO_CLIENT_ID}` 참조를 사용합니다. Copilot 구성은 이러한 파일을 직접 읽지 않습니다. 적합한 정의만 전달할 수 있습니다. 두 형식을 혼합하지 마십시오. [VS 코드의 MCP 구성 도움말](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}을 참조하세요.

>[!TAB Copilot Studio]

### 코파일럿 스튜디오

MCP 도구를 추가하기 전에 에이전트에 대한 생성 오케스트레이션을 켭니다. 사용자 지정 커넥터를 사용하여 세 개의 필수 [!DNL Marketo] 헤더를 모두 정의하십시오. MCP 온보딩 마법사의 단일 API 키 헤더가 세 가지 값을 모두 제공하지는 않습니다.

에이전트의 **[!UICONTROL Tools]** 페이지에서 **[!UICONTROL Add a tool]** > **[!UICONTROL New tool]** > **[!UICONTROL Custom connector]**&#x200B;을(를) 선택합니다. Power Apps에서 사용자 지정 커넥터를 만들고 **[!UICONTROL Swagger editor]**&#x200B;을(를) 사용하여 다음 정의를 입력합니다.

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

커넥터를 저장하거나 업데이트한 다음 Copilot Studio로 돌아갑니다. 에이전트에 커넥터를 추가하고 커넥터의 **[!UICONTROL Inputs]** 섹션을 엽니다. 각 헤더를 입력으로 추가하고 연결 또는 제어된 Power Fx 표현식에서 해당 값을 제공합니다. OpenAPI 정의 및 에이전트 지침에 자격 증명을 포함하지 마십시오.

기존 커넥터의 OpenAPI 정의를 업데이트하는 경우 해당 커넥터를 사용하는 각 에이전트에서 커넥터를 제거하고 다시 추가합니다. 변경 사항을 사용하려면 에이전트가 커넥터 입력을 새로 고쳐야 합니다.

>[!IMPORTANT]
>
>Copilot Studio 사용자 지정 헤더 지원에서 `X-`(으)로 시작하는 헤더 이름을 전달하는 데 문제가 있습니다. 세 개의 정확한 Marketo 헤더 이름이 모두 서버에 도달하는지 확인합니다. 헤더가 전달되지 않으면 Microsoft 지원 센터에 문의하십시오. Marketo MCP 서버에는 이러한 이름이 필요하므로 헤더의 이름을 바꾸지 마십시오.

[기존 MCP 서버에 에이전트를 연결하기 위한 Microsoft 도움말](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"} 및 [Copilot Studio에서 MCP 커넥터에 사용자 지정 헤더 추가](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}를 참조하십시오.

>[!TAB 청소]

### 군침 {#glean}

`https://marketo-mcp.adobe.io/mcp`을(를) 추가하려면 [Glean의 MCP 서버 설치 도움말](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}을 따르십시오. 먼저 **[!UICONTROL Connectors]** 카탈로그를 확인하십시오. 사용자 지정 서버나 목록에 없는 서버의 경우 **[!UICONTROL Admin console]** > **[!UICONTROL Platform]** > **[!UICONTROL Tools]** > **[!UICONTROL Import tools from MCP server]**&#x200B;을(를) 사용합니다.

[Glean 지원 팀은 아래의 사용자 지정 헤더를 구성해야 합니다](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"}. 지원 요청에 서버 이름, URL 및 필수 헤더 이름을 포함하고 자격 증명 값의 보안 처리를 조정합니다. 표준 API 키 연결만으로는 세 개의 헤더를 모두 제공하지 않습니다.

| Header | 값 |
| ------ | ----- |
| `X-Marketo-Client-Id` | 클라이언트 ID |
| `X-Marketo-Client-Secret` | 클라이언트 암호 |
| `X-Marketo-Munchkin-Id` | Munchkin 계정 ID |

Glean이 헤더가 활성 상태인지 확인한 후 다른 사용자가 도구를 사용할 수 있도록 하기 전에 읽기 전용 요청으로 연결을 테스트하십시오.

>[!TAB 기타 도구]

### 기타 도구 {#other-tools}

Adobe은 [!DNL Marketo] MCP 서버를 호스팅하고 공개 URL에 노출합니다. 확장 가능한 HTTP 전송을 통해 원격 서버를 지원하는 모든 MCP 클라이언트가 연결됩니다.
직접 원격 HTTP 연결을 지원하는 클라이언트에는 브리지 또는 로컬로 설치된 서버 소프트웨어가 필요하지 않습니다. 도구가 위에 나열되지 않으면 아래 연결 세부 정보를 사용하여 수동으로 구성하십시오.

**연결 세부 정보:**

| 설정 | 값 |
| ------- | ----- |
| 전송 | HTTP(스트리밍 가능 HTTP) |
| 서버 URL | `https://marketo-mcp.adobe.io/mcp` |

**인증 헤더:**

각 요청과 함께 3개의 헤더를 모두 보냅니다. 서버 URL 및 헤더를 입력하는 위치는 도구에 따라 다르므로 MCP 설명서를 참조하십시오.

| Header | 값 |
| ------ | ----- |
| `X-Marketo-Client-Id` | 클라이언트 ID |
| `X-Marketo-Client-Secret` | 클라이언트 암호 |
| `X-Marketo-Munchkin-Id` | Munchkin 계정 ID |

도구에서 JSON 구성을 허용하는 경우 [Cursor](#cursor) 또는 [VS Code](#vscode) 예제로 시작하여 도구 스키마와 일치하도록 키 및 환경 변수 구문을 조정하십시오.

>[!ENDTABS]

연결한 후 AI 도우미에게 [!DNL Marketo] MCP 서버를 사용하여 데이터를 변경하지 않고 사용 가능한 채널을 나열하도록 요청하십시오. 도구 호출과 응답을 검사하여 요청이 의도한 서버를 사용하고 연결 또는 인증 오류 없이 데이터를 반환하는지 확인합니다.

## 사용 가능한 작업 {#available-operations}

고정된 명령 목록에 의존하지 않고 연결된 도우미를 사용하여 현재 도구를 검색합니다. 검색 프롬프트 및 클라이언트 자격 증명 제한에 대해서는 [사용 가능한 작업 검색](mcp-server-operations.md#supported-operations)을 참조하십시오.

프로그램, 캠페인, 대상, 양식 및 보고에 대한 작업 중심 예제는 [프롬프트 예제](mcp-server-operations.md#prompt-examples)를 참조하십시오.

## 문제 해결

| 오류 | 원인 | 고정 |
| ------- | ------- | ----- |
| &quot;Marketo 자격 증명이 제공되지 않음&quot; | `X-Marketo-Client-Id`, `X-Marketo-Client-Secret` 또는 `X-Marketo-Munchkin-Id` 중 하나 이상이 없습니다. | 모든 Marketo 클라이언트 자격 증명 헤더가 구성에 있는지 확인합니다. |
| &quot;401 인증되지 않음&quot; | 자격 증명이 없거나, 잘못되었거나, 만료되었습니다. Marketo 클라이언트 자격 증명을 사용할 때 클라이언트 ID 또는 클라이언트 암호가 올바르지 않습니다. IMS 토큰을 사용하면 토큰이 잘못되거나 만료됩니다. | 인증 방법에 대한 자격 증명을 확인합니다. 클라이언트 자격 증명의 경우 **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**&#x200B;에서 **[!UICONTROL Client ID]** 및 **[!UICONTROL Client Secret]**&#x200B;을(를) 다시 확인하십시오. IMS 토큰의 경우 새 토큰을 생성하고 `Authorization` 헤더를 업데이트하십시오. |
| &quot;403 금지됨&quot; | 자격 증명은 유효하지만 [!DNL Marketo] 인스턴스가 MCP 액세스용으로 활성화되지 않았습니다. | [!DNL Marketo] MCP 관리자에게 문의하여 Munchkin 계정 ID에 대한 MCP 액세스를 활성화하십시오. |
| &quot;요청이 너무 많음&quot;(비율 제한) | 단기간에 너무 많은 요청을 보내거나 동시에 너무 많은 요청을 보내 [!DNL Marketo] 인스턴스의 API 제한에 도달했습니다. | 한 번에 보낼 요청의 빈도와 수를 줄이고 잠시 기다린 후 다시 시도하십시오. 전용 API 사용자를 사용하여 할당량을 추적하고 관리합니다. |
| 연결 시간 초과 또는 거부됨 | 네트워크에서 MCP 서버에 연결할 수 없습니다. | 사용자 환경에서 서버 URL에 연결할 수 있는지 확인합니다. 해당되는 경우 VPN 요구 사항을 확인하십시오. |
| 도구 호출이 빈 결과를 반환합니다. | API 사용자에게 요청된 에셋 유형에 대한 권한이 없습니다. | [!DNL Marketo] 관리자에게 API 사용자 역할 및 권한을 검토하도록 요청하십시오. |

## 보안 고려 사항

>[!IMPORTANT]
>
>작업에 필요한 권한만 있는 [!DNL Marketo]의 전용 API 사용자를 사용하십시오. API 액세스를 위해 관리자 자격 증명을 재사용하지 마십시오.

* **요청당 자격 증명** 클라이언트 ID, 클라이언트 암호 및 Munchkin ID는 각 요청과 함께 HTTP 헤더로 전송됩니다. 서버가 고객 자격 증명을 유지하지 않습니다.
* **다중 테넌트 격리** 각 요청은 자체 자격 증명 세트를 사용합니다. 데이터가 다른 사용자의 세션과 교차하지 않습니다.
* **Munchkin ID 허용 목록** 서버는 승인된 [!DNL Marketo]개 인스턴스에 대한 요청만 허용합니다. 승인되지 않은 Munchkin ID를 사용하는 요청은 403 오류로 거부됩니다.
* **API 속도 제한.** MCP 서버가 [!DNL Marketo] 인스턴스의 API 속도 제한을 상속합니다. 전용 API 사용자를 사용하여 할당량 소비를 추적하고 관리합니다.
* **자격 증명을 버전 제어에서 벗어나게 합니다.** 클라이언트의 지원되는 비밀 처리 또는 환경 변수 구문을 사용합니다. 구문은 클라이언트마다 다르며 설치 명령의 셸 확장은 리터럴 자격 증명을 구성 파일에 저장할 수 있습니다. 개인 구성 파일과 저장소 파일을 보호합니다.

## 거버넌스 및 데이터 보존

### 자격 증명 처리

* 이 서비스는 고객 자격 증명을 지속하지 않으며 클라이언트가 요청마다 제공하므로 서비스 내에서 자격 증명 노출을 제한하는 데 도움이 됩니다.

### API 상호 작용 모델

* 에이전트 사용: 에이전트는 MCP 서버를 사용하여 지원되는 Marketo API를 호출합니다.
* 인증 모델 정렬: 이 서비스는 Marketo API에 대해 문서화된 것과 동일한 외부 API 인증 모델을 사용합니다.

### 인증 및 권한 부여

* 최소 권한: 유효 권한은 고객의 LaunchPoint 서비스에 할당된 Marketo API 전용 사용자로부터 상속되어 고객의 Marketo 구성 내에서 최소 권한 관리를 가능하게 합니다.
* 서버측 토큰 지속성 없음: 이 서비스는 고객 자격 증명 또는 토큰의 서버측 저장을 계속 방지합니다.  

### 로깅 및 모니터링

* 보안 로깅: 구조화된 JSON 로그는 Fluent Bit를 통해 Splunk로 라우팅되며, 민감한 데이터 마스킹과 추가적인 필터링을 통해 규정 준수 요구 사항을 지원합니다.
* 감사 지원: 서비스 가용성, 보안 관련 이벤트 및 운영 품질에 대한 지속적인 모니터링을 지원합니다.
* 서버측 비밀 저장소 없음: MCP 배포는 고객 자격 증명을 저장하지 않으며 클라이언트는 요청별로 제공해야 합니다.
* 토큰 처리: 액세스 토큰은 수명이 짧고, 토큰 응답은 no-store로 표시되며, 토큰은 쿼리 문자열 전송이 아닌 표준 인증 메커니즘을 통해 수락됩니다.
* 역할 기반 운영 액세스: 관리 배포 액세스는 Adobe 인프라 역할 및 그룹 기반 제어를 통해 제어되지만 데이터 평면 권한은 고객의 Marketo API 사용자 구성에서 상속됩니다.
* 감사 및 가시성: 보안 로깅, 마스킹, 모니터링 및 경고 기능을 사용하여 조사, 서비스 상태 추적 및 운영 감독을 지원할 수 있습니다.
