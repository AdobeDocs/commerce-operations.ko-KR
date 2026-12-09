---
title: 패치 릴리스 일정
description: Adobe이 지원되는 각 Adobe Commerce 릴리스 라인에 대해 월별 보안 패치, 격리된 보안 수정 및 기타 패치를 릴리스할 계획을 세우는 시기에 대해 알아봅니다.
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: c5e6aef5f744a04cbdfc0e7373150e1161875c45
workflow-type: tm+mt
source-wordcount: '1000'
ht-degree: 3%
---

# 패치 릴리스 일정

Adobe은 조기 채택자에게 향상된 기능을 더 빨리 제공하면서 제품 업그레이드를 단순하고 예측 가능하게 만드는 것 사이의 올바른 균형을 찾기 위해 끊임없이 노력하고 있습니다([버전 관리 정책](versioning-policy.md) 참조).

이 일정의 목적은 Adobe이 핵심 Adobe Commerce PHP 애플리케이션의 지원되는 각 릴리스 라인에 대해 [패치](versioning-policy.md#patch-release) 릴리스를 발표할 계획인 날짜를 제공하는 것입니다. 패치 릴리스는 핵심 코드 베이스를 업그레이드하여 플랫폼을 안전하고 안정적이며 성능을 유지할 수 있는 기회입니다.

>[!NOTE]
>
>새로운 기능, 클라우드 인프라 및 확장성 릴리스에 대한 자세한 내용은 [Adobe Commerce 서비스](https://experienceleague.adobe.com/en/docs/commerce/user-guides/release-information/release-notes-all) 릴리스 설명서를 참조하십시오.

이 페이지에 나열된 예약된 품질, 보안 및 Beta 패치 외에도 Adobe은 [품질 패치 도구](../tools/quality-patches-tool/usage.md)를 통해 [개별 패치](versioning-policy.md#individual-patch)에 대한 액세스를 제공합니다. 이 도구를 사용하면 설치된 Adobe Commerce 버전에 사용할 수 있는 모든 개별 패치에 대한 일반 정보를 적용, 되돌리기 및 볼 수 있습니다.

Adobe Commerce 패치 릴리스는 다음 지침에 따라 릴리스됩니다.

- **격리된 중요 보안 수정**— 2027년 1월부터 Adobe은 표준 또는 확장 지원의 릴리스 라인에 대해 매월 케이던스로 [격리된 중요 보안 수정](versioning-policy.md#isolated-critical-security-fix)을 릴리스할 예정입니다. Adobe은 CVSS(Common Vulnerability Scoring System) 점수가 높은 중요한 취약성을 해결해야 하는 **개월 동안만 이러한 수정 사항을**&#x200B;합니다. 이러한 취약성이 없으면 몇 개월 후에 격리된 중요한 보안 수정 사항이 릴리스되지 않습니다. 심각한 취약점이 가능한 한 빨리 수정될 수 있도록 Adobe은 누적 보안 &#39;-p&#39; 릴리스와 함께 이러한 격리된 수정 사항을 릴리스합니다. 고객은 전체 누적 보안 릴리스 설치를 준비하는 동안 임시 보호를 위해 즉시 적용할 수 있습니다.

- **격리된 보안 패치**— 2027년 1월부터 개별 비누적 [보안 패치](versioning-policy.md#isolated-security-patch)이(가) 각각의 [보안 전용 전환 기간](lifecycle-policy.md#security-only-transitional-period) 동안 Adobe Commerce 2.4.4 및 2.4.5에 대해서만 릴리스되며, 확장 지원이 종료됩니다. 이러한 패치는 제한된 보안 수정 사항을 제공하며 품질 수정 사항은 포함하지 않습니다. 격리된 보안 패치는 해당 버전에 대해서만 테스트되므로 고객은 해당 릴리스 라인의 최신 보안 패치 릴리스(최신 `-p` 버전)를 사용해야 합니다.

- **보안 패치**—2027년 1월부터 [보안 패치](versioning-policy.md#security-patch-release)(`-p` 릴리스)가 [표준 또는 확장 지원](lifecycle-policy.md)의 모든 Adobe Commerce 릴리스 라인에 대해 매월 릴리스됩니다. 이러한 누적 패치에는 해당 릴리스 라인에 대해 이전에 릴리스된 모든 보안, 규정 준수 및 품질 핫픽스가 포함됩니다. 중요한 취약점이 가능한 한 빨리 해결될 수 있도록 지원하기 위해, Adobe은 해당하는 경우 누적 보안 패치 외에 격리된 중요한 보안 수정 사항을 릴리스합니다.

- **패치**—Adobe Commerce 2.4.x LTS 릴리스 라인(3년 지원 기간)용 전체 [패치](versioning-policy.md#patch-release)이 매년 릴리스됩니다.


- **Beta 패치**—Adobe Commerce 2.4.x LTS 릴리스 라인용 [베타 패치 1개](versioning-policy.md#beta-patch-release)가 매년 릴리스됩니다.

자세한 내용은 다음 달력을 참조하십시오. 기존 정책에 따른 릴리스는 2026년 달력을 따릅니다. 2026년 11월 또는 12월에 격리된 보안 패치가 릴리스되지 않았습니다. 2027년 달력에는 2027년 1월에 시작되는 월별 `-pN` 케이던스가 표시됩니다.

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![2026 Adobe Commerce 릴리스 일정에서 월별 보안 패치 및 격리된 보안 패치를 표시하며 11월 또는 12월에 격리된 보안 패치가 릴리스되지 않습니다. 같은 정보를 가진 테이블이 표시됩니다.](../assets/release/release-calendar.png)

+++2026년 달력을 표로 보기

| 릴리스 날짜 | 릴리스 | 보안 패치 | 고립된 보안 패치 |
| --- | --- | --- | --- |
| 1월 | 없음 | 없음 | 릴리스된 항목 없음 |
| 2월 | 없음 | 없음 | 릴리스된 항목 없음 |
| 3월 10일 | 2.4.9-베타1 | 2.4.8-p4, 2.4.7-p9, 2.4.6-p14, 2.4.5-p16, 2.4.4-p17 | 없음 |
| 4월 14일 | 없음 | 없음 | 릴리스된 항목 없음 |
| 5월 12일 | 2.4.9 | 2.4.8-p5, 2.4.7-p10, 2.4.6-p15, 2.4.5-p17, 2.4.4-p18 | 없음 |
| 6월 9일 | 없음 | 없음 | 예약된 항목 없음 |
| 7월 14일 | 없음 | 없음 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 8월 11일 | 없음 | 없음 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 9월 8일 | 없음 | 없음 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 10월 13일 | 2.4.10-알파 | 없음 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 11월 10일 | 없음 | 없음 | 격리된 보안 패치가 릴리스되지 않았습니다. |
| 12월 8일 | 없음 | 없음 | 격리된 보안 패치가 릴리스되지 않았습니다. |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![2027 Adobe Commerce 릴리스 일정에서 월별 보안 패치, 선택적으로 격리된 중요 보안 수정 사항 및 2.4.4 및 2.4.5용 격리된 보안 패치를 보여 줍니다. 같은 정보를 가진 테이블이 표시됩니다.](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>9월의 Adobe Commerce `2.4.6-p24` 및 10월의 `2.4.6-p25`은(는) 보안 전용 릴리스이며 새로운 품질 수정 사항을 제공하지 않습니다. 2.4.6 보안 전용 전환 기간은 2027년 9월 1일부터 2028년 5월 31일까지입니다.

+++2027년 달력을 표로 보기

표준 또는 확장 지원의 릴리스 라인에 대해 격리된 중요한 보안 수정 사항이 1월부터 10월까지 매월 릴리스될 수 있습니다.

| 릴리스 날짜 | 릴리스 | 보안 패치 | 고립된 보안 패치 |
| --- | --- | --- | --- |
| 1월 12일 | 없음 | 2.4.9-p1, 2.4.8-p6, 2.4.7-p11, 2.4.6-p16 | 2.4.5, 2.4.4 |
| 2월 8일 | 없음 | 2.4.9-p2, 2.4.8-p7, 2.4.7-p12, 2.4.6-p17 | 2.4.5, 2.4.4 |
| 3월 9일 | 없음 | 2.4.9-p3, 2.4.8-p8, 2.4.7-p13, 2.4.6-p18 | 2.4.5, 2.4.4 |
| 4월 13일 | 2.4.10-베타1 | 2.4.9-p4, 2.4.8-p9, 2.4.7-p14, 2.4.6-p19 | 2.4.5, 2.4.4 |
| 5월 11일 | 없음 | 2.4.9-p5, 2.4.8-p10, 2.4.7-p15, 2.4.6-p20 | 2.4.5, 2.4.4 |
| 6월 8일 | 2.4.10 | 2.4.9-p6, 2.4.8-p11, 2.4.7-p16, 2.4.6-p21 | 없음 |
| 7월 13일 | 없음 | 2.4.10-p1, 2.4.9-p7, 2.4.8-p12, 2.4.7-p17, 2.4.6-p22 | 없음 |
| 8월 10일 | 없음 | 2.4.10-p2, 2.4.9-p8, 2.4.8-p13, 2.4.7-p18, 2.4.6-p23 | 없음 |
| 9월 14일 | 없음 | 2.4.10-p3, 2.4.9-p9, 2.4.8-p14, 2.4.7-p19, 2.4.6-p24 | 없음 |
| 10월 12일 | 없음 | 2.4.10-p4, 2.4.9-p10, 2.4.8-p15, 2.4.7-p20, 2.4.6-p25 | 없음 |
| 11월 9일 | | 없음 | 없음 |
| 12월 14일 | | 없음 | 없음 |

+++

>[!ENDTABS]

>[!NOTE]
>
>확장 지원 패치는 확장 지원 릴리스 라인의 Adobe Commerce 고객만 사용할 수 있습니다. 2027년 1월부터 격리된 보안 패치는 [보안 전용 전환 기간](lifecycle-policy.md#security-only-transitional-period)의 릴리스 라인에서 Adobe Commerce 고객만 사용할 수 있습니다.

## 릴리스 알림 채널

Adobe은 다음 채널을 통해 고객에게 새 패치 릴리스에 대해 알립니다.

- [Adobe 보안 게시판 및 권고 조치](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- 이메일
- 제품 내 경고

>[!NOTE]
>
> 모든 부, 패치 및 보안 릴리스의 릴리스 날짜 및 일반 지원 종료 날짜는 [릴리스 버전](/help/release/versions.md)을 참조하십시오.
