---
title: Commerce 업그레이드 툴킷 사용
description: Commerce 업그레이드 툴킷을 사용하여 호환성을 평가하고, 업그레이드 홉을 계획 및 분석하고, 승인된 변경 사항을 실행하고, 배포 Runbook을 준비합니다.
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
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '2134'
ht-degree: 0%
---
# 사용 및 업그레이드 워크플로우

설치를 완료한 후 코딩 에이전트에서 Commerce 프로젝트 루트를 엽니다. `composer.json` 및 `bin/magento`을(를) 포함하는 디렉터리입니다. 터미널이 아닌 에이전트 채팅에서 슬래시 명령을 실행합니다. 현재 에이전트 세션은 워크플로를 조정하므로 사용자 지정 에이전트를 선택할 필요가 없습니다.

툴킷은 다음 세 가지 명령을 제공합니다.

- `/upgrade-hop`은(는) 읽기 전용 단계(평가, 계획 및 분석)를 실행합니다.
- `/upgrade-hop-execute`이(가) 승인된 변경 내용을 적용하고 배포를 준비합니다.
- `/upgrade-help`개의 보고서가 있는 곳에 있습니다.

홉은 한 Commerce 버전에서 다음 버전으로 업그레이드하는 것입니다.

`/upgrade-hop`(으)로 시작합니다. 명령을 검토 없이 실행할 스크립트로 취급하지 않고 각 홉을 별도로 검토하고 승인합니다.

## 명령 참조

`<version>`을(를) 검토한 대상 릴리스로 바꾸십시오. 꺾쇠 괄호 또는 자리 표시자를 문자 그대로 입력하지 마십시오. 대괄호는 선택적 인수를 표시합니다.

| 명령 | 목적 |
| --- | --- |
| `/upgrade-hop [version] [--require component=minimum]` | 실행당 하나의 읽기 전용 단계를 실행합니다. **평가**, **계획**, **분석**. 베어 런(bare run)은 다음 단계를 시작하고 중지합니다. 사용 중인 에디션 및 타겟을 요청하거나 버전을 권장합니다. 서비스 요구 사항을 충족하는 가장 낮은 릴리스를 찾으려면 `--require mariadb=10.6`을(를) 사용하십시오. |
| `/upgrade-hop-execute [version]` | 유효성 검사 및 안전 게이트와 함께 한 홉에 대해 별도로 승인된 변경 사항을 적용합니다. `--task=ID`을(를) 사용하여 작업을 선택하거나 `--chunk=N`을(를) 사용하여 청크로 다시 시작하십시오. 모든 홉이 완료되면 해당 **배포** 단계에서 준비 상태 검사와 수동 Runbook을 생성합니다. 배포되지 않습니다. |
| `/upgrade-help [topic]` | 읽기 전용 안내서입니다. 업그레이드의 현재 위치, 정확한 다음 명령을 보여 주고 `/upgrade-help approvals` 또는 `/upgrade-help uct`과(와) 같은 방법 질문에 답변합니다. |

맨 `/upgrade-hop`은(는) 한 단계를 다음 단계로 롤링하지 않으며 `/upgrade-hop-execute`은(는) 확인 없이 코드 변경을 시작하지 않습니다. 실행할 항목을 모를 경우 `/upgrade-help`을(를) 사용합니다.

## 업그레이드 워크플로우

