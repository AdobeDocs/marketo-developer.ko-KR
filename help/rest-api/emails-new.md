---
title: 이메일
feature: REST API
description: Marketo Asset REST API를 사용하여 이메일을 검색하고, 콘텐츠와 승인 상태를 관리하며, 종속성을 검사할 수 있습니다.
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1631'
ht-degree: 10%
---
# 이메일

이메일은 메시지 메타데이터와 콘텐츠 구성을 정의하는 에셋 레코드입니다. 설정 및 승인 상태도 정의합니다.

전체 API 스키마에 대해서는 [전자 메일 끝점 참조](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New))를 참조하십시오.

새 이메일 디자이너로 만든 이메일은 v1 이메일 엔드포인트 응답에 나타날 수 있습니다(예: [이메일 가져오기](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET)&#x200B;(`GET /rest/asset/v1/emails.json`)). 일부 필드가 null이거나 불완전할 수 있습니다. 전체 에셋 세부 정보는 이 문서의 끝점을 사용하십시오. 전자 메일을 나열하려면 [필터 끝점](#filter)(`GET /rest/asset/v2/email/filter`)을 사용합니다.

전자 메일은 Marketo 전자 메일 ID로 식별됩니다(예: `146`). 경로 및 다음 필드에서 이 ID를 사용합니다.

* `contentId`
* `assetId`
* `assetIds`

## 요청 헤더 {#access}

요청을 인증하려면 `Authorization` 헤더에서 액세스 토큰을 보내십시오. 자세한 내용은 [인증](authentication.md)을 참조하세요. 요청에는 `marketo`(으)로 설정된 `x-app-type` 헤더도 필요합니다.

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## 권한

API 전용 사용자의 경우 작업 영역별로 권한이 확인됩니다. API 역할은 자산이 포함된 작업 영역에서 권한을 부여해야 합니다.

| 엔드포인트 | 필수 권한 |
| --- | --- |
| [ID로 전자 메일 받기](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | 이메일 작업 영역에서 읽기 전용 Assets 또는 읽기-쓰기 Assets |
| [전자 메일 일괄 가져오기](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | 각 이메일의 작업 영역에서 읽기 전용 Assets 또는 읽기-쓰기 Assets |
| [전자 메일 나열](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | 요청한 작업 영역(또는 `folderId`의 작업 영역)에서 읽기 전용 Assets 또는 읽기-쓰기 Assets |
| [전자 메일 만들기](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | 대상 작업 영역에서 Assets 읽기-쓰기 |
| [전자 메일 업데이트](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | 이메일 작업 영역에서 Assets 읽기-쓰기 |
| [전자 메일 복제](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | 소스 이메일의 작업 영역과 대상 작업 영역 모두에서 Assets 읽기-쓰기 |
| [이메일 상태 업데이트](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | 이메일 작업 영역에서 Assets 읽기-쓰기 |
| [전자 메일 삭제](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | 이메일 작업 영역에서 Assets 읽기-쓰기 |
| [이메일 대량 삭제](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | 각 이메일의 작업 영역에서 Assets 읽기-쓰기 |
| [사용한 전자 메일 가져오기](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email) | 읽기 전용 Assets 또는 읽기-쓰기 Assets |
| [다음 사용자가 사용하는 전자 메일 일괄 가져오기](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email) | 읽기 전용 Assets 또는 읽기-쓰기 Assets |

요청이 `folderId` 또는 `programId`과(와) 함께 `workspaceId`을(를) 제공하면 `workspaceId`이(가) 해당 폴더 또는 프로그램의 작업 영역과 일치해야 합니다.

## 응답

성공한 응답에는 `success`, `requestId`이(가) 포함되며, 대부분의 끝점에 `result`이(가) 포함됩니다. 대부분의 끝점은 `result`을(를) [전자 메일 개체](#email-object)의 배열로 반환합니다. 필터 끝점이 대신 [페이지 개체](#filter)를 반환하고 삭제 끝점은 `result`을(를) 반환하지 않습니다.

### 이메일 개체

이메일 개체에는 다음 필드가 포함되어 있습니다.

| 필드 | 유형 | 설명 |
| --- | --- | --- |
| `id` | 문자열 | 이메일의 Marketo ID. |
| `name` | 문자열 | 이메일 이름. |
| `description` | 문자열 | 이메일 설명. |
| `appType` | 문자열 | 에셋의 애플리케이션 유형입니다. |
| `headers` | 오브젝트 | 메시지 머리글입니다. [머리글](#headers)을 참조하세요. |
| `metadata` | 오브젝트 | 자산에 대한 감사 정보. [메타데이터](#metadata)를 참조하십시오. |
| `settings` | 오브젝트 | 이메일 설정. [설정](#settings)을 참조하세요. |
| `status` | 문자열 | 이메일 상태. |
| `state` | 문자열 | 이 이메일 버전의 상태입니다. |
| `virtualId` | 문자열 | 이메일의 모든 버전에서 공유되는 식별자. |
| `associatedStates` | 배열 | 에셋의 버전/상태(예: 초안 또는 승인됨) 각 항목에는 `contentId`, `externalId` 및 `state`이(가) 있습니다. |
| `appData` | 오브젝트 | 이메일의 위치 및 프로그램 컨텍스트. [앱 데이터](#app-data)를 참조하세요. |
| `templateId` | 문자열 | 이메일이 기반으로 하는 이메일 템플릿 ID. |
| `externalId` | 문자열 | 이메일의 외부 식별자. |
| `editorContext` | 오브젝트 | 편집기 컨텍스트. `dynamicContent`(개체)을(를) 포함합니다. |
| `scriptEngine` | 문자열 | 이메일에 사용되는 스크립트 엔진입니다. |
| `data` | 오브젝트 | 이메일 콘텐츠. `html.body`(문자열), `text.body`(문자열) 및 `text.syncFromHtml`(부울)을 포함합니다. 반환한 사람:<ul><li>ID로 가져오기</li><li>일괄 가져오기</li><li>만들기</li><li>업데이트</li><li>복제</li><li>이메일 상태 업데이트</li></ul>필터에서 반환되지 않았습니다. |

#### 헤더

메시지 머리글에는 다음 필드가 포함되어 있습니다.

| 필드 | 유형 | 설명 |
| --- | --- | --- |
| `subject` | 문자열 | 이메일 제목. 만들기에 필요합니다. |
| `fromName` | 문자열 | 보낸 사람 이름. |
| `fromEmail` | 문자열 | 보낸 사람 이메일 주소. |
| `replyEmail` | 문자열 | 회신 이메일 주소. |
| `preheader` | 문자열 | 사전 머리글 텍스트. |
| `ccEmails` | 문자열 배열 | 참조 수신자. |

#### 메타데이터

메타데이터에는 다음 감사 필드가 포함되어 있습니다.

| 필드 | 유형 |
| --- | --- |
| `createdBy` | 문자열 |
| `createdAt` | 문자열 |
| `createdById` | 문자열 |
| `createdByAepId` | 문자열 |
| `modifiedBy` | 문자열 |
| `modifiedAt` | 문자열 |
| `modifiedById` | 문자열 |
| `modifiedByAepId` | 문자열 |

#### 설정

다음 표는 요청에서 수락되고 응답으로 반환되는 설정을 보여 줍니다.

| 필드 | 유형 | 요청 | 응답 |
| --- | --- | --- | --- |
| `isOperational` | 부울 | 예 | 예 |
| `isTextOnly` | 부울 | 예 | 예 |
| `isWebPageView` | 부울 | 예 | 예 |
| `enableUrlTracking` | 부울 | 예 | 예 |
| `brandedDomain` | 문자열 | 예 | 예 |
| `dedicatedIp` | 문자열 | 예 | 아니요 |
| `disableOpenTracking` | 부울 | 아니요 | 예 |

#### 앱 데이터

앱 데이터는 이메일의 위치와 프로그램 컨텍스트를 설명합니다.

| 필드 | 유형 | 요청 | 응답 | 설명 |
| --- | --- | --- | --- | --- |
| `editorType` | 문자열 | 예 | 예 | 편집기 유형. |
| `workspaceId` | 문자열 | 예 | 예 | Workspace ID. |
| `folderId` | 문자열 | 예 | 예 | 폴더 ID. |
| `programId` | 문자열 | 예 | 예 | 프로그램 ID. 응답에서 이메일이 프로그램 아래에 있을 때만 표시됩니다. |
| `programName` | 문자열 | 아니요 | 예 | 프로그램 이름. 이메일이 프로그램 아래에 있을 때만 표시됩니다. |
| `programType` | 문자열 | 아니요 | 예 | 프로그램 유형. 이메일이 프로그램 아래에 있을 때만 표시됩니다. |

### 오류수

오류 응답에는 `success`, `requestId` 및 `errors` 배열이 포함됩니다. 각 항목에는 다음 필드가 포함될 수 있습니다.

| 필드 | 유형 | 설명 |
| --- | --- | --- |
| `key` | 문자열 | 오류 키. |
| `message` | 문자열 | 오류 메시지. |
| `code` | 문자열 | 오류 코드. |
| `dynamicMessage` | 문자열 | 동적 값이 있는 오류 메시지. |
| `type` | 문자열 | 항목의 심각도: `info`, `warning` 또는 `error`. |
| `source` | 문자열 | 항목의 원본. 해당 예는 다음과 같습니다.<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | 문자열 | 오류 메시지. |
| `errorPosition` | 오브젝트 | 항목이 참조하는 콘텐츠의 위치입니다(스크립트/유효성 검사 오류). |

## 쿼리

Marketo 이메일 ID, ID 목록 또는 필터 끝점으로 이메일 메타데이터를 검색합니다.

### ID별

콘텐츠를 포함한 단일 이메일을 반환합니다.

#### 요청

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### 응답

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 일괄 가져오기

콘텐츠를 포함하여 단일 요청에서 ID로 여러 이메일을 검색합니다. `assetIds`은(는) 필수입니다. 각 요청은 최대 20개의 자산을 승인할 수 있습니다.

#### 요청

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### 응답

응답의 형식이 [ID별](#by-id)과(와) 같습니다. `result`의 에셋당 [전자 메일 개체](#email-object)가 있습니다.

### 필터

필터 끝점은 작업 공간 내에서 검색하고 추가 쿼리 매개 변수를 지원합니다. `workspaceId`은(는) 필수입니다.

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| `workspaceId` | 문자열 | 필수 여부. 필터 요청의 범위를 지정하는 데 사용되는 Workspace 식별자입니다. |
| `folderId` | 문자열 | 결과를 단일 폴더 또는 프로그램으로 필터링합니다. |
| `folderType` | 문자열 | `folderId` 유형: `Folder` 또는 `Program`. |
| `status` | 문자열 배열 | 하나 이상의 이메일 상태별로 필터링하는 반복된 매개 변수입니다. |
| `pageIndex` | 정수 | 페이지 매김된 결과에 대한 0부터 시작하는 페이지 인덱스입니다. |
| `pageSize` | 정수 | 페이지당 반환할 최대 결과 수. 최대값은 50입니다. |
| `createdAtStart` | 문자열 | 이 타임스탬프에서 또는 그 이후에 생성된 에셋을 반환합니다. |
| `createdAtEnd` | 문자열 | 이 타임스탬프나 그 이전에 생성된 에셋을 반환합니다. |
| `modifiedAtStart` | 문자열 | 이 타임스탬프에서 또는 그 이후에 수정된 자산을 반환합니다. |
| `modifiedAtEnd` | 문자열 | 이 타임스탬프에서 또는 그 이전에 수정된 자산을 반환합니다. |
| `name` | 문자열 | 결과를 이메일 이름으로 필터링합니다. |
| `sortKey` | 문자열 | 결과 정렬에 사용되는 필드를 선택합니다. |
| `sortOrder` | 문자열 | 정렬 방향을 설정합니다. `ASC` 또는 `DESC`. |
| `isCreatedByMe` | 부울 | 현재 사용자가 만든 에셋으로 결과를 제한합니다. |
| `isModifiedByMe` | 부울 | 현재 사용자가 마지막으로 수정한 에셋으로 결과를 제한합니다. |
| `templateId` | 문자열 | 템플릿 식별자로 결과를 필터링합니다. |
| `scriptEngine` | 문자열 | 결과를 스크립트 엔진 구성으로 필터링합니다. |
| `isValueNonNullable` | 문자열 | 값이 Null을 허용하지 않는지 여부를 기준으로 필터링합니다. |
| `includeArchived` | 부울 | 결과에 보관된 에셋을 포함합니다. |

이름으로 전자 메일을 찾으려면 `name` 매개 변수를 사용하십시오.

#### 요청

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 응답

`result`은(는) `totalItems`, `pageSize`, `currentPage` 및 [전자 메일 개체](#email-object)의 `items` 배열을 포함하는 페이지 개체입니다. 항목에 `data`이(가) 포함되어 있지 않습니다.

`totalItems` 수에 A/B 테스트 변형이 포함되어 있습니다. 그러나 A/B 테스트 변형 이메일 자체는 `items`에서 반환되지 않습니다.

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 만들기

이메일을 만들려면 JSON 페이로드를 보냅니다. `name`, `appData` 및 `headers`이(가) 필요합니다. `headers.subject`은(는) 필수이며 `appData`은(는) `folderId`, `workspaceId` 또는 `programId` 중 하나 이상을 포함해야 합니다.

### 필드 만들기

이 요청에서는 다음 필드를 사용할 수 있습니다.

| 필드 | 유형 | 설명 |
| --- | --- | --- |
| `name` | 문자열 | 필수 여부. 이메일 이름. |
| `description` | 문자열 | 이메일 설명. |
| `appData` | 오브젝트 | 필수 여부. 이메일이 만들어지는 위치와 편집 방법. 요청 필드에 대해서는 [앱 데이터](#app-data)를 참조하십시오. |
| `headers` | 오브젝트 | 필수 여부. 메시지 머리글입니다. `subject`은(는) 필수입니다. 필드에 대해서는 [머리글](#headers)을 참조하십시오. |
| `settings` | 오브젝트 | 이메일 설정. 요청 필드에 대해서는 [설정](#settings)을 참조하십시오. |
| `data` | 오브젝트 | 전자 메일 콘텐츠: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | 오브젝트 | 편집기 컨텍스트: `dynamicContent`. |
| `templateId` | 문자열 | 이메일을 만들 이메일 템플릿 ID. 제공된 경우 템플릿의 콘텐츠가 요청에서 전송된 `data`을(를) 덮어씁니다. |

### 요청

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### 응답

만든 전자 메일을 [전자 메일 개체](#email-object)(ID [&#128279;](#by-id)별 과(와) 동일한 형식)로 반환합니다.

## 업데이트

이메일을 업데이트하려면 Marketo 이메일 ID를 지정하고 변경할 필드를 전송합니다. 모든 속성은 선택 사항이며 헤더 필드는 필요하지 않습니다. 요청은 [만들기](#create)에 설명된 대로 다음 필드를 수락합니다.

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

`templateId`이(가) 제공되면 템플릿의 콘텐츠가 전자 메일의 기존 콘텐츠와 요청에서 전송된 `data`을(를) 모두 덮어씁니다.

### 요청

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### 응답

업데이트된 전자 메일을 [전자 메일 개체](#email-object)(ID [&#128279;](#by-id)별 과(와) 동일한 형식)로 반환합니다.

## 상태 관리

이메일은 초안 및 승인된 라이프사이클을 사용합니다. 이메일의 승인 상태를 변경하려면 상태 전환 끝점을 사용하십시오. `contentId` 및 `action`은(는) 필수입니다.

유효한 `action` 값은 다음과 같습니다.

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### 요청

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### 응답

전환 후 전자 메일을 [전자 메일 개체](#email-object)(으)로 반환합니다(ID [&#128279;](#by-id)별 와(과) 동일한 형식).

## 복제

기존 전자 메일의 복사본을 만들려면 복제 끝점을 사용하십시오. `assetId`, `newAsset.name` 및 `newAsset.appData`이(가) 필요합니다. `newAsset.description`은(는) 선택 사항입니다.

`newAsset.appData`은(는) 대상 폴더, 프로그램 또는 작업 영역을 식별합니다. `folderId`, `workspaceId` 또는 `programId` 중 하나 이상을 포함해야 합니다. `workspaceId`이(가) `folderId` 또는 `programId`과(와) 함께 제공되면 해당 폴더 또는 프로그램의 작업 영역과 일치해야 합니다.

### 요청

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### 응답

새 전자 메일을 [전자 메일 개체](#email-object)(ID [&#128279;](#by-id)별 과(와) 동일한 형식)로 반환합니다.

## 삭제

이메일을 삭제하려면 해당 Marketo 이메일 ID를 지정합니다.

### 요청

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

이 끝점은 경로에서 자산 `id`을(를) 가져오며 요청 본문을 정의하지 않습니다.

### 응답

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### 일괄 삭제

단일 요청에서 ID별로 여러 이메일을 삭제합니다. `assetIds`은(는) 필수입니다. 각 요청은 최대 20개의 자산을 승인할 수 있습니다.

다른 에셋이 에셋을 참조하더라도 에셋을 삭제하려면 `ignoreUsedBy`을(를) `true`(으)로 설정하십시오.

#### 요청

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### 응답

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## 사용 주체

전자 메일을 참조하는 자산을 검색하려면 `usedby` 끝점을 사용하십시오. `assetId`은(는) 필수입니다. `pageIndex`, `pageSize` 및 `type`은(는) 선택 사항입니다.

### 요청

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### 응답

`result`은(는) 참조 자산의 배열입니다. 각 항목에는 다음 필드가 포함되어 있습니다.

* `id`
* `name`
* `appData`, `editorType`, `folderId` 및 `workspaceId` 포함
* `channel`
* `contentType`
* `externalId`

`pageDetails`에 `totalItems`, `pageSize` 및 `currentPage`이(가) 포함되어 있습니다.

다음 응답은 다른 에셋이 참조하지 않는 이메일에 대한 것입니다.

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### 대량 사용

지정된 각 전자 메일의 사용 여부와 사용 위치 수(`count`)를 반환합니다. 참조하는 에셋 자체는 반환하지 않습니다. `assetIds`은(는) 필수입니다. 각 요청은 최대 50개의 자산을 승인할 수 있습니다.

#### 요청

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### 응답

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## 참고

* 대량 가져오기 및 대량 삭제는 요청당 최대 20개의 자산을 허용합니다. 에서 사용하는 벌크는 최대 50개를 허용합니다.
* 필터 끝점의 `pageSize`에는 최대값이 50입니다.
* 사용 가능한 필드의 전체 스키마에 [끝점 참조](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New))를 사용하십시오.
