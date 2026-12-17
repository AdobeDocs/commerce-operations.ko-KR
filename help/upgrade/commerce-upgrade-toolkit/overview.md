---
title: Commerce 업그레이드 툴킷 개요
description: Commerce 업그레이드 툴킷을 통해 개발자는 GitHub Copilot 또는 클라우드 코드를 사용하여 승인된 Adobe Commerce 업그레이드를 계획, 평가 및 실행할 수 있습니다.
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: ee6180bc29be3220f876ce72a1007833e2fa816f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 0%
---
# Commerce 업그레이드 툴킷

>[!NOTE]
>
>Commerce 업그레이드 툴킷은 현재 베타 버전으로 제공됩니다. 기능, 명령 및 동작은 일반 출시 전에 변경될 수 있습니다.

Commerce 업그레이드 툴킷은 클라우드 인프라(PaaS)에서 Adobe Commerce을 업그레이드하기 위한 AI 안내식, 개발자 승인 워크플로우를 제공합니다. GitHub Copilot 또는 클라우드 코드를 사용하여 호환성을 평가하고, 업그레이드 단계를 계획하며, 제안된 변경 사항을 검토하고, 배포 Runbook을 준비합니다.

Commerce 업그레이드 툴킷은 UCT([업그레이드 호환성 도구](../upgrade-compatibility-tool/overview.md))를 사용하여 프로젝트를 평가한 다음 업그레이드 계획 및 적용 과정을 안내합니다.

이 툴킷은 기존 로컬 또는 개발 Commerce 체크아웃 시 작동합니다. Adobe Commerce as a Cloud Service(SaaS)에 대한 확장 개발이 아닌 버전 업그레이드를 지원합니다.

>[!NOTE]
>
>업그레이드를 시작하기 전에 로컬 데이터베이스와 `app/etc/env.php` 파일을 백업하십시오. 프로덕션 액세스 또는 자격 증명이 없는 로컬 또는 개발 환경에서 툴킷을 사용합니다. AI가 생성한 계획, 보고서 및 성공적인 스캔은 호환성이나 프로덕션 준비 상태의 증명이 아닙니다. 실행 전에 환경, 업그레이드 계획 및 정확한 변경 사항을 검토하고 승인합니다.

## 이 가이드는 누구의 것인가요?

이 안내서는 클라우드 인프라에서 Adobe Commerce을 유지 관리하고 Composer, Commerce 명령줄 도구 및 해당 프로젝트의 개발 환경에 익숙한 개발자 및 통합자를 위한 것입니다.

## 툴킷이 제공하는 기능

| 기능 | 설명 |
| --- | --- |
| 호환성 평가 | `/upgrade-hop`의 첫 번째 단계입니다. 높은 복잡도, Medium 또는 낮은 복잡도 등급으로 코어, 서비스, PHP, 타사 확장 및 패치 호환성에 대한 읽기 전용 HTML 평가를 생성합니다. |
| 업그레이드 계획 | 평가를 순서가 지정된 종속성 인식 작업 목록과 업그레이드 로드맵으로 전환합니다. 계획은 아무 것도 승인하지 않습니다. |
| 홉 분석 | 대상에 대한 업그레이드 호환성 도구(UCT) 검색 결과를 수집하고 분류한 다음 위험 및 차단기가 포함된 사전 홉 보고서를 생성합니다. |
| 승인된 실행 | `/upgrade-hop-execute`을(를) 사용하여 승인된 변경 내용을 한 번에 하나씩 적용하고, 변경 내용을 확인하고, 결과를 기록합니다. |
| 배포 준비 | `/upgrade-hop-execute`의 마지막 단계입니다. 준비 상태를 확인하고 수동 배포 Runbook을 생성합니다. 툴킷이 배포되지 않습니다. |
| 상태 및 도움말 | `/upgrade-help`은(는) 업그레이드가 어디에 있는지, 정확한 다음 명령을 보여주고 방법 질문에 답변합니다. 읽기 전용입니다. |
| 서비스 요구 사항 업그레이드 | `/upgrade-hop --require mariadb=10.6`은(는) 서비스 요구 사항을 충족하는 가장 낮은 릴리스를 찾습니다. |
| 보안 게이트 | AI에서 생성한 코드 변경 사항이 적용되기 전에 스캔하며 중요한 변경 사항에 대해서는 입력된 사람 승인이 필요합니다. |

## 툴킷과 UCT의 관계

[업그레이드 호환성 도구](../upgrade-compatibility-tool/overview.md)(UCT)는 설치된 모듈 및 핵심 코드를 대상 Commerce 버전에 대해 분석합니다. Commerce 업그레이드 툴킷은 광범위한 평가, 분석 및 유효성 검사 워크플로우의 일부로 UCT 증거를 사용합니다. UCT를 대체하지는 않습니다.

