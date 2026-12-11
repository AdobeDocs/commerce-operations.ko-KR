---
title: 설치 및 사용
description: 품질 패치 도구 를 사용하여 Adobe Commerce의 품질 패치를 검토, 적용, 되돌리기 및 관리하는 방법을 알아봅니다.
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# 설치 및 사용

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches)&#x200B;(QPT)는 Adobe 및 Magento Open Source 커뮤니티에서 개발한 품질 수정 사항의 선별된 컬렉션을 제공합니다. QPT를 사용하여 Adobe Commerce 또는 Magento Open Source 설치에 대한 패치를 검토, 적용, 되돌리기 및 관리할 수 있습니다.

QPT는 예약된 제품 릴리스 외부에서 판매자 기반 전체에 광범위한 영향을 미치도록 선택된 집중 수정 사항 세트를 배포하여 일반적인 Adobe Commerce 릴리스 주기를 보완합니다. QPT를 통해 개별 버그 수정을 사용할 수 없을 수도 있으며 패치 가용성은 Adobe Commerce 버전에 따라 다릅니다. 패치를 사용할 수 없는 경우, 해당 문제가 지원되지 않는다는 의미는 아닙니다.

QPT는 지속적인 유지 관리가 아닌 타깃팅된 문제 해결을 위한 것입니다. 장기적인 품질 수정 전략을 수행하려면 지원되는 최신 버전의 Adobe Commerce으로 업그레이드하십시오. QPT 패치는 품질 문제를 해결하며 필수 보안 업데이트를 대체하지 않습니다. 패치를 적용하기 전에 해당 보안 패치 릴리스로 설치를 최신 상태로 유지하고 [Adobe Commerce 보안 패치 정책](/help/release/security-patching-policy.md)을 따르십시오.

QPT는 Adobe Commerce 업그레이드, 보안 업데이트 절차 또는 사용자 정의 개발을 대체하지 않습니다.

[기술 비디오](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=ko)를 시청하여 품질 패치 도구 사용 방법을 알아보십시오.

