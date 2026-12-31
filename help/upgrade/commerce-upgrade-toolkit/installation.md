---
title: Commerce 업그레이드 툴킷 설치 및 설정
description: GitHub Copilot 또는 Cloud Code를 사용하여 Commerce 업그레이드 툴킷을 설치하고 AI 지원 업그레이드를 위한 Adobe Commerce 프로젝트를 구성하는 방법에 대해 알아봅니다.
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
source-wordcount: '1960'
ht-degree: 0%
---

# 설치 및 설정

GitHub Copilot 또는 Cloud Code를 사용하여 Commerce 업그레이드를 평가하고, 계획하고, 수행하도록 Adobe Commerce 업그레이드 툴킷을 설정합니다. 호스트 터미널이나 기존 Linux 개발 컨테이너를 선택하여 툴킷 플러그인을 설치하고 코딩 에이전트가 사용하는 Commerce 프로젝트를 구성합니다.

>[!NOTE]
>
>Commerce 업그레이드 툴킷은 현재 베타 버전으로 제공됩니다. 기능, 명령 및 동작은 일반 출시 전에 변경될 수 있습니다.

Commerce 업그레이드 툴킷은 UCT([업그레이드 호환성 도구](../upgrade-compatibility-tool/overview.md))를 사용하여 프로젝트를 평가한 다음 업그레이드 계획 및 적용 과정을 안내합니다.

## 사전 요구 사항