Toolkit Setup은 UCT를 설치하지 않습니다. 평가를 실행할 때 UCT가 누락된 경우 에이전트는 프로젝트의 `var/commerce-upgrade/uct-standalone` 디렉터리에 독립 복사본을 설치할 수 있지만, 정확한 명령을 승인한 후에만 가능합니다.

전체 호환성 평가에는 작동 중인 UCT 실행 파일, 성공적인 필수 검사 및 캡처된 결과의 지원되는 표준화가 필요합니다. 계획 단계에서 생성한 작업 목록은 호환성 평가가 아닙니다. [알려진 제한 사항](limitations.md#compatibility-evidence)을 참조하십시오.

## 주요 용어 {#key-terms}

| 용어 | 정의 |
|---|---|
| 홉 | 현재 [!DNL Commerce] 버전에서 툴킷이 적용되는 다음 버전으로 업그레이드합니다. 홉에는 평가, 계획, 분석, 승인, 실행 및 검증이 포함됩니다. |
| 중간 버전 | 현재 버전과 대상 버전 사이의 버전입니다. 직접 업그레이드가 불가능한 경우 중간 버전을 확인할 수 있으며 툴킷이 먼저 한 홉을 완료합니다. |
| 검색 결과 | 도구 키트가 프로젝트를 평가하기 위해 읽는 [호환성 업그레이드 도구](../upgrade-compatibility-tool/overview.md)(UCT)의 출력입니다. |
| 격리된 결과 | 툴킷이 자동으로 분류할 수 없기 때문에 따로 보관되어 있다는 검색 결과가 나타납니다. 계속하기 전에 검토해야 합니다. |
| 청크 | 툴킷이 함께 검증하는 관련 작업 그룹입니다. `--chunk=N`을(를) 사용하여 특정 청크에서 다시 시작합니다. |
| 지연된 항목 | 배포 후 이후 홉 또는 로 연기하는 작업입니다. 배포하기 전에 모든 지연된 항목을 해결하거나 승인합니다. |
| Runbook 배포 | 업그레이드된 프로젝트를 배포하기 위해 팀이 따라야 하는 단계별 안내서입니다. Toolkit은 Runbook을 만들지만 프로젝트를 배포하지 않습니다. |

## 시작하기

1. 필수 구성 요소를 검토하고 호스트 터미널(macOS, Linux 또는 WSL)이나 Linux 개발 컨테이너 내에서 [도구 키트를 설치](installation.md)합니다.
1. GitHub Copilot 또는 클라우드 코드에서 동일한 Commerce 체크아웃을 엽니다.
1. 에이전트 채팅에서 `/upgrade-hop`을(를) 실행합니다. 첫 번째 실행은 읽기 전용 호환성 평가로 시작합니다. 각 다음 단계(계획, 분석)에 대해 다시 실행합니다.
1. 승인된 변경 내용을 적용하려면 `/upgrade-hop-execute`을(를) 실행하기 전에 결과를 검토하십시오.

명령, 예제, 자연어 프롬프트 및 워크플로우 다이어그램은 [사용 및 업그레이드 워크플로우](usage.md)를 참조하십시오.

실시간 검색이 아직 승인되지 않았거나 사용할 수 없는 경우 `/upgrade-hop`은(는) 알려진 비비밀 입력에서 대화에 임시 로드맵을 제공할 수 있습니다. 필수 승인 없이 프로젝트 명령을 실행하거나 프로젝트 상태를 작성하지 않습니다. 임시 로드맵은 업그레이드를 실행할 수 있는 권한이 아닙니다. [실시간 검색을 사용하지 않고 계획](usage.md#planning-without-live-discovery)을 참조하세요.

## 이 섹션의 안내서

| 안내서 | 설명 |
| --- | --- |
| [설치 및 설정](installation.md) | 개발 환경 요구 사항, CLI 설치, 에이전트 설정, 확인 및 업데이트. |
| [사용 및 업그레이드 워크플로](usage.md) | 평가, 계획, 홉 분석, 승인된 실행, 자연어 프롬프트, 승인, 보고서 및 배포 준비 |
| [문제 해결](troubleshooting.md) | 설치, 환경, UCT 증거 및 업데이트 중단 복구 |
| [알려진 제한 사항 및 고려 사항](limitations.md) | 플랫폼 경계, 불완전한 평가, 승인, 데이터 처리 및 사람 제어 작업. |

## 리소스 및 피드백

- [Commerce 업그레이드 툴킷 저장소](https://github.com/adobe/commerce-upgrade-toolkit)
- [Commerce 업그레이드 프로세스 개요](../overview.md)
- [Runbook 업그레이드](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Toolkit 설정 안내서](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [툴킷 문제 보고](https://github.com/adobe/commerce-upgrade-toolkit/issues)

공개 문제에 고객 코드, 자격 증명, 개인 데이터 또는 기밀 자료를 포함하지 마십시오. [Adobe의 보안 보고 채널](https://helpx.adobe.com/kr/security/alertus.html)을 통해 의심되는 취약성을 보고합니다.
