---
title: 조각
feature: REST API
description: Marketo Asset REST API를 사용하여 조각을 검색하고, 콘텐츠와 승인 상태를 관리하고, 종속성을 검사합니다.
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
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
source-wordcount: '1401'
ht-degree: 8%
---
# 조각

조각은 이메일과 같은 다른 에셋에서 참조할 수 있는 재사용 가능한 콘텐츠 에셋입니다.

전체 API 스키마에 대해서는 [조각 끝점 참조](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New))를 참조하십시오.

새 이메일 디자이너로 만든 조각은 v1 코드 조각 끝점 응답에 나타날 수 있습니다(예: [코드 조각 가져오기](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET)&#x200B;(`GET /rest/asset/v1/snippets.json`)). 일부 필드가 null이거나 불완전할 수 있습니다. 전체 에셋 세부 정보는 이 문서의 끝점을 사용하십시오. 조각을 나열하려면 [필터 끝점](#filter)(`GET /rest/asset/v2/fragment/filter`)을 사용하십시오.

조각은 에셋 `id`(예: `699d6a06ee4ffd32f6a3604a`)로 식별됩니다. 경로 및 다음 필드에서 이 ID를 사용합니다.

* `contentId`
* `assetId`
* `assetIds`

조각의 Marketo ID가 `externalId`에서 반환됩니다.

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
| [ID별 조각 가져오기](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | 조각 작업 공간에서 읽기 전용 Assets 또는 읽기-쓰기 Assets |
| [조각 일괄 가져오기](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | 각 조각의 작업 영역에서 읽기 전용 Assets 또는 읽기-쓰기 Assets |
| [목록 조각](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | 요청한 작업 영역(또는 `folderId`의 작업 영역)에서 읽기 전용 Assets 또는 읽기-쓰기 Assets |
| [조각 만들기](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | 대상 작업 영역에서 Assets 읽기-쓰기 |
| [조각 업데이트](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | 조각 작업 영역에서 Assets 읽기-쓰기 |
| [조각 복제](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | 소스 조각의 작업 영역과 대상 작업 영역 모두에서 Assets 읽기-쓰기 |
| [조각 상태 업데이트](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | 조각 작업 영역에서 Assets 읽기-쓰기 |
| [조각 삭제](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | 조각 작업 영역에서 Assets 읽기-쓰기 |
| [조각 일괄 삭제](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | 각 조각의 작업 영역에서 Assets 읽기-쓰기 |
| [사용된 조각 가져오기](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment) | 읽기 전용 Assets 또는 읽기-쓰기 Assets |
| [&#128279;](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment)에서 사용하는 조각 일괄 가져오기 | 읽기 전용 Assets 또는 읽기-쓰기 Assets |

요청이 `folderId`과(와) 함께 `workspaceId`을(를) 제공하면 `workspaceId`은(는) 해당 폴더의 작업 영역과 일치해야 합니다.

## 응답

성공한 응답에는 `success`, `requestId`이(가) 포함되며, 대부분의 끝점에 `result`이(가) 포함됩니다. 대부분의 끝점은 `result`을(를) [조각 개체](#fragment-object)의 배열로 반환합니다. 필터 끝점이 대신 [페이지 개체](#filter)를 반환하고 삭제 끝점은 `result`을(를) 반환하지 않습니다.

### 조각 개체

조각 개체에는 다음 필드가 포함되어 있습니다.

| 필드 | 유형 | 설명 |
| --- | --- | --- |
| `id` | 문자열 | 조각의 자산 ID입니다. |
| `name` | 문자열 | 조각 이름. |
| `description` | 문자열 | 조각 설명. |
| `appType` | 문자열 | 에셋의 애플리케이션 유형입니다. |
| `metadata` | 오브젝트 | 자산에 대한 감사 정보. [메타데이터](#metadata)를 참조하십시오. |
| `settings` | 오브젝트 | 조각 설정. `fragmentType`(문자열), `fragmentSubType`(문자열) 및 `supportedChannels`(문자열 배열)을 포함합니다. |
| `thumbnail` | 오브젝트 | `url`을(를) 포함: 썸네일 이미지(일반적으로 Base64로 인코딩된 데이터 URI)입니다. |
| `status` | 문자열 | 조각의 상태입니다. |
| `state` | 문자열 | 조각의 이 버전 상태입니다. |
| `virtualId` | 문자열 | 조각의 모든 버전에서 공유되는 식별자. |
| `associatedStates` | 배열 | 에셋의 버전/상태(예: 초안 또는 승인됨) 각 항목에는 `contentId`, `externalId` 및 `state`이(가) 있습니다. |
| `appData` | 오브젝트 | 조각의 위치입니다. `editorType`, `folderId` 및 `workspaceId`을(를) 포함합니다. |
| `externalId` | 문자열 | 조각의 Marketo ID입니다. |
| `editorContext` | 오브젝트 | 편집기 컨텍스트. `dynamicContent`(개체)을(를) 포함합니다. |
| `scriptEngine` | 문자열 | 조각에 사용되는 스크립트 엔진입니다. |
| `themeId` | 문자열 | 조각과 연계된 테마의 ID. |
| `data` | 오브젝트 | 조각 컨텐츠. `html.body`(문자열), `text.body`(문자열) 및 `text.syncFromHtml`(부울)을 포함합니다. 반환한 사람:<ul><li>ID로 가져오기</li><li>일괄 가져오기</li><li>만들기</li><li>업데이트</li><li>복제</li><li>조각 상태 업데이트</li></ul>필터에서 반환되지 않았습니다. |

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

자산 ID, ID 목록 또는 필터 끝점으로 조각 메타데이터를 검색할 수 있습니다.

### ID별

콘텐츠를 포함한 단일 조각을 반환합니다.

#### 요청

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### 응답

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 일괄 가져오기

콘텐츠를 포함하여 단일 요청에서 ID로 여러 조각을 검색합니다. `assetIds`은(는) 필수입니다. 각 요청은 최대 20개의 자산을 승인할 수 있습니다.

#### 요청

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### 응답

응답의 형식이 [ID별](#by-id)과(와) 같습니다. `result`의 에셋당 하나의 [조각 개체](#fragment-object).

### 필터

필터 끝점은 작업 영역 내에서 검색합니다. `workspaceId` 매개 변수는 필수입니다.

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| `workspaceId` | 문자열 | 필수 여부. 필터 요청의 범위를 지정하는 데 사용되는 Workspace 식별자입니다. |
| `folderId` | 문자열 | 결과를 단일 폴더 또는 프로그램으로 필터링합니다. |
| `folderType` | 문자열 | `folderId` 유형: `Folder` 또는 `Program`. |
| `status` | 문자열 배열 | 하나 이상의 상태로 필터링되는 반복된 매개 변수입니다. |
| `pageIndex` | 정수 | 페이지 매김된 결과에 대한 0부터 시작하는 페이지 인덱스입니다. |
| `pageSize` | 정수 | 페이지당 반환할 최대 결과 수. 최대값은 50입니다. |
| `createdAtStart` | 문자열 | 이 타임스탬프에서 또는 그 이후에 생성된 에셋을 반환합니다. |
| `createdAtEnd` | 문자열 | 이 타임스탬프나 그 이전에 생성된 에셋을 반환합니다. |
| `modifiedAtStart` | 문자열 | 이 타임스탬프에서 또는 그 이후에 수정된 자산을 반환합니다. |
| `modifiedAtEnd` | 문자열 | 이 타임스탬프에서 또는 그 이전에 수정된 자산을 반환합니다. |
| `name` | 문자열 | 조각 이름으로 결과를 필터링합니다. |
| `fragmentType` | 문자열 | 조각 유형별로 결과를 필터링합니다. |
| `sortKey` | 문자열 | 결과 정렬에 사용되는 필드를 선택합니다. |
| `sortOrder` | 문자열 | 정렬 방향을 설정합니다. `ASC` 또는 `DESC`. |
| `isCreatedByMe` | 부울 | 현재 사용자가 만든 에셋으로 결과를 제한합니다. |
| `isModifiedByMe` | 부울 | 현재 사용자가 마지막으로 수정한 에셋으로 결과를 제한합니다. |
| `scriptEngine` | 문자열 | 결과를 스크립트 엔진 구성으로 필터링합니다. |
| `isValueNonNullable` | 문자열 | 값이 Null을 허용하지 않는지 여부를 기준으로 필터링합니다. |
| `includeArchived` | 부울 | 결과에 보관된 에셋을 포함합니다. |

이름별로 조각을 찾으려면 `name` 매개 변수를 사용하십시오.

#### 요청

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 응답

`result`은(는) `totalItems`, `pageSize`, `currentPage` 및 [조각 개체](#fragment-object)의 `items` 배열을 포함하는 페이지 개체입니다. 항목에 `data`이(가) 포함되어 있지 않습니다.

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 만들기

조각을 만들려면 JSON 페이로드를 보냅니다. `name`, `appData` 및 `settings`이(가) 필요합니다. `appData`은(는) `folderId` 또는 `workspaceId` 중 하나 이상을 포함해야 하며 `settings`은(는) `fragmentType` 및 `supportedChannels`을(를) 포함해야 합니다.

### 필드 만들기

이 요청에서는 다음 필드를 사용할 수 있습니다.

| 필드 | 유형 | 설명 |
| --- | --- | --- |
| `name` | 문자열 | 필수 여부. 조각 이름. |
| `description` | 문자열 | 조각 설명. |
| `appData` | 오브젝트 | 필수 여부. 조각이 저장되는 위치와 편집 방법: `editorType`, `folderId`, `workspaceId`. |
| `settings` | 오브젝트 | 필수. `fragmentType` (필수) 조각 범주를 식별합니다. `fragmentSubType`은(는) 조각 형식을 추가로 정의합니다. `supportedChannels` (필수) 조각을 사용할 수 있는 채널을 나열합니다. |
| `data` | 오브젝트 | 조각 콘텐츠: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | 오브젝트 | 편집기 컨텍스트: `dynamicContent`. |

### 요청

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### 응답

생성된 조각을 [조각 개체](#fragment-object)(ID [&#128279;](#by-id)별 과(와) 동일한 형식)로 반환합니다.

## 업데이트

조각을 업데이트하려면 해당 에셋 ID를 지정하고 변경할 필드를 전송합니다. 모든 속성은 선택 사항이며 `settings` 필드는 필요하지 않습니다. 요청은 [만들기](#create)에 설명된 대로 다음 필드를 수락합니다.

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### 요청

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### 응답

업데이트된 조각을 [ID별](#by-id)과(와) 동일한 형식의 [조각 개체](#fragment-object)(으)로 반환합니다.

## 상태 관리

조각은 초안 및 승인된 주기를 사용합니다. 조각의 승인 상태를 변경하려면 상태 전환 끝점을 사용합니다. `contentId` 및 `action`은(는) 필수입니다.

유효한 `action` 값은 다음과 같습니다.

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### 요청

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### 응답

전환 후 조각을 [ID별](#by-id)과(와) 동일한 형식의 [조각 개체](#fragment-object)(으)로 반환합니다.

## 복제

기존 조각의 복사본을 만들려면 클론 끝점을 사용합니다. `assetId`, `newAsset.name` 및 `newAsset.appData`이(가) 필요합니다. `newAsset.description`은(는) 선택 사항입니다.

`newAsset.appData`은(는) 대상 폴더 또는 작업 영역을 식별합니다. `folderId` 또는 `workspaceId` 중 하나 이상을 포함해야 합니다. 둘 다 제공되면 `workspaceId`은(는) 폴더의 작업 영역과 일치해야 합니다.

### 요청

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### 응답

새 조각을 [조각 개체](#fragment-object)(ID [&#128279;](#by-id)별 과(와) 동일한 형식)로 반환합니다.

## 삭제

조각을 삭제하려면 해당 에셋 ID를 지정합니다.

### 요청

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

이 끝점은 경로에서 조각 ID를 가져오며 요청 본문을 정의하지 않습니다.

### 응답

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### 일괄 삭제

단일 요청에서 ID별로 여러 조각을 삭제합니다. `assetIds`은(는) 필수입니다. 각 요청은 최대 20개의 자산을 승인할 수 있습니다.

다른 에셋이 에셋을 참조하더라도 에셋을 삭제하려면 `ignoreUsedBy`을(를) `true`(으)로 설정하십시오.

#### 요청

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### 응답

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## 사용 주체

조각을 참조하는 자산을 검색하려면 `usedby` 끝점을 사용하십시오. `assetId`은(는) 필수입니다. `pageIndex`, `pageSize` 및 `type`은(는) 선택 사항입니다.

### 요청

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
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

```json
{
  "success": true,
  "requestId": "6a1c#1900ab15134",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### 대량 사용

지정된 각 조각의 사용 여부와 사용된 위치 수(`count`)를 반환합니다. 참조하는 에셋 자체는 반환하지 않습니다. `assetIds`은(는) 필수입니다. 각 요청은 최대 50개의 자산을 승인할 수 있습니다.

#### 요청

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### 응답

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## 참고

* 대량 가져오기 및 대량 삭제는 요청당 최대 20개의 자산을 허용합니다. 에서 사용하는 벌크는 최대 50개를 허용합니다.
* 필터 끝점의 `pageSize`에는 최대값이 50입니다.
* 사용 가능한 필드의 전체 스키마에 [끝점 참조](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New))를 사용하십시오.
