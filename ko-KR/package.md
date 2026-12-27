# Unity 패키지 배포하기

`Alice/MyTool`을 예로 들어 한 저장소에 패키지와 사이트를 배포합니다. 이미 공개한 ZIP이 있다면 [카탈로그만 만들기](listing.md)로 이동하세요.

## 프로젝트 준비

1. [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package)에서 **Use this template → Create a new repository**를 선택해 공개 저장소를 만듭니다. 복제한 뒤 Unity Hub에서 저장소 루트를 엽니다. 템플릿은 Unity 2022.3.22f1을 사용합니다.
2. **Tools → VRCLearn → Package Maker** 를 엽니다. 예시로 패키지 ID는 `com.alice.mytool`, 버전은 `1.0.0`을 사용합니다. 표시 이름, 설명, 작성자, 공개 이메일을 입력합니다. 배포 후에는 ID를 유지하세요.

### Package Maker

기본적으로 시스템 언어로 표시됩니다. 창 오른쪽 위 메뉴에서 언어를 변경하면 다음에 열 때도 선택한 언어가 유지됩니다.

- **패키지 만들기** — 새 패키지에 Editor와 Runtime 중 하나 또는 둘 다 선택합니다. 별도 어셈블리가 필요하면 **어셈블리 정의 생성**을 켜세요.
- **에셋 변환** — 이미 가져온 `Assets/` 하위 폴더를 선택합니다. 도구는 에셋을 `.meta`와 함께 이동하고 Editor와 런타임 콘텐츠를 분리합니다. `.asmdef` 또는 `.asmref`가 있으면 **어셈블리 정의 생성**을 끕니다. C# 스크립트가 포함된 경우 이동 후 Unity가 다시 컴파일할 때까지 기다리세요. 고정 경로와 어셈블리 참조를 확인하세요.