다음 요구 사항은 설치에 적용됩니다. 첫 번째 평가를 위한 추가 요구 사항은 [코딩 에이전트에서 프로젝트 열기](#open-the-project-in-your-coding-agent)에 나와 있습니다.

| 요구 사항 | 세부 사항 |
| --- | --- |
| 개발 환경 | 호스트(WSL을 통해 macOS, Linux 또는 Windows)에 설치되거나 프로젝트의 Linux 개발 컨테이너 내에 설치된 Node.js 22 이상 버전 및 npm 기본 Windows 설정은 지원되지 않습니다. |
| Commerce 프로젝트 | 일반 개발 사용자가 쓸 수 있는 `composer.json` 및 `bin/magento`의 기존 로컬 또는 개발 체크 아웃입니다. 호스트 설정의 경우 프로젝트 경로 및 상위 디렉터리에 심볼 링크가 없어야 합니다. |
| 코딩 에이전트 | GitHub Copilot 또는 클라우드 코드, 설치 및 인증됨. |

>[!NOTE]
>
>프로덕션 액세스 또는 자격 증명 없이 개발 환경을 사용합니다. 설치 프로그램을 루트로 실행하거나 `sudo`을(를) 사용하여 도구 키트를 설치하지 마십시오. 업그레이드를 시작하기 전에 로컬 데이터베이스와 `app/etc/env.php` 파일을 백업하십시오.

## 설정 기능

`aio commerce upgrade tools-setup` 명령은 npm에서 툴킷을 다운로드하고 선택한 코딩 에이전트에 대한 워크플로 파일을 Commerce 프로젝트에 설치합니다. 설치된 버전과 관리되는 파일 무결성을 확인한 다음 `upgrade-workflow.md` 및 `upgrade-runbook.md`을(를) 프로젝트의 `docs/` 폴더에 복사합니다. 설치 프로그램은 툴킷 파일을 작성하지만 UCT를 설치하거나 응용 프로그램 코드, 프로젝트 npm 종속성 또는 프로젝트 npm 잠금 파일을 수정하지 않습니다.

프로젝트에 사용할 에이전트 툴킷을 선택하라는 메시지가 표시되면 GitHub Copilot 또는 Cloud Code 를 선택합니다. `@adobe/commerce-upgrade-toolkit` 플러그인은 setup 명령을 제공하며 필요한 유일한 플러그인입니다. Commerce 확장성에 대해 서로 다른 도구를 구성하는 `aio commerce extensibility tools-setup`을(를) 대체하지 마십시오.

| 에이전트 | 설치된 파일 | 버전 마커 |
| --- | --- | --- |
| GitHub Copilot | `.github/`개의 지침, 에이전트, 기술 및 도우미 | `.github/context/.commerce-upgrade-version` |
| 클로드 코드 | `.claude/`개의 워크플로 및 도우미, `CLAUDE.md`개 | `.claude/context/.commerce-upgrade-version` |

설치 보고서가 완료된 후에만 계속합니다. 다운로드한 패키지 또는 버전 마커만으로는 설정이 성공했음을 입증하지 못합니다. 워크플로우를 시작하기 전에 보고된 오류를 해결합니다.

## 설치 프로그램을 실행할 위치 선택

아래에서 하나의 설정 환경을 선택하십시오. 두 환경 중 하나에서 Adobe I/O CLI 및 도구 키트 플러그인을 설치한 다음 설치 프로그램을 실행하고 [!UICONTROL GitHub Copilot] 또는 [!UICONTROL Claude Code]을(를) 선택합니다. 두 옵션 모두 워크플로우 파일을 동일한 Commerce 프로젝트에 복사합니다. 두 위치에 모두 툴킷을 설치할 필요는 없습니다.

옵션 A의 경우 Node.js, Adobe I/O CLI 및 툴킷 플러그인은 호스트에서 실행됩니다. Commerce 컨테이너에 설치할 필요가 없습니다.

- **옵션 A: 호스트 터미널** — WSL을 통해 macOS, Linux 또는 Windows를 사용합니다. macOS에서 작업하거나 개발 컨테이너가 npm 레지스트리에 도달할 수 없는 경우 이 옵션을 선택합니다.
- **옵션 B: Linux 개발 컨테이너** — 컨테이너 내에 CLI 및 플러그인을 설치하려면 이 옵션을 사용하십시오. 컨테이너에는 Node.js 22 이상 버전이 있어야 하며 npm 레지스트리에 액세스할 수 있어야 합니다.

| 구성 요소 | 실행 위치 |
| --- | --- |
| Adobe I/O CLI, 툴킷 플러그인 및 설정 | 옵션 A의 호스트나 옵션 B의 개발 컨테이너 내부. |
| 코딩 에이전트 | 호스트에서 동일한 Commerce 체크아웃 및 설치된 워크플로우 파일에 대한 액세스 권한을 갖습니다. |
| Magento, Composer 및 UCT 명령 | 프로젝트의 기존 개발 환경에서 워크플로에서 감지된 명령 래퍼를 통해 또는 일반 Linux 셸에서 직접. |

선택한 옵션을 완료한 후 [코딩 에이전트에서 프로젝트를 여십시오](#open-the-project-in-your-coding-agent).

## 옵션 A: 호스트 터미널에서 설정

호스트 터미널에서 다음 단계를 실행합니다. Windows에서는 기본 Windows 셸이 아닌 WSL을 사용합니다. Commerce 컨테이너는 그대로 유지됩니다.

1. Node.js 및 npm 확인:

   ```bash
   node --version
   npm --version
   ```

   계속하기 전에 Node.js가 버전 22 이상인지 확인하십시오. Node.js가 없거나 버전 22보다 오래된 경우 설치하거나 업데이트합니다.

1. Adobe I/O CLI를 설치하고 다음을 확인합니다.

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   `aio`이(가) 이미 설치되어 있는 경우 설치를 건너뛰고 `aio --version`을(를) 실행합니다. npm이 `EACCES`을(를) 보고하면 `sudo` 대신 [사용자 홈 설치 단계](#install-adobe-io-cli)를 사용하십시오. 이러한 단계는 호스트에서도 작동합니다.

1. 툴킷 플러그인을 설치하고 설치 프로그램이 사용 가능한지 확인합니다.

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   ```

   플러그인이 이미 설치되어 있는 경우 `aio plugins:update`(으)로 업데이트한 다음 설치 도움말을 확인하십시오. 1.0.9 이전의 플러그인 버전은 macOS 호스트를 거부합니다.

1. 호스트의 Commerce 프로젝트 루트로 이동하여 설치 프로그램을 실행합니다.

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   프로젝트 또는 상위 디렉터리에 심볼 링크 없이 프로젝트의 호스트 경로를 사용합니다. 설치를 실행하기 전에 연결된 경로를 확인하려면 `cd -P /path/to/commerce/project`을(를) 사용하십시오. 메시지가 표시되면 **[!UICONTROL GitHub Copilot]** 또는 **[!UICONTROL Claude Code]**&#x200B;을(를) 선택합니다. [설치 출력 예](#example-setup-output)를 참조하십시오.

프로젝트의 파일 시스템에서 설정에 필요한 보호된 쓰기를 제공할 수 없는 경우 로컬 볼륨 또는 툴킷의 [임시 Linux 컨테이너 폴백](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container)을 사용하십시오. macOS에서 일부 네트워크 또는 외부 볼륨은 필요한 inode 기반 `/.vol` 경로를 지원하지 않습니다.

설치 보고서가 완료되었는지 확인한 다음 [코딩 에이전트에서 프로젝트를 여십시오](#open-the-project-in-your-coding-agent). 옵션 B를 완료할 필요가 없습니다.

## 옵션 B: Linux 개발 컨테이너 내부에 설정

프로젝트의 Linux 개발 셸 내에서 다음 단계를 실행합니다. 호스트에 도구를 설치하거나 업데이트해도 컨테이너의 런타임은 변경되지 않습니다.

### Linux 개발 셸로 들어가기

프로젝트의 기존 개발 환경을 시작합니다. **호스트 터미널**&#x200B;에서 해당 환경에 대해 문서화된 명령을 사용하여 해당 Linux 셸을 입력합니다.

| 환경 | 셸 명령 예 |
| --- | --- |
| 관리자 | `warden shell` |
| Commerce용 클라우드 도커 | 프로젝트에서 제공하는 경우 `./bin/magento-docker bash`이고, 그렇지 않으면 `docker compose run --rm deploy bash`입니다. |
| Markshust Docker Magento | `bin/bash` |
| 기타 도커 구성 환경 | `docker compose ps`(으)로 개발 서비스를 식별한 다음 `docker compose exec <service> bash`을(를) 실행합니다. |
| 기타 도커 환경 | `docker ps`(으)로 개발 컨테이너를 식별한 다음 `docker exec -it <container> bash`을(를) 실행합니다. |
| 도커 없는 Linux | Commerce 프로젝트 루트에서 일반 터미널을 사용합니다. |

자리 표시자를 실제 서비스 또는 컨테이너 이름으로 바꿉니다. 데이터베이스나 캐시 서비스가 아닌 Commerce 소스를 마운트하는 서비스를 선택하십시오. Bash를 사용할 수 없는 경우 `sh`을(를) 사용하고 셸 도우미가 다른 경우 환경의 설명서를 따르십시오.

개발 셸 내에서 운영 체제 및 런타임을 확인합니다.

```bash
uname -s
node --version
npm --version
```

`uname -s`에서 `Linux`을(를) 보고하고 Node.js가 버전 22 이상인 경우에만 계속하십시오. 호스트에 Node.js를 설치하거나 업데이트해도 컨테이너 런타임은 변경되지 않습니다.

>[!NOTE]
>
>`docker compose run --rm deploy bash`이(가) 임시 컨테이너를 시작합니다. 설치를 통해 셸을 열어 두십시오. 환경에서 지원되는 구성을 사용하여 개발 사용자의 홈을 유지하거나 컨테이너 재생성 후 CLI 및 플러그인을 다시 설치합니다.

### Adobe I/O CLI 설치

Linux 개발 셸 내에서 이러한 명령을 별도로 실행합니다.

1. `PATH`에 사용자 소유 설치 디렉터리 추가:

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   개발 사용자의 셸 시작 파일에서 이 줄을 유지하십시오(예: `~/.bashrc` 또는 `~/.zshrc`).

1. Adobe I/O CLI 설치:

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   이 개발 사용자에 대해 CLI가 이미 설치되어 있으면 설치를 건너뜁니다.

1. CLI를 확인합니다.

   ```bash
   aio --version
   ```

### 툴킷 플러그인 설치

동일한 Linux 셸에서 플러그인을 설치하고 설치 명령을 사용할 수 있는지 확인합니다.

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

플러그인이 이미 설치되어 있는 경우 `aio plugins:update`(으)로 업데이트한 다음 설치 도움말을 확인하십시오.

### Commerce 프로젝트 설정

Commerce 프로젝트 루트에서 설치 프로그램을 실행하여 선택한 코딩 에이전트에 대한 워크플로우를 설치합니다.

1. Linux에서 Commerce 프로젝트 루트 **로 이동**:

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   `/Users/...`과(와) 같은 호스트 경로가 아닌 컨테이너의 프로젝트 경로를 사용하십시오. 프로젝트 루트에 이미 있으면 `cd`을(를) 건너뜁니다.

1. 설치 프로그램 실행:

   ```bash
   aio commerce upgrade tools-setup
   ```

1. 메시지가 표시되면 **[!UICONTROL GitHub Copilot]** 또는 **[!UICONTROL Claude Code]**&#x200B;을(를) 선택합니다. 에이전트를 명시적으로 선택하려면 다음을 수행하십시오.

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   클라우드 코드의 경우 `--agent "Claude Code"`을(를) 사용합니다. [설치 출력 예](#example-setup-output)를 참조하십시오.

CLI 및 플러그인은 Commerce 소스와 별도로 컨테이너 사용자의 홈에 설치됩니다. 해당 홈이 지속되지 않으면 컨테이너를 다시 만든 후 CLI 및 플러그인을 다시 설치합니다.

설치 보고서가 완료되었는지 확인한 다음 [코딩 에이전트에서 프로젝트를 여십시오](#open-the-project-in-your-coding-agent). 옵션 A를 완료할 필요가 없습니다.

## 코딩 에이전트에서 프로젝트를 엽니다.

GitHub Copilot 또는 클라우드 코드에서 동일한 Commerce 체크아웃을 연 다음 에이전트 세션을 다시 시작하거나 다시 로드합니다.

첫 번째 평가를 시작하기 전에 이러한 요구 사항을 검토하십시오. 도구 키트를 설치할 필요가 없습니다.

| 요구 사항 | 세부 사항 |
| --- | --- |
| 백업 | 각 업그레이드 홉을 시작하기 전에 암호화 키를 포함하여 로컬 데이터베이스와 `app/etc/env.php`의 백업을 수행합니다. 프로젝트 저장소 외부에 백업을 저장합니다. |
| 설명서 리서치 | 신뢰할 수 있는 CA 스토어와 curl이 있는 Python 3는 코딩 에이전트가 리서치를 실행하는 곳에서 사용할 수 있습니다. |
| 호환성 평가 | 전체 평가를 수행하려면 작동 중인 UCT, 성공적인 필수 스캔 및 지원되는 표준화가 필요합니다. UCT가 누락된 경우 에이전트는 사용자가 정확한 명령을 승인한 후 프로젝트에 독립 복사본을 설치할 수 있습니다. |

두 설치 옵션 중 하나의 경우, 프로젝트의 바인딩 마운트 또는 양방향 동기화를 통해 설치된 파일이 동일한 체크 아웃에 표시되면 호스트에서 에이전트를 실행할 수 있습니다. 다시 로드하기 전에 동기화를 기다립니다.

워크플로는 Warden, Cloud Docker, Markshust, 기타 Docker 설정 또는 일반 Linux 셸을 감지하고 `warden shell --`과 같은 적절한 래퍼를 통해 해당 개발 환경에서 Magento, Composer 및 UCT 명령을 실행합니다. 호스트에 워크플로 파일을 설치해도 승인된 개발 환경 외부에서 프로젝트 작업을 실행할 수 있는 권한이 부여되지 않습니다.

**에이전트 채팅에서 터미널**&#x200B;이 아닌 을(를) 실행합니다.

```text
/upgrade-hop
```

첫 번째 실행은 읽기 전용 호환성 평가인 평가 단계를 시작합니다. 에이전트가 버전 및 대상 버전을 요청하거나 대상을 권장합니다. 다음 각 단계에 대해 `/upgrade-hop`을(를) 다시 실행합니다. 전체 워크플로우를 위해 [사용 및 업그레이드 워크플로우](usage.md)를 계속하거나 언제든지 `/upgrade-help`을(를) 실행하여 다음 단계를 확인합니다.

예를 들어 &quot;이 프로젝트를 Adobe Commerce 2.4.9로 업그레이드하는 평가&quot;와 같이 원하는 사항을 일반 언어로 설명할 수도 있습니다. [자연어 프롬프트](usage.md#use-natural-language-prompts)를 참조하십시오.

## 편집기 승인 프롬프트 축소(선택 사항)

코딩 에이전트 또는 편집기는 터미널 명령을 실행할 수 있는 권한을 별도로 요청할 수 있습니다. 이러한 프롬프트를 줄이려면 에이전트 또는 편집기 권한 설정을 사용하여 정확한 읽기 전용 명령에 대한 승인을 구성합니다.

다음 예제에서는 클라우드 코드 설치를 사용합니다.

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

GitHub Copilot의 경우 도우미 경로에서 `.claude/` 대신 `.github/`을(를) 사용합니다.

`bin/magento --version`은(는) 체크 아웃에서 PHP와 해당 종속성을 실행하므로 실행당 승인을 받도록 유지합니다.

명령이 환경 래퍼를 통해 실행되는 경우 구성된 패턴에 래퍼를 포함하십시오. 예를 들어 `"/^php -v$/"`을(를) `"/^warden shell -c 'php -v'$/"`(으)로 바꾸면 `warden shell -c 'php -v'`과(와) 일치합니다. 호스트에서 직접 실행되는 명령을 래핑 해제합니다.

>[!NOTE]
>
>명령을 광범위하게 승인하거나 모두 허용 옵션을 켜지 마십시오. 승인을 정확한 읽기 전용 명령으로 제한합니다. 이러한 권한은 툴킷 워크플로 승인을 대체하지 않습니다.

## 툴킷 업데이트

CLI 플러그인을 설치한 동일한 위치(옵션 A의 호스트 또는 옵션 B의 컨테이너)에서 동일한 사용자로 업데이트합니다.

```bash
aio plugins:update
```

1.0.9 이전의 플러그인 버전은 macOS 호스트를 거부하므로 설치 프로그램을 다시 실행하기 전에 플러그인을 업데이트하십시오.

동일한 환경의 Commerce 프로젝트 루트에서 설치 프로그램을 다시 실행하고 동일한 에이전트를 선택합니다.

```bash
aio commerce upgrade tools-setup
```

설치 프로그램은 프로젝트 소유의 지침과 상태를 유지하고, 관리되는 파일에 대한 변경 사항을 보고하며, 다운그레이드를 거부합니다. 플러그인 업데이트는 프로젝트 설치 워크플로우를 업데이트하는 것과 별개입니다. 플러그인을 업데이트한 후 프로젝트 설정을 다시 실행한 다음 코딩 에이전트를 다시 시작하거나 다시 로드합니다.

보존된 설치를 다시 시작하기 전에 기존 에이전트 세션을 중지하고 툴킷의 [기존 설치 복구 지침](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)을 검토하십시오. 관리 에셋을 업데이트해도 이전에 부여한 호스트 권한이 취소되거나 모든 레거시 후크가 제거되지는 않습니다.

설치 또는 업데이트에 실패하는 경우 [문제 해결](troubleshooting.md)을 참조하십시오.

## 설치 명령 옵션 {#setup-options}

이러한 옵션을 `aio commerce upgrade tools-setup`과(와) 함께 사용하여 코딩 에이전트, 프로젝트 디렉터리 또는 툴킷 버전을 선택합니다.

| 옵션 | 목적 |
| --- | --- |
| `--agent`, `-a` | `GitHub Copilot` 또는 `Claude Code`을(를) 선택하십시오. 생략하면 프롬프트를 표시합니다. |
| `--project`, `-p` | 기존 Commerce 프로젝트를 선택합니다. 기본값은 현재 디렉터리입니다. |
| `--tools-version`, `-v` | 정확한 툴킷 버전 또는 npm 태그를 선택합니다. 기본값은 `latest`입니다. |

## 설정 출력 예

다음 예제는 플러그인이 설치된 후 GitHub Copilot 및 Cloud Code에 대한 설정 출력을 보여 줍니다. 프로젝트 경로는 자리 표시자입니다. 버전 번호, 패키지 수 및 타이밍은 설치에 따라 다릅니다.

### GitHub Copilot

이 예는 복사된 워크플로우 파일 및 다음 단계를 포함하여 완료된 GitHub Copilot 설치를 보여 줍니다.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### 클로드 코드

이 예제에서는 `CLAUDE.md`이(가) 이미 포함된 프로젝트를 사용합니다. 기존 파일은 그대로 유지됩니다.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
