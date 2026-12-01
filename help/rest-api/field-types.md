---
title: 필드 유형
feature: REST API
description: ISO 8601 날짜/시간, 텍스트 영역 제한, 통화 및 부울을 비롯한 정의, 예 및 형식이 포함된 Marketo 필드 유형의 포괄적인 목록입니다.
exl-id: a0ba9e02-ed42-4be3-9cdd-a97fee9a726e
TQID: 'https://experienceleague.adobe.com/Q-L1NCCS1caYip-niSrBAkp6k37ErzmsLCFvn7fRJW0'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: ad89fb33-8541-4339-afe7-bb13d1633714
    internal-label: Flow Step
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8987917abd2a56b0a10101667a69c195f813c6e5
workflow-type: tm+mt
source-wordcount: '473'
ht-degree: 6%
---
# 필드 유형

다음 표에서는 Marketo에서 사용할 수 있는 필드 유형을 설명합니다. 자세한 내용은 [사용자 지정 필드 유형 용어집](https://experienceleague.adobe.com/ko/docs/marketo/using/product-docs/administration/field-management/custom-field-type-glossary) 및 [필드 유형별 Marketo 필드 제한](https://nation.marketo.com/t5/knowledgebase/marketo-field-limits-by-field-type/ta-p/251613)을 참조하세요.

| 필드 유형 | 설명 | 예 |
| --- | --- | --- |
| 날짜/시간 | 날짜 및 시간을 입력하는 데 사용됩니다. [W3C 형식](https://www.w3.org/TR/NOTE-datetime)&#x200B;(ISO 8601)을 따릅니다. 가장 좋은 방법은 시간대 오프셋을 포함하는 것입니다. 완료 날짜 및 시간과 분: YYYY-MM-DDThh:mm:ssTZD - 여기서 TZD는 &quot;+hh:mm&quot; 또는 &quot;-hh:mm&quot;입니다. 참고: 일부 에셋 API는 `updatedAt` 및 `createdAt`에 대해 &quot;Z+0000&quot;을 TZD로 반환합니다. | 2010-05-07T15:41:32-05:00 |
| 이메일 | 이메일 주소를 허용하는 문자열 필드 | <example@example.com> |
| 부동 | 숫자 필드에는 실수가 포함되며 소수점 이하 자리를 사용할 수 있습니다. | 10.4 |
| 정수 | 정수 | 10 |
| 공식 | 잠재 고객 레코드에 있는 다른 필드의 데이터를 조작하여 값이 생성된 필드. 내보내지지 않으며 스마트 캠페인에서 사용할 수 없습니다. | 이 [문서](https://experienceleague.adobe.com/ko/docs/marketo/using/product-docs/administration/field-management/create-and-use-a-concatenated-string-formula-field) 보기 |
| 비율 | 정수로 표시되는 백분율 | 30 |
| URL | URL의 프로토콜을 포함하여 URL로 입력을 제한하는 텍스트 필드입니다. | <http://example.com/> |
| 전화 | 전화번호 | 111-111-1111 |
| 텍스트 영역 | 긴 텍스트입니다. | 최대 30,000바이트를 지원합니다. 표준 ASCII 문자는 문자당 1바이트를 사용합니다(최대 30,000자까지 가능). 유니코드 문자는 문자당 최대 4바이트를 사용할 수 있습니다(허용되는 문자 수를 30,000자 미만으로 줄임). |
| 문자열 | 짧은 텍스트 | 최대 255자 텍스트 |
| 점수 | 점수 변경 흐름 단계로 조작할 수 있는 정수 필드 | 10 |
| 부울(이전 확인란) | 사용자가 True(선택됨) 또는 False(선택되지 않음) 값을 선택할 수 있습니다. | True |
| 통화 | Marketo 구독에 대해 선택한 기본 통화 유형을 나타내는 부동 소수점 필드 | 10.40 |
| 일자 | 날짜에 사용됨. W3C 형식을 따릅니다. | 2010-05-07 |
| 참조 | 다른 레코드에 대한 키(외래 키)가 포함된 문자열 필드. | 담당자 회사 |

Date 및 DateTime 값은 `1000-01-01`에서 `9999-12-31` 사이여야 합니다.
포괄적 DateTime 범위는 미국/시카고로 전환된 후 `1000-01-01T00:00:00`부터 `9999-12-31T23:59:59`까지입니다. 날짜 값은 시간대로 변환되지 않습니다.

직접 개체 서비스 쓰기에서 이 범위를 벗어나는 ISO 모양의 Date 및 DateTime 값은 건너뜁니다. 업데이트는 기존 값을 유지하고 만들기는 일반 기본값을 사용합니다. 다른 잘못된 값은 기존 처리를 유지합니다. 명시적 `null`을(를) 보내면 해당 특성만 SQL `NULL`(으)로 설정되고 레코드를 삭제하지 않습니다. MktSync 쓰기의 경우 범위를 벗어난 Date 및 DateTime 값이 명시적 `null`(으)로 전송됩니다.