1. 템플릿 사본에서 **저장소 초기화**를 켜고 `Alice/MyTool`과 테마 색상(예시 `#6CB6FF`)을 입력합니다. 저장소 설정을 유지하고 패키지만 만들려면 이 옵션을 끕니다.
2. **색 구성표**에서 9가지 색 구성표 중 하나를 선택하세요. 기본값은 **Tonal Spot** 입니다. [색 구성표 목록](fields.md#theme-variants)을 참고하세요.
3. **변경 사항 검토** — 이동 및 덮어쓰기 목록을 검토합니다. 초기화하면 Git 제외 규칙과 배포 대상이 바뀌고 `source.json`, 변경 기록 및 5개 언어의 README와 가이드 초안이 작성됩니다. 백업과 실행 취소를 지원하지 않으므로 필요한 내용은 먼저 저장하세요.

    저장소를 초기화할 때 미리 보기에서 `ProjectSettings/ProjectSettings.asset`의 변경 사항을 확인하세요. 템플릿 기본값이 그대로인 항목만 업데이트됩니다.

    - 회사 이름에는 작성자 이름을, 제품 이름에는 표시 이름을 사용합니다.
    - Windows 패키지 이름에는 패키지 ID의 `_`를 `-`로 바꾼 뒤 앞에서 최대 50자까지 사용합니다. Windows 설명에는 패키지 설명을 사용하며, 비어 있으면 표시 이름을 사용합니다.

4. **변경 사항 적용** — Unity에서 새 패키지를 등록하고 컴파일을 마칠 때까지 기다립니다. **완료 후 Package Maker 제거**를 누르면 Unity가 다시 컴파일을 마친 후 로컬 변경 사항을 포함한 도구 폴더 전체가 영구 삭제됩니다. 유지하려면 적용 전에 **설정 후 Package Maker 제거**를 끄거나 결과 창을 닫으세요.

### 생성된 README 확인

5개 언어의 README에 버전 배지와 버튼 세 개가 표시됩니다. **VPM** 은 배포 사이트로, **UnityPackage** 는 최신 릴리스로, **Git** 은 Unity 설치 안내와 패키지 Git URL이 있는 섹션으로 이동합니다. 첫 릴리스를 공개한 후 배지와 다운로드 링크를 확인하세요.

초기화하면 라이트 모드와 다크 모드의 버튼 색상이 `docs/assets/buttons/<locale>/`의 SVG에 저장됩니다. SVG를 Git에 추가하세요. 도구를 제거해도 파일은 남습니다. 나중에 `source.json`에서 색상을 변경하면 사이트에 맞게 SVG도 별도로 수정하세요.

### README 레이아웃과 이미지

저장소를 초기화할 때 **README 레이아웃**을 선택하세요. 기본값인 **제목과 배너**는 배너 위에 패키지 이름을 표시합니다. 배너를 숨기려면 **제목만**, 이미지에 이름이 포함되어 있으면 **배너만**을 선택하세요.

초기화 전에 원하는 이미지를 추가하세요. 공통 84px 아이콘은 `docs/assets/icon.svg` 또는 `docs/assets/icon.png`, 전체 너비 배너는 `docs/assets/banners/<locale>.svg` 또는 `docs/assets/banners/<locale>.png`에 저장하세요. 두 형식이 모두 있으면 SVG를 우선 사용합니다. 사용 예시는 `docs/assets/demos/<locale>/demo.svg`에 저장하세요. `<locale>` 자리에 `ko-KR` 같은 언어 코드를 넣으세요. 배너가 없는 언어에는 패키지 이름이 표시되며 아이콘과 사용 예시는 파일이 있을 때만 표시됩니다.

영어 문서는 `README.md`, 나머지 4개 언어 문서는 `docs/README.<locale>.md`에 있습니다. 각 문서는 `docs/guide.<locale>.md`와 해당 가이드의 `#installation` 섹션으로 연결됩니다. 제목을 번역할 때도 설치 앵커를 유지하세요.

Package Maker는 초기화할 때 이미지 파일을 확인합니다. 기존 저장소에서는 이미지 링크를 직접 수정하세요. 예를 들어 영어 README에서는 `docs/assets/banners/en-US.svg`, 한국어 README에서는 `assets/banners/ko-KR.svg`를 사용합니다. 이미지와 문서를 함께 커밋하고 기존 패키지 ID, Unity GUID, 릴리스 기록과 카탈로그 소스를 유지하세요.

### 기존 패키지 수동 설정

초기화를 건너뛴 경우 도구와 별도로 `Packages/com.alice.mytool/`에 패키지를 두고 매니페스트의 `name`을 `com.alice.mytool`로 지정합니다. 기존 GUID는 유지하세요.

템플릿의 `Packages/.gitignore` 규칙을 `!/com.alice.mytool/`로 바꾸고 `.github/workflows/release-package.yml`의 `package`를 `Packages/com.alice.mytool`로 설정합니다.

`package`를 생략하면 `Packages/` 아래에 후보가 하나만 있어야 합니다. Git 저장소에서는 무시 규칙에 해당하는 미추적 의존성 패키지를 제외합니다. [워크플로 입력](workflows.md)을 참고하세요.

### 미리 보기 전 확인

두 방법 모두 미리 보기 전에 [매니페스트 필드](fields.md), 의존성, 번역, 라이선스와 릴리스 노트를 확인합니다. 수동 설치 경로인 `Assets/<author.name>/<displayName>`에는 유효한 폴더 이름을 사용하세요. Console을 확인하고 소스, `.meta`, 갱신한 잠금 파일과 저장소 변경 사항을 커밋한 후 브랜치를 푸시합니다.

## 개발 프로젝트의 VPM 의존성

개발 프로젝트의 의존성과 고정 버전을 공유하려면 `Packages/vpm-manifest.json`을 커밋하세요. 다운로드한 패키지 폴더는 Git에 포함하지 마세요. 사용자에게 필요한 의존성은 배포할 패키지의 `package.json`에 있는 `vpmDependencies`에 선언하세요.

## 사이트 설정

루트의 `source.json`에서 카탈로그 이름, ID, 작성자, 공개 URL을 수정하고 `githubRepos`를 `["Alice/MyTool"]`로 설정합니다. [최소 구성](listing.md)을 참고해 이미지, 번역, `infoLink`도 수정하거나 제거합니다. 저장소 이름을 바꿔도 이 값들은 자동으로 바뀌지 않습니다.

**Settings → Pages → Build and deployment → Source**에서 **GitHub Actions**를 선택합니다. 사이트 없이 패키지만 배포하려면 `source.json`을 제거하고 Pages 설정을 건너뜁니다. 이미 게시된 페이지는 그대로 남습니다.

## 결과물 확인

**Actions → Build and publish a VPM package → Run workflow**로 수동 실행합니다. 이 단계에서는 릴리스가 생성되지 않습니다. 아티팩트를 내려받아 압축을 풉니다.

| 파일 | 확인 사항 |
| --- | --- |
| `com.alice.mytool-1.0.0.zip` | 루트에 매니페스트 포함, 용량 64 MiB 이하 |
| `com.alice.mytool-1.0.0.unitypackage` | 작성자 Alice, 표시 이름 My Tool이면 `Assets/Alice/My Tool/`로 가져옴 |
| `package.json` | ZIP 내부와 바이트 단위로 일치하며 1 MiB 이하 |
| `SHA256SUMS.txt` | 나머지 세 파일의 SHA-256 해시 |

패키지에 없는 README, 변경 기록, 라이선스는 저장소 루트에서 가져옵니다. 숨김 파일과 `node_modules`는 제외하며 `Samples~` 같은 폴더는 ZIP에만 담깁니다. 비공개 파일은 패키지 밖에 두세요. 한 프로젝트에는 한 가지 방식으로만 설치합니다. 수동으로 가져오면 VPM 의존성은 자동 설치되지 않습니다.

## 배포 및 확인

버전을 `1.0.0`으로 정하고 변경 기록에 같은 버전의 항목을 하나만 작성합니다. 날짜와 내용은 실제 릴리스에 맞게 수정하세요.

```markdown
## [1.0.0] - 2026-12-18

### Added

- Open My Tool from the Unity Tools menu.
```

워크플로에 릴리스 생성과 사이트 갱신 권한을 허용합니다. 해당 커밋에 `v` 없이 `1.0.0` 태그를 만들어 푸시합니다. **Releases**에서 첨부 파일 4개와 릴리스 노트를 확인한 다음 **Actions → Build VPM listing**을 확인합니다.

`https://alice.github.io/MyTool/`과 `https://alice.github.io/MyTool/index.json`을 엽니다. 사이트 배포만 실패했다면 태그를 그대로 두고 문제를 해결한 뒤 기본 브랜치에서 사이트 워크플로만 다시 실행하세요.

---

[문서 목록](README.md) · [English](../en-US/package.md) · [日本語](../ja-JP/package.md) · [繁體中文](../zh-TW/package.md) · [简体中文](../zh-CN/package.md)
