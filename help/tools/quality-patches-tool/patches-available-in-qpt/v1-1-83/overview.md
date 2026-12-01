---
title: '개요: [!DNL Quality Patches Tool] (QPT) v1.1.83'
description: 이 하위 섹션에서는 [!DNL Quality Patches Tool] (QPT) v1.1.83에서 사용할 수 있는 패치로 해결된 문제에 대한 자세한 설명을 제공합니다.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-12-01T16:48:15.315Z'
TQID: 'https://experienceleague.adobe.com/rTNvQABnES3IvNz49L4CsrKnjOllhByskSekJKHgBkE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: 199bc8f1-8ab9-53ea-b630-8844fe65e6aa
    internal-label: Requisition lists
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
  - id: c133d64f-71ff-5db7-88f2-8e6f12425fac
    internal-label: Shared catalogs
  - id: d67c483c-f169-4aa5-94a8-4f326c254e16
    internal-label: Catalog rules
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 6b09a8b5a2eef10561a73804371faf8bf2aa1c56
workflow-type: tm+mt
source-wordcount: '523'
ht-degree: 0%
---
# 개요: [!DNL Quality Patches Tool]&#x200B;(QPT) v1.1.83

이 하위 섹션에서는 [!DNL Quality Patches Tool]&#x200B;(QPT) v1.1.83에서 사용할 수 있는 패치로 해결된 문제에 대한 자세한 설명을 제공합니다.

QPT v1.1.83에는 다음 패치가 포함됩니다.

1. **[ACP2E-4908](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4908.md)**: 각 스토어 보기의 각 제품에 대해 별도의 레이아웃 캐시 항목이 생성되었으므로 큰 카탈로그가 [!DNL Valkey]&#x200B;(또는 [!DNL Redis])에서 과도한 메모리 사용을 초래할 수 있는 문제를 해결했습니다.
1. **[AC-17975](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-17975.md)**: PHP 8.5를 사용할 때 Adobe Commerce 2.4.9에서 CLI 명령, 범주 편집, 디자인 구성 및 AJAX 고객 로그인이 실패하는 문제를 해결했습니다.
1. **[ACP2E-4877](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4877.md)**: *보류 중* 상태일 때 계정에서 결제를 사용하여 주문한 주문을 관리자에서 편집할 수 없는 문제를 해결했습니다.
1. **[AC-18096](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18096.md)**: 날짜 형식을 슬래시 구분(/)에서 대시 구분(-)으로 되돌려 Sales GraphQL 날짜 필드가 이전 릴리스와 다른 형식으로 날짜를 반환하는 문제를 해결했습니다.
1. **[AC-18128](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18128.md)**: GraphQL에서 반환된 주문 날짜 및 주문 설명 타임스탬프에 영어가 아닌 로케일 설정에서 잘못된 일정 날짜가 표시되는 문제가 수정되었습니다.
1. **[ACP2E-4838](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4838.md)**: 제한된 권한이 있는 관리자 사용자가 고객 그리드에서 고객을 삭제할 수 없는 문제를 해결했습니다.
1. **[ACP2E-4639](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4639.md)**: GraphQL 스키마에서 구매요청 목록 항목 유형의 철자가 잘못된 문제를 해결했습니다. 이전 `items` 필드 및 `RequistionListItems` 유형은 계속 사용할 수 있지만 더 이상 사용되지 않습니다.
1. **[AC-16530](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-16530.md)**: 장바구니에서 카탈로그 가격 규칙에 대해 예약된 업데이트를 일관되게 반영하지 않는 문제를 해결했습니다.
1. **[ACP2E-4977](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4977.md)**: 구성 가능한 제품에 대한 송장 및 대변 메모 총계에 고정 제품 세금(FPT)이 포함되지 않아 합계가 주문 총계보다 낮은 문제를 해결했습니다.
1. **[AC-12854](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-12854.md)**: 관리자에서 순서를 다시 정렬하면 다음 순서 번호를 할당하는 대신 `-1` 접미사가 있는 새 순서 번호가 만들어지는 문제가 해결되었습니다.
1. **[AC-11389](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-11389.md)**: 일부 반올림 시나리오에서 할인, 세금 및 주문 합계가 잘못 계산되는 문제를 해결했습니다.
1. **[ACP2E-5015](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5015.md)**: 필요한 카탈로그 데이터를 사용할 수 없을 때 관리자에 공유 카탈로그를 저장하면 할당된 제품 및 가격을 실수로 제거할 수 있는 문제를 해결했습니다.
1. **[ACP2E-4998](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4998.md)**: 페이로드의 한 SKU가 없는 경우 전체 요청에 대해 `POST /V1/products/tier-prices` REST API 요청이 실패하여 올바른 SKU가 업데이트되지 않는 문제를 해결했습니다.
1. **[AC-14940](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-14940.md)**: 관리자 계정의 [!UICONTROL Reset Password]을(를) 클릭해도 일부 스토어와 관련된 경우 암호 재설정 전자 메일이 전송되지 않는 문제가 해결되었습니다.
1. **[ACP2E-5101](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5101.md)**: 인덱서가 **[!UICONTROL Update on Schedule]**(으)로 설정된 경우 B2B 모듈을 설치하지 못하는 문제가 해결되었습니다.
1. **[ACP2E-5205](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5205.md)**: 범주 로드에 상당한 시간이 걸리거나 많은 범주 및 제품이 포함된 경우 시간 초과가 발생하는 문제를 해결합니다. 또한 각 범주 리프에 대한 제품 수가 올바르게 표시됩니다.
1. **[ACP2E-3211](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-3211.md)**: Storefront에서 동일한 제품을 장바구니에 추가하면 단일 항목으로 결합하는 대신 동일한 SKU에 대한 장바구니에서 개별 항목이 생성되는 문제를 해결합니다.
1. **[ACP2E-5223](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5223.md)**: **[!UICONTROL Catalog Permissions]** 인덱스에 고객 그룹에서 제외된 웹 사이트가 포함된 문제를 해결했습니다.

왼쪽의 메뉴를 사용하여 특정 패치 페이지로 이동합니다.
