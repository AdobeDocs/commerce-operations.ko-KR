---
title: '개요: [!DNL Quality Patches Tool] (QPT) v1.1.87'
description: 이 하위 섹션에서는 [!DNL Quality Patches Tool] (QPT) v1.1.87에서 사용할 수 있는 패치로 해결된 문제에 대한 자세한 설명을 제공합니다.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: fd25b52e440ac2588bf5e7fb56d8bc9f3e236af4
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# 개요: [!DNL Quality Patches Tool]&#x200B;(QPT) v1.1.87

이 하위 섹션에서는 [!DNL Quality Patches Tool]&#x200B;(QPT) v1.1.87에서 사용할 수 있는 패치로 해결된 문제에 대한 자세한 설명을 제공합니다.

QPT v1.1.87에는 다음 패치가 포함됩니다.

1. **[AC-17867](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-17867.md)**: Adobe Commerce 2.4.9로 업그레이드한 후 레거시 [!DNL Redis], [!DNL Valkey], 파일 및 L1/L2 캐시 구성이 작동하지 않는 문제를 해결했습니다.
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)**: 고급 보고를 위해 대용량 데이터 세트를 내보내지 못하는 문제를 해결했습니다.
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)**: 구성이 변경되지 않았는데도 배포 중에 [!DNL Customer Grid] 인덱서가 무효화되어 불필요한 전체 색인 재지정이 트리거되는 문제를 해결했습니다.
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)**: 상태가 **[!UICONTROL Global]** 범위에 구성되어 있고 변경되지 않았더라도 특정 스토어 보기에 대한 제품을 권한이 제한된 관리 사용자로 저장하면 제품을 사용하지 않도록 설정할 수 있는 문제를 해결했습니다.
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**: 특히 큰 제품 카탈로그 또는 많은 공유 카탈로그 할당이 있는 스토어에서 공유 카탈로그를 사용하는 고객의 장바구니에 제품 추가가 느려지는 문제를 해결했습니다.
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)**: 데이터베이스 교착 상태 또는 *트리거가 이미 있음* 오류로 인해 동일한 데이터베이스 테이블에 대한 구독에 대한 동시 업데이트가 실패할 수 있는 문제를 해결했습니다.
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**: 세율을 만들거나 편집할 때 PHP 8.5 사용 중단 오류가 표시되는 문제를 수정합니다.
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**: API를 통한 부분 고객 계정 업데이트가 고객 특성을 기본값으로 재설정하는 문제를 해결했습니다. 해당 특성이 요청에 포함되지 않은 경우에도 마찬가지입니다.
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**: 업데이트에서 계정 필드만 변경하는 경우에도 고객의 저장된 주소 수가 증가하여 `updateCustomerV2` GraphQL 돌연변이가 응답하는 데 시간이 더 오래 걸리는 문제를 해결했습니다.
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**: 고객 세그먼트와 일치하는 게스트 방문자로 인해 불필요한 **[!UICONTROL Full Page Cache]** 단편화가 발생하는 문제를 해결했습니다.
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**: 변수가 있는 전자 메일 템플릿을 미리 보면 오류가 발생하는 문제를 해결했습니다.
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)**: URL 키 변경 후 오래된 저장소 보기 URL 경로, URL 키를 **[!UICONTROL Use Default Value]**(으)로 재설정할 때 잘못된 URL 경로 업데이트, 많은 URL 재쓰기가 있는 저장소에서 범주를 이동할 때 오류, 이동된 범주 및 해당 하위 범주에 대한 URL 경로 재계산 누락 등 범주 URL 관리와 관련된 문제가 수정되었습니다.
1. **[ACP2E-5326](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5326.md)**: 하위 범주에 자체 URL 키 재정의가 없는 한 상위 범주의 **[!UICONTROL URL Key]**&#x200B;을(를) 저장소 보기의 기본값으로 되돌리면 모든 저장소 보기에 사용되는 값과 일치하는 경우에도 하위 범주 URL 경로가 재정의되는 문제를 해결합니다.
1. **[ACP2E-5411](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5411.md)**: 회사에 할당되지 않은 고객의 계정 정보를 저장하면 B2B 웹 사이트에서 고객의 활성 액세스 토큰이 예기치 않게 취소되는 문제가 해결되었습니다.
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)**: **[!UICONTROL Display Product Prices in Catalog]** 및 **[!UICONTROL Display Shipping Amount]**&#x200B;이(가) 모두 **[!UICONTROL Including Tax]**(으)로 설정되어 있을 때 GraphQL 제품 가격이 세금 없이 반환되는 문제를 해결했습니다.
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)**: 범주 권한이 동시에 처리되는 동안 공유 카탈로그를 업데이트하면 잠금 대기 시간 초과가 발생할 수 있는 문제를 해결했습니다.
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**: 동시 주문 처리 중에 **[!UICONTROL Manage Stock]**&#x200B;이(가) 비활성화될 때 고객이 제품 체크아웃을 완료할 수 없는 문제를 해결합니다.
1. **[ACP2E-5496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5496.md)**: 체크아웃 시 협상 가능한 견적에 대해 **[!UICONTROL Order Summary]**&#x200B;에서 협상된 $0.00 배송 금액 대신 원래 배송 비율이 표시되는 문제를 해결합니다.
1. **[ACP2E-5498](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5498.md)**: **[!UICONTROL Show Telephone]**&#x200B;이(가) *선택 사항*(으)로 설정되어 있더라도 전화 번호를 생략하면 GraphQL에서 장바구니에 청구 또는 배송 주소 설정 요청이 거부되는 문제를 해결했습니다.
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**: 필요한 변경 로그 테이블이 누락되었다는 오류와 함께 인덱서를 **[!UICONTROL Update on Save]**&#x200B;에서 **[!UICONTROL Update by Schedule]**(으)로 전환하지 못하는 문제를 해결했습니다.
1. **[ACP2E-5522](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5522.md)**: `X-Adobe-Company` 헤더가 요청에 포함된 경우 `updateCustomerV2` GraphQL 돌연변이가 기본이 아닌 웹 사이트에서 고객에 대한 고객 사용자 지정 특성 값을 저장하지 않는 문제를 해결합니다.
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)**: 고객 세그먼트가 많은 스토어와 고객 세그먼트를 기반으로 한 장바구니 가격 규칙 할인이 느리게 반응하는 GraphQL 장바구니 작업이 발생하는 문제를 해결했습니다. 또한 자격 있는 제품을 장바구니에 추가하거나 장바구니에서 제거할 때 업데이트되지 않습니다.
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)**: `persistent_clear_expired` cron 작업이 실행될 때 만료된 영구 따옴표가 지워지지 않는 문제를 해결했습니다.
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)**: 스토어 보기에 대해 제품 특성이 명시적으로 비어 있는 경우 카탈로그 가격 규칙이 제품 가격을 0으로 줄이는 문제를 해결했습니다.
1. **[ACP2E-5550](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5550.md)**: 규칙의 우선 순위가 같을 때 구성 가능한 제품 변형이 일치하는 모든 카탈로그 가격 규칙 할인을 받지 못하는 문제를 해결했습니다.
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)**: 주문 배치 중에 오류가 발생할 때 일부 인벤토리 예약이 지워지지 않는 문제를 해결합니다.
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)**: 현재 웹 사이트에 할당되지 않은 제품을 장바구니에 추가하고 구매할 수 있는 문제를 해결했습니다.

왼쪽의 메뉴를 사용하여 특정 패치 페이지로 이동합니다.
