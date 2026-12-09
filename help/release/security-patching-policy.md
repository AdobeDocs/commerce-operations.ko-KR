---
title: 보안 패치 정책
description: 월별 Adobe Commerce 보안 패치, 격리된 중요 보안 수정 사항 및 격리된 보안 패치와 각 업데이트를 적용하는 방법에 대해 알아봅니다.
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 0%
---
# 보안 패치 정책

2027년 1월부터 Adobe Commerce은 각 릴리스 라인의 라이프사이클 단계에 따라 보안 수정 사항을 제공합니다.

- **표준 또는 확장 지원:** 작성기를 통해 제공되는 월별 누적 보안 패치 릴리스(`-pN`). CVSS(Common Vulnerability Scoring System) 점수가 높은 중요한 취약성이 있는 경우 Adobe은 격리된 중요한 보안 수정 사항(선택 사항)도 릴리스합니다.
- **보안 전용 전환 기간:** Adobe Commerce 2.4.4 및 2.4.5에 대한 제한적이고 비누적적인 격리된 보안 패치는 확장 지원이 종료된 후 각 릴리스 라인의 [보안 전용 전환 기간](lifecycle-policy.md#security-only-transitional-period) 동안에만 사용할 수 있습니다. Adobe Commerce 2.4.6은 전환 기간 동안 보안 전용 `-pN` 릴리스를 대신 받습니다.

## 월별 보안 패치 릴리스

2027년 1월부터 Adobe은 표준 또는 확장 지원에서 릴리스 라인에 대한 보안 패치를 `-pN` 접미사로 식별되는 버전 관리된 작성기 패키지로 매월 릴리스합니다.

이러한 누적 릴리스에는 해당 릴리스 라인에 대해 이전에 릴리스된 모든 보안, 규정 준수 및 품질 핫픽스가 포함됩니다. 고객은 최신 보안 패치 릴리스로 업그레이드하여 현재 보안 기준을 유지해야 합니다.

확장 지원 보안 패치는 Adobe Commerce 고객만 사용할 수 있으며 Magento Open Source 설치에는 사용할 수 없습니다.

Adobe Commerce 2.4.6은 2027년 9월 1일부터 2028년 5월 31일까지 보안 전용 `-pN` 릴리스를 격리 보안 패치가 아닌 보안 전용 전환 기간 동안 계속 받습니다. Adobe은 해당 기간 동안 Adobe Commerce 지원을 통해 제기된 기능 버그에 대한 수정 사항을 포함하여 이 릴리스 라인에 대한 새로운 품질 수정 사항을 제공하지 않습니다.

## 중요한 보안 수정 사항이 격리됨

2027년 1월부터 Adobe은 취약점의 CVSS 점수가 9.0 이상인 경우 표준 또는 확장 지원의 릴리스 라인에 대해 매월 [격리된 중요 보안 수정](versioning-policy.md#isolated-critical-security-fix)을 릴리스합니다. 해당 `-pN` 릴리스에 각 수정 사항이 포함되어 있으므로 이를 선택적으로 적용할 수 있습니다. 최신 `-pN` 릴리스로 업그레이드하는 작업은 대체하지 않습니다. 보안 전용 전환 기간 동안 Adobe Commerce 2.4.4 및 2.4.5는 격리된 보안 패치를 대신 받는 반면 2.4.6은 보안 전용 `-pN` 릴리스를 받습니다.

## 보안 전용 전환 기간 동안 보안 패치 격리

2027년 1월부터 격리된 보안 패치는 확장 지원이 종료된 후 해당 [보안 전용 전환 기간](lifecycle-policy.md#security-only-transitional-period) 동안 Adobe Commerce 2.4.4 및 2.4.5에서만 사용할 수 있습니다.

격리된 보안 패치에는 전체 Composer 패키지가 아닌 특정 코드 비교 파일로 제공되는 하나 이상의 특정 보안 취약점을 해결하는 데 필요한 코드만 포함됩니다.

이 기간 동안 격리된 보안 패치가 해당 릴리스 라인의 월별 `-pN` 릴리스를 대체합니다. 비누적형: 각 파일에는 지정된 수정 사항만 포함되어 있으며 고객은 필요한 순서로 적용 가능한 모든 파일을 적용해야 합니다.

| Adobe Commerce 릴리스 라인 | 보안 전용 전환 기간 종료 |
| --- | --- |
| 2.4.4 | 2027년 5월 31일 |
| 2.4.5 | 2027년 5월 31일 |

보안 전용 전환 기간은 각 적격 릴리스 라인의 확장 지원이 종료된 후 1회의 시간 제한 예외입니다. Adobe Commerce 2.4.4 및 2.4.5에 대해 격리된 보안 패치를 제공하며 2.4.6에 대해 보안 전용 `-pN` 릴리스를 제공합니다. 이 기간 동안의 품질 수정 사항은 배달 방법에 포함되지 않습니다.

## 보안 업데이트 적용

릴리스 라인의 지원 상태에 따라 2027년 1월부터 다음 절차가 적용됩니다.

### 표준 또는 확장 지원의 릴리스 라인

1. 릴리스 라인에 대한 [릴리스 일정](schedule.md), 보안 공지 및 릴리스 정보를 검토하십시오.

1. [보안 패치 업그레이드 지침](../upgrade/implementation/perform-upgrade.md#example---security-patch)에 따라 작성기를 통해 최신 월별 `-pN` 릴리스로 업그레이드하십시오.

1. 프로덕션에 배포하기 전에 스테이징에서 업그레이드를 확인합니다.

>[!NOTE]
>
>2027년 1월부터 누적 `-pN` 릴리스를 즉시 배포할 수 없는 경우 해당 격리된 중요 보안 수정 사항을 선택적으로 적용할 수 있습니다. 해당 `-pN` 릴리스에 동일한 수정 사항이 포함되어 있습니다.

### 보안 전용 전환 기간의 릴리스 라인

Adobe Commerce 2.4.6의 경우 [보안 패치 업그레이드 지침](../upgrade/implementation/perform-upgrade.md#example---security-patch)에 따라 Composer를 통해 최신 보안 전용 `-pN` 릴리스로 업그레이드하십시오. 프로덕션에 배포하기 전에 스테이징에서 업그레이드를 확인합니다.

다음 격리된 보안 패치 지침은 Adobe Commerce 2.4.4 및 2.4.5에만 적용됩니다.

1. **자격 확인** 릴리스 라인이 보안 전용 전환 기간 내에 있는지 확인합니다.
1. **보안 게시판 및 설치 지침을 검토하십시오.** 영향을 받는 취약성, 구성 요소 및 패치 사전 요구 사항을 식별합니다.
1. **기준 버전을 확인합니다.** 격리된 보안 패치는 해당 릴리스 라인의 최신 보안 패치 릴리스(최신 `-p` 버전)에 대해서만 테스트됩니다. 격리된 패치를 적용하기 전에 해당 기준으로 업그레이드하십시오.
1. **설치된 수정 사항을 확인하십시오.** [Commerce 버전 도구](../tools/commerce-version-tool/intro.md)를 사용하여 설치되거나 누락된 패치를 식별하십시오. 또한 클라우드 고객은 이미 포함되어 있을 수 있는 수정 사항을 수동으로 적용하기 전에 설치된 [Commerce 버전용 클라우드 패치](https://experienceleague.adobe.com/ko/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest)를 검토해야 합니다.
1. **적용 가능한 누락된 패치를 모두 순서대로 적용합니다.** 설치 지침에 따라 설치된 구성 요소 버전과 일치하는 파일을 사용하십시오. 최신 격리된 패치만 적용하면 이전 수정 사항이 포함되지 않습니다.
1. **유효성 검사 및 배포.** 스테이징에서 테스트하고, 일반적인 변경 프로세스를 통해 배포하고, 결과 패치 상태를 확인합니다.

## FAQ(자주 묻는 질문)

다음 답변에서는 월별 보안 패치 릴리스, 격리된 중요 보안 수정 사항 및 격리된 보안 패치가 어떻게 다른지 설명합니다.

### 지원되는 릴리스 라인은 2027년에 격리된 보안 패치를 받습니까?

아니. 2027년 1월부터 표준 또는 확장 지원의 릴리스 라인은 대신 월별 누적 `-pN` 보안 패치 릴리스와 격리된 중요 보안 수정 사항(선택 사항)을 받게 됩니다. 그때까지 [2026 일정](schedule.md)에 이어 릴리스가 적용되는 기존의 격리된 보안 패치 정책이 적용됩니다.

### 격리된 중요한 보안 수정 사항은 격리된 보안 패치와 어떻게 다릅니까?

2027년 1월부터 격리된 중요 보안 수정 사항은 표준 또는 확장 지원의 릴리스 라인에 대한 선택적 단일 업데이트 수정 사항을 제공하며 해당 `-pN` 릴리스에 포함됩니다. CVSS 점수가 9.0 이상인 취약점에 대해서만 릴리스됩니다. 이 정책에 따라 격리된 보안 패치는 보안 전용 전환 기간 동안 Adobe Commerce 2.4.4 및 2.4.5에 대해서만 적용됩니다. 이 두 릴리스 라인에는 새 `-pN` 릴리스가 없습니다. Adobe Commerce 2.4.6은 대신 전환 기간 동안 보안 전용 `-pN` 릴리스를 받습니다.

### 모든 이전 릴리스 제품에는 보안 패치가 별도로 제공됩니까?

아니. 2027년 1월부터 각 릴리스 라인의 확장 지원이 종료되면 게시된 보안 전용 전환 기간 동안 자격 요건이 Adobe Commerce 2.4.4 및 2.4.5로 제한됩니다.

### 격리된 보안 패치를 적용하는 대신 누적 릴리스를 기다릴 수 있습니까?

Adobe Commerce 2.4.4 및 2.4.5의 경우 보안 전용 전환 기간 동안 월별 누적 `-pN` 릴리스가 아닌 격리된 보안 패치를 통해 수정 사항이 제공됩니다. 이후 누적 릴리스에 각 릴리스 라인에 대한 이러한 수정 사항이 포함되어 있다고 가정하지 마십시오. 적용 가능한 모든 격리된 보안 패치를 적용하거나 지원되는 릴리스로 업그레이드합니다. Adobe Commerce 2.4.6은 대신 전환 기간 동안 보안 전용 `-pN` 릴리스를 받습니다.

### 격리된 보안 패치를 적용하면 릴리스 라인의 라이프사이클이 연장됩니까?

아니. 패치를 적용해도 게시된 종료 날짜는 변경되지 않습니다. 보안 전용 전환 기간이 끝나면 격리된 보안 패치 릴리스가 중지됩니다.

### 이 변경 사항으로 긴급 핫픽스가 제거됩니까?

아니. 긴급 핫픽스는 [Adobe Commerce 릴리스 정책](versioning-policy.md#hotfix)에서 제어하는 별도의 패치 유형입니다. 이 변경 사항은 예약된 보안 업데이트의 전달과 관련이 있습니다.

## 관련 리소스

- [Adobe Commerce 라이프사이클 정책](lifecycle-policy.md)
- [Adobe Commerce 릴리스 정책](versioning-policy.md)
- [패치 릴리스 일정](schedule.md)
- [Commerce 버전 도구](../tools/commerce-version-tool/intro.md)
- [Adobe 보안 게시판 및 권고 조치](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