>[!INFO]
>
>Adobe Commerce 프로젝트에 패치를 적용하는 방법에 대한 지침은 [개별 패치 적용](#apply-individual-patches)을 참조하십시오.
>릴리스된 패치 및 지원되는 Adobe Commerce 버전을 보려면 [[!DNL Quality Patches Tool]: 패치 검색](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=ko)을 참조하십시오.

>[!WARNING]
>
>많은 수의 패치를 적용하면 코드 베이스의 복잡성이 증가하고 향후 업그레이드가 더 어려워질 수 있습니다. 가능한 경우 여러 개별 패치에 의존하는 대신 지원되는 Adobe Commerce 릴리스로 업그레이드하십시오.

## 설치

클라우드 인프라의 Adobe Commerce의 경우 `magento/quality-patches` 패키지가 ECE-Tools 패키지에 포함되어 있습니다. 온-프레미스 배포 및 Magento Open Source의 경우 패키지를 프로젝트에 추가합니다.

온-프레미스 배포 또는 Magento Open Source 프로젝트에 패키지를 설치하기 전에 [[!DNL Git]](https://github.com/git-guides/install-git) 또는 [패치](https://man7.org/linux/man-pages/man1/patch.1.html)를 설치하십시오. 그런 다음 `magento/quality-patches` 작성기 패키지를 `composer.json`에 추가합니다.

```shell
composer require magento/quality-patches
```

## 개별 패치 보기

Adobe Commerce 버전에 사용할 수 있는 패치를 보려면 다음과 같이 하십시오.

```shell
./vendor/bin/magento-patches status
```

출력 예:

| Id | 제목 | 유형 | 상태 | 세부 사항 |
|--- |--- |--- |--- |--- |
| 매그클라우드 | 배포 중 FPC를 사용할 수 없습니다. | 선택 사항 | 적용되지 않음 | 영향을 받는 구성 요소:<br> - magento/module-page-cache |
| MCLOUD-5650 | 파일에서 읽은 후 배포 구성 보류 | 선택 사항 | 적용되지 않음 | 영향을 받는 구성 요소:<br> - magento/framework |
| MCLOUD-5684 | 페이지 매김이 작동하지 않음 - product_list_limit=all | 선택 사항 | 적용되지 않음 | 영향을 받는 구성 요소: - magento/module-elasticsearch |
| MCLOUD-5837 | 로드 밸런서 문제 해결 | 더 이상 사용되지 않음 | 적용됨 | 권장 교체: MC-1 <br> 영향을 받는 구성 요소: - magento/framework |
| BUNDLE-2554 | 결제 정보 버그 설정 | 선택 사항 | 적용되지 않음 | 영향을 받는 구성 요소: <br>- amzn/amazon-pay-module |
| - | 문제 1 수정 | 선택 사항 | 적용됨 | 영향을 받는 구성 요소: <br> - magento/module-cms |
| - | 문제 2 수정 | 선택 사항 | 적용되지 않음 | 영향을 받는 구성 요소: <br> - magento/module-cms |
| - | 문제 3 수정 | 선택 사항 | 적용되지 않음 | 필수 패치:<br> - MC-2 <br>영향을 받는 구성 요소: <br>- magento/module-cms |
| MC-3-V2 | 문제 3에 대한 수정 사항이 업데이트되어 MC-3 패치를 대체합니다. | 선택 사항 | 해당 사항 없음 | 영향을 받는 구성 요소: <br>- magento/module-cms |

Adobe Commerce 2.3.5.

사용 가능한 패치는 다음 방법으로 결정됩니다.
- 설치된 Adobe Commerce 버전.
- 설치된 QPT 버전입니다.
- 패치 호환성 요구 사항.

### 패치 유형

| 유형 | 설명 |
|--- |--- |
| 선택 사항 | [!DNL Quality Patches Tool] 및 [Commerce on Cloud Infrastructure Guide > 패치 적용](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=ko) 패키지의 모든 패치는 Adobe Commerce 설치에 선택 사항입니다. |
| 더 이상 사용되지 않음 | 더 이상 사용하지 않는 것이 좋으며 일반적으로 대체 패치로 대체되었습니다. 패치를 적용한 경우에는 되돌리는 것이 좋습니다. 패치가 복구되면 상태 테이블에서 제거됩니다. |

### 패치 상태

| 상태 | 설명 |
|--- |--- |
| 적용됨 | 패치가 적용되었습니다. |
| 적용되지 않음 | 패치가 적용되지 않았습니다. |
| 해당 사항 없음 | 충돌로 인해 패치 상태를 확인할 수 없습니다. |

### 패치 세부 정보

| 세부 사항 | 설명 |
|--- |--- |
| 영향을 받는 구성 요소 | 문제의 영향을 받는 Adobe Commerce 모듈입니다. |
| 필수 패치 | 선택한 패치를 적용하기 전에 적용해야 하는 패치가 올바르게 작동합니다. |
| 권장 교체 | 더 이상 사용되지 않는 패치의 권장 대체 패치입니다. |

## 개별 패치 적용 {#apply-individual-patches}

>[!WARNING]
>
>프로덕션에 배포하기 전에 개발 또는 스테이징 환경에서 패치를 테스트하십시오. 패치를 적용하기 전에 백업을 만듭니다. [파일 시스템, 미디어 및 데이터베이스 백업 및 롤백](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=ko)을 참조하십시오.

패치를 적용하기 전에 패치 설명을 검토하여 문제가 환경에 영향을 미치는지 확인합니다.

단일 패치를 적용하려면 다음 명령을 실행합니다. 여기서 `ACP2E-XXXX`은(는) 상태 표에 지정된 패치 ID입니다.

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

패치 ID를 공백으로 구분하여 여러 패치를 적용할 수도 있습니다.

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

패치를 적용한 후 변경 내용을 확인하기 전에 캐시를 정리합니다.

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>새 Adobe Commerce 버전으로 업그레이드한 후 해당 버전에 포함되지 않은 패치를 모두 다시 적용합니다. [업그레이드 후 패치 다시 적용](#re-apply-patches-after-an-upgrade)을 참조하십시오. 업그레이드하기 전에 Adobe에서는 프로젝트에 적용된 패치의 레코드를 유지 관리하는 것이 좋습니다. 이 기록을 통해 업그레이드 후 다시 적용해야 하는 패치를 식별할 수 있습니다.

## 개별 패치 되돌리기

>[!WARNING]
>
>프로덕션에 배포하기 전에 개발 또는 스테이징 환경에서 패치 전환을 테스트하십시오. 패치를 되돌리기 전에 백업을 만듭니다. [파일 시스템, 미디어 및 데이터베이스 백업 및 롤백](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=ko)을 참조하십시오.

단일 패치를 되돌리려면 다음 명령을 실행합니다. 여기서 `ACP2E-XXXX`은(는) 상태 표에 지정된 패치 ID입니다.

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

여러 패치를 되돌리려면 다음을 수행합니다.

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

적용된 모든 패치를 되돌리려면 다음을 수행합니다.

```shell
./vendor/bin/magento-patches revert --all
```

패치를 되돌린 후 변경 사항을 확인하기 전에 캐시를 정리합니다.

```shell
./bin/magento cache:clean
```

## QPT 업데이트

Adobe은 정기적으로 새로운 개별 패치를 릴리스합니다. 새로 릴리스된 패치에 액세스하려면 [!DNL Quality Patches Tool]을(를) 최신 버전으로 업데이트하십시오.

```shell
composer update magento/quality-patches
```

새로 사용 가능한 패치를 보려면 다음을 실행합니다.

>[!TIP]
>
>최신 릴리스에 추가된 패치는 표 하단에 표시됩니다.

```shell
./vendor/bin/magento-patches status
```

## 업그레이드 후 패치 재적용 {#re-apply-patches-after-an-upgrade}

Adobe Commerce을 업그레이드한 후 업그레이드된 버전에 포함되지 않은 패치를 모두 다시 적용합니다.

1. [!DNL Quality Patches Tool] 업데이트:

   ```shell
   composer update magento/quality-patches
   ```

1. 업그레이드 전에 유지 관리한 이전에 적용된 패치의 기록을 검토합니다. [개별 패치 적용](#apply-individual-patches)에서 권장 사항을 참조하십시오.

1. 여전히 필요한 패치를 적용합니다.

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   패치를 개별적으로 적용하면 유효성 검사와 문제 해결을 더 쉽게 할 수 있습니다.

1. 캐시를 정리합니다.

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >`status` 명령을 실행하면 새 버전에 포함된 패치가 사용 가능한 패치 테이블에 더 이상 표시되지 않습니다.

## 로깅

[!DNL Quality Patches Tool]이(가) `<Commerce_root>/var/log/patch.log` 파일에 모든 작업을 기록합니다.