![평가, 계획, 분석, 승인, 실행 및 배포 단계를 보여 주는 업그레이드 워크플로 다이어그램입니다.](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **평가.** `/upgrade-hop` 실행. 로컬 또는 개발 프로젝트 및 환경, 버전 및 대상 버전을 확인합니다.

   이 툴킷은 각 영역 **높음**, **Medium** 또는 **낮음** 복잡성의 등급을 지정하는 읽기 전용 HTML 호환성 평가를 생성합니다.

1. **계획.** `/upgrade-hop` 다시 실행

   이 툴킷은 평가를 순서가 지정된 작업 목록으로 전환하고 업그레이드 상태를 기록합니다. Planning은 응용 프로그램 코드 또는 종속성에 대한 변경 사항을 승인하지 않습니다.

1. **분석.** `/upgrade-hop` 다시 실행

   이 툴킷은 [UCT(Upgrade Compatibility Tool)](../upgrade-compatibility-tool/overview.md) 결과를 수집하고 사전 홉 보고서를 생성합니다. 증거가 여전히 일치할 때 평가 스캔을 재사용합니다.

1. 사전 홉 보고서를 **검토 및 승인**&#x200B;하고 모든 차단기를 해결합니다.

   그런 다음 툴킷이 수행할 각 변경 사항을 승인합니다. 차단제에는 검사 결과 누락, 툴킷이 검토를 위해 따로 놓은 격리된 소견 등이 포함됩니다. 도움이 필요하면 [Commerce 업그레이드 도구 키트 문제 해결](troubleshooting.md)을 참조하세요. 보고서 또는 작업 목록에서 변경을 승인하지 않습니다.

1. **실행 및 유효성 검사** `/upgrade-hop-execute` 실행. 현재 백업이 있는지 확인하고 툴킷이 작업을 수행하기 전에 각 변경 사항을 승인합니다.

   각 작업 후에 Toolkit에서 홉이 완료되었다고 보고할 때까지 `/upgrade-hop-execute`을(를) 다시 실행하십시오. 툴킷은 호출당 실행 가능한 작업을 종속성 순서로 실행하고 각 작업 그룹과 완료된 홉의 유효성을 검사합니다.

1. 필요한 경우 **반복**

   툴킷이 대상 버전으로 직접 업그레이드할 수 없는 경우에는 중간 버전을 사용하는 것이 좋습니다. 중간 버전을 확인한 다음 실행 을 통해 평가 를 완료하고 해당 홉에 대한 유효성 검사 단계를 수행합니다. 홉이 완료되면 `/upgrade-hop`을(를) 다시 실행하십시오. 이 툴킷은 평가 단계에서 새로운 홉을 시작하고 원래 대상 버전을 목표로 합니다. 툴킷이 프로젝트가 대상 버전에 있음을 보고할 때까지 이 작업을 반복합니다. 그런 다음 계속 배포합니다.

1. **배포.** 계획된 모든 홉을 완료하고 모든 지연된 항목을 확인하거나 승인하면 `/upgrade-hop-execute`을(를) 실행합니다.

   이 툴킷은 배포 준비 상태를 확인하고 배포 Runbook을 만듭니다. 프로젝트를 배포하지 않습니다. 배포를 승인하고 수행합니다.

>[!NOTE]
>
>각 홉 전에 로컬 데이터베이스와 암호화 키를 포함한 `app/etc/env.php` 파일을 백업하십시오. 백업을 공용 보고서 및 소스 제어 외부에 보관합니다. 프로덕션 배포, 인프라 변경 및 암호화 키 운영은 사용자가 제어합니다.

## 평가 범위

평가 단계는 읽기 전용입니다. 다음 사항을 평가합니다.

- **Adobe Commerce 코어 및 플랫폼** - 설치된 버전을 프로젝트의 잠금 파일에서 읽습니다. 툴킷은 타겟을 추천하지만, 사용자 없이는 타겟을 선택하지 않습니다.
- **서비스 및 PHP**—대상 릴리스의 필수 서비스 버전 및 PHP 버전입니다.
- **타사 확장 기능**—각 확장 기능은 대상 PHP 플랫폼에 대해 Composer로 확인됩니다. 보고서에 **작성기 해상도, Adobe Commerce(UCT) 호환성 및 PHP(PHPStan) 호환성의 세 열이 표시됩니다**
- **패치 및 사용자 지정**—패치가 Throwway 대상 버전 트리에 대해 검사됩니다.

평가는 `--ignore-current-version-compatibility-issues`을(를) 사용하여 UCT 검사를 한 번 실행합니다. 설치된 UCT가 해당 옵션을 지원하지 않는 경우 툴킷이 대신 기준선 및 대상 스캔 쌍을 실행합니다.

일부 평가 단계는 정확한 명령의 승인을 위해 `var/commerce-upgrade/` 디렉터리에만 쓰고 중지합니다. [승인을 참조하십시오](#approvals-you-may-be-asked-for).

## 예: 평가, 계획, 분석 및 실행

에이전트 채팅에서 다음으로 시작합니다.

```text
/upgrade-hop
```

에디션 및 타겟팅에 대한 프롬프트에 응답하고 평가 보고서를 검토합니다. 대상으로 `2.4.9`을(를) 선택한다고 가정합니다. `/upgrade-hop`을(를) 다시 실행하여 작업 목록을 작성하고 한 번 더 실행하여 분석하십시오.

```text
/upgrade-hop 2.4.9
```

이 버전은 모든 프로젝트에 대한 권장 사항이 아닌 설명 버전입니다. 실제 현재 버전, 환경, 종속성 및 검토된 평가에서 지원하는 버전을 선택합니다.

사전 홉 보고서를 검토하고 차단기를 해결한 후 다음 명령을 실행합니다. 메시지가 표시되면 툴킷이 적용하기 전에 각 변경 사항을 검토하고 승인합니다.

```text
/upgrade-hop-execute 2.4.9
```

이 버전은 나중에 실행할 때 선택 사항입니다. 유효성 검사가 실패하면 홉을 완료하지 않은 상태로 유지하고, 오류를 해결한 다음 실행 게이트를 통해 다시 시작하십시오. 앞으로 건너뛰지 마십시오.

## 자연어 프롬프트 사용

에이전트 채팅에서 원하는 사항을 설명하여 전체 업그레이드를 유도할 수 있습니다. GitHub Copilot은 일반 언어에서 일치하는 스킬을 선택합니다. 클로드 코드에서 슬래시 명령은 가장 안정적인 트리거입니다. 일반 언어 요청으로 워크플로가 시작되지 않는 경우 사용하십시오.

모든 승인 게이트는 여전히 적용됩니다. 일반 언어 요청이 승인으로 **되지 않음**. 백업, 정확한 변경 사항, 키 순환 및 프로덕션 배포는 사람이 직접 확인한 단계로 유지됩니다. 자격 증명, 키 또는 토큰을 프롬프트에 포함하지 마십시오.

첫 번째 메시지에 에이전트의 전체 상황을 알려주십시오. 포함된 모든 답변은 상담원이 멈춰 서서 질문할 필요가 없는 질문입니다.

```text
Assess upgrading this project to Adobe Commerce 2.4.9.
It is Adobe Commerce on cloud infrastructure, a local development checkout with no production access.
Read source only through the toolkit's controlled reader and never open auth.json, .env files,
env.php, or keys. If something cannot be read that way, mark it not assessed and keep going.
Run UCT in the project container if it is available. If it is missing, tell me the exact install
step and I will approve it.
```

대상을 잘 모를 경우 다음 권장 사항을 요청하십시오. &quot;업그레이드하고 싶지만 어떤 버전이 있는지 알 수 없습니다. 추천 한 명.&quot;

### 일반 언어로 된 여정

단계를 순서대로 따릅니다. 각 프롬프트는 예입니다. 고유한 단어를 사용하고 `2.4.9`을(를) 대상 버전으로 바꾸십시오.

| 단계 | 예제 프롬프트 | 툴킷의 기능 | 작업 |
| --- | --- | --- | --- |
| 평가 | `Assess upgrading to 2.4.9.` | `/upgrade-hop`은(는) 호환성, 서비스, 타사 모듈 및 패치에 대한 읽기 전용 HTML 평가를 만듭니다. | 에이전트가 요청하는 경우 버전 및 대상 버전을 확인합니다. |
| 플랜 | `The assessment looks right. Build the task list.` | `/upgrade-hop`이(가) 평가에서 순서가 지정된 작업 목록을 만듭니다. 아무 권한도 없습니다. | 목록을 검토합니다. |
| 분석 | `Continue with the upgrade.` | `/upgrade-hop`이(가) UCT 분석을 실행한 다음 중지합니다. | 결과를 검토하십시오. |
| 실행 | `The analysis looks good. Start the next task.` | `/upgrade-hop-execute`이(가) 실행 전 검사를 실행한 다음 한 번에 한 작업씩 실행합니다. | 백업을 확인하고 각 변경 사항을 승인합니다. |
| 다시 시작 | `Continue with the next task.` | `/upgrade-hop-execute`이(가) 실행 가능한 다음 작업을 실행합니다. | 정확한 변경 사항을 각각 승인합니다. |
| 배포 | `Everything is fixed. Prepare the deployment runbook.` | `/upgrade-hop-execute`이(가) 준비 검사를 실행하고 runbook을 씁니다. 아무것도 배포하지 않습니다. | Runbook을 직접 실행하십시오. |

언제든지 아무 것도 변경하지 않고 상태 또는 답변을 요청할 수 있습니다.

| 예제 프롬프트 | 다음 단계 |
| --- | --- |
| `Where do things stand, and what should I do next?` | `/upgrade-help`에 읽기 전용 상태와 정확한 다음 단계가 표시됩니다. |
| `Which third-party modules and patches will cause problems?` | 평가 보고서에서 상담원이 응답합니다. 아무 것도 실행되지 않습니다. |

### 기타 문의 사항

| 예제 프롬프트 | 시작 내용 |
| --- | --- |
| `Upgrade straight to 2.4.9. Tell me if that is not possible.` | 직접 경로. 에이전트는 경로가 차단되거나 대상이 게시되지 않은 경우에만 증거와 함께 한 번 묻습니다. |
| `Our MariaDB is too old. What is the smallest upgrade that gets us to 10.6 or later?` | `/upgrade-hop --require mariadb=10.6` |
| `How do I approve a sensitive change?` | `/upgrade-help approvals` |
| `How do I set up UCT?` | `/upgrade-help uct` |

### 에이전트가 질문을 위해 중지하는 경우

결정만 있는 답장을 주세요. 예를 들어 에이전트가 소스 파일을 읽을 수 있는 방법을 묻는 경우:

```text
Use the controlled reader for reviewed source paths, no secrets. Mark anything unreadable as not
assessed and continue.
```

프로젝트가 로컬 인스턴스임을 명시하면 에이전트에게 프로덕션 액세스 권한은 없지만 확인된 읽기 제외를 대체하지는 않으므로 툴킷이 여전히 요청할 수 있습니다. 완료할 수 없는 단계가 보고서에 **평가되지 않음**, **알 수 없음** 또는 **차단됨**(으)로 표시됩니다. 전달된 것으로 보고되지 않습니다.

## 승인을 요청할 수 있음

툴킷은 민감한 단계 전에 승인을 위해 중지됩니다. 정확한 명령을 승인하거나 매번 변경합니다.

| 중지 | 이유 | 거절하시면 |
| --- | --- | --- |
| 반복 실행 알림 | 실행에 대한 로컬 또는 개발 인스턴스, 버전 쌍 및 루틴 명령을 식별합니다. 응답이 필요하지 않습니다. | 해당 사항 없음. 툴킷이 프로덕션 신호를 감지하면 중지됩니다. 별도의 승인이 필요한 작업은 승인될 때까지 차단된 상태로 유지됩니다. |
| UCT 설치(누락된 경우에만) | `var/commerce-upgrade/uct-standalone`에 독립 실행형 복사본을 설치합니다. 이후에 에이전트가 설치를 확인합니다. | 일시 중지하거나 **평가되지 않음**(으)로 표시된 UCT로 완료되지 않은 상태로 계속합니다. |
| 패치 드라이-런 트리 | Throwway target-version 트리를 작성하는 두 개의 Composer 명령을 실행합니다. | 패치 행은 **평가되지 않음** 상태로 유지됩니다. |
| 타사 해결 방법 | 대상 PHP 플랫폼에 대해 Composer 확인을 실행합니다. | 타사 작성기 열은 **평가되지 않음** 상태로 유지됩니다. |
| PHP 호환성 도구 | `var/commerce-upgrade/tools/phpstan/`에만 PHPStan을 설치합니다. 프로젝트 작성기 파일이 변경되지 않았습니다. | PHP 호환성은 **평가되지 않음** 상태로 유지됩니다. |
| 정확한 변경 사항 | 제안된 각 변경 사항은 개별적으로 승인됩니다. | 변경 사항이 적용되지 않습니다. |
| 중요한 변경 사항 | 보안 구분 코드에는 형식화된 승인이 필요합니다. 다음 단락을 참조하십시오. | 변경이 차단되었습니다. |

첫 실행 전에 UCT를 한 번 설치하고 이후 실행 시 이 중지가 사라집니다.

중요한 변경 내용을 보려면 프롬프트에 표시된 대로 자신의 터미널에서 승인 명령을 실행하고 `APPROVE` 전체 구문과 12자 코드를 입력합니다(예: `APPROVE 3fa9c0b17d2e`). `APPROVE`만 입력해도 거부됩니다. 정확한 단계를 보려면 `/upgrade-help approvals`을(를) 실행하십시오.

제어된 판독기가 `auth.json`, `.env` 파일 및 `env.php`을(를) 포함한 알려진 자격 증명 경로를 차단합니다. 기본 에이전트 도구 또는 셸 명령에는 제외가 적용되지 않습니다. 네이티브 파일 도구를 사용하기 전에 검토되고 암호가 없는 스냅샷을 사용하고 호스트 읽기 제외를 확인하십시오. 업그레이드 도구 키트 GitHub 소스 저장소에서 [도구 키트 보안 지침](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)을 참조하십시오. 저장소 외부 경로 또는 URI, `vault:` ID 또는 `ticket:` ID로 백업 참조를 기록합니다. 자격 증명을 포함하지 마십시오.

## 라이브 검색을 사용하지 않는 계획

로컬 또는 개발 환경, 소스 액세스 또는 검색 범위가 아직 승인되지 않았거나 사용할 수 없는 경우 에이전트 채팅에서 **임시 로드맵 - 실행이 승인되지 않음**&#x200B;을 요청하십시오. 현재 Commerce 버전, 버전 및 알고 있는 경우 원하는 타겟을 제공합니다. 확인되지 않은 입력을 알 수 없음으로 표시하거나 지금은 건너뛸 수 있습니다.

잠정 응답은 제안서로부터 알려진 사실을 구분하고 알 수 없음, 차단된 행동, 누락된 증거나 승인, 다음 단계를 나열합니다. 제공된 비비밀 사실과 허용된 공개 문서를 사용합니다. 검토되지 않은 체크 아웃을 검사하거나, 프로젝트 명령을 실행하거나, 필요한 승인 없이 프로젝트 상태 및 보고서를 작성하지 않습니다. 버전 증거가 없으면 업그레이드 홉을 발명한 것이 아니라 버전 없는 체크리스트가 생성됩니다.

라이브 검색을 계속하려면 정확한 로컬 또는 개발 인스턴스에 프로덕션 자격 증명이나 액세스 권한이 없는지 확인하십시오. 영향을 받는 작업이 진행되기 전에 루틴 실행 알림을 검토하고 별도의 승인 요청에 응답합니다. 계획하기 전에 결과 평가를 검토하십시오. 이전에 제공한 팩트가 필수 승인을 대체하지 않습니다.

## 보고서 및 보고서 사용 방법

평가, 계획 및 분석 단계는 응용 프로그램 코드나 종속성을 수정하지 않고 프로젝트에 툴킷 상태와 보고서를 작성합니다.

| 단계 | 출력 | 리뷰 포커스 |
| --- | --- | --- |
| 평가 | 읽기 전용 HTML 호환성 평가가 `.claude/reports/` 또는 `.github/reports/`에 `upgrade-assessment-{date}.html`(으)로 저장됨 | 호환성 검색 결과, 복잡성 등급, 타사 및 패치 상태, 서비스, 제한 사항 및 필수 클라이언트 입력. |
| 플랜 | `.claude/context/` 또는 `.github/context/`에 `upgrade-state.md`(으)로 저장된 업그레이드 상태와 `output/upgrade-roadmap-{date}.html`(으)로 저장된 업그레이드 로드맵 | 작업 순서, 환경 가정 및 위험. |
| 분석 | 사전 홉 보고서 | 하나의 대상에 대한 발견, 제안된 작업, 결정, 위험 및 차단 요소. |
| 실행 | 사후 홉 보고서 및 업데이트된 진행률 | 적용된 변경 사항, 유효성 검사 결과 및 남은 작업. 완료에는 유효성 검사가 필요합니다. |
| 배포 | 준비 평결 및 배포 Runbook | 준비 차단기 및 사람이 조작하는 배포 지침. |

보고서는 Commerce 프로젝트에 자체 포함된 로컬 파일입니다. 보고서를 만들거나 검토해도 변경 사항이 승인되지 않습니다. 현재 에이전트 세션은 승인된 검색 및 표준화를 실행하고 설명서 에이전트는 보고서를 구성합니다. 평가는 HTML에서만 사용할 수 있습니다.

도구 키트는 `.commerce-upgrade/audit-log.jsonl`에 감사 로그도 기록합니다. 여기에는 소스 코드가 아닌 경로와 해시가 포함되어 있습니다. 임시 작업 파일이 `var/commerce-upgrade/`에 저장됩니다.

보고서 생성이 스캔, 격리, 유효성 검사 또는 배포 승인 게이트를 지우지 않습니다. 캡처 또는 게시 실패 후 오래된 보고서를 재사용하지 마십시오. `upgrade-state.md`을(를) 직접 편집하지 마십시오.

## 중단된 업그레이드 다시 시작

`/upgrade-help`을(를) 실행하여 현재 단계 및 다음 명령을 식별한 다음 해당 명령을 실행하여 다시 시작합니다. 평가, 계획 또는 분석에는 `/upgrade-hop`을(를) 사용합니다. 실행하려면 `/upgrade-hop-execute <version>`을(를) 사용합니다. 실행 중에 `--chunk=N`을(를) 사용하여 특정 청크에서 다시 시작하거나 `--task=ID`을(를) 사용하여 작업을 선택하십시오. 툴킷은 완료되지 않은 종속성을 건너뛸 수 없습니다.

## 배포 준비

승인된 모든 홉을 완료하고 검증한 후 다음을 실행합니다.

```text
/upgrade-hop-execute
```

배포 단계는 배포 준비 상태를 확인합니다. 준비 차단기를 검토하고 해결하기 전에 계속하십시오. 결과 Runbook은 수동 배포를 지원합니다. 이 명령은 응용 프로그램을 배포하지 않습니다.

## 추가 지침

- [알려진 제한 사항 및 고려 사항](limitations.md)
- [문제 해결](troubleshooting.md)
- [Runbook 업그레이드](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [상세한 툴킷 워크플로 및 증거 게이트 다이어그램](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)
