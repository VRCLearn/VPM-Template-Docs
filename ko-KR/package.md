# Unity 패키지 배포하기

`Alice/MyTool`을 예로 들어 한 저장소에 패키지와 사이트를 배포합니다. 이미 공개한 ZIP이 있다면 [카탈로그만 만들기](listing.md)로 이동하세요.

## 프로젝트 준비

1. [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package)에서 **Use this template → Create a new repository**를 선택해 공개 저장소를 만듭니다. 복제한 뒤 Unity Hub에서 저장소 루트를 엽니다. 예제는 Unity 2022.3.22f1을 사용합니다.
2. **Tools → VRCLearn → Package Example**에서 Unity 버전을 확인하고 에디터를 닫습니다.
3. `Packages/com.vrclearn.example`을 `Packages/com.alice.mytool`로 바꾸고 그 안의 `package.json`에서 `name`을 `com.alice.mytool`로 지정합니다. 배포 후에는 ID를 유지하세요.
4. [필드 참조](fields.md)에 따라 표시 이름, 설명, 작성자, 공개 이메일, URL, 버전, 키워드, 라이선스를 수정합니다. `en-US`를 포함한 `localizations`도 수정하거나 제거합니다. 필요하면 `vpmDependencies`를 설정하세요.
5. 예제 스크립트, 어셈블리, 네임스페이스를 교체합니다. 새 에셋은 Unity에서 새 GUID를 생성하고 `.meta`도 커밋합니다. 기존 패키지를 이전할 때는 원래 GUID를 유지합니다.
6. 다시 열어 Console, 어셈블리, `Packages/packages-lock.json`을 확인합니다. README, 라이선스, `CHANGELOG.md`를 수정하고 기본 브랜치에 커밋합니다.

패키지 이름을 변경하면 `Packages/.gitignore`와 `.github/workflows/release-package.yml`의 `package` 입력에 있는 `com.vrclearn.example`도 바꾸세요. 전자는 Git에 포함할 소스를, 후자는 배포할 패키지를 지정합니다.

`package`를 생략하면 `Packages/` 아래에 후보가 하나만 있어야 합니다. Git 저장소에서는 무시 규칙에 해당하는 미추적 의존성 패키지를 제외합니다. [워크플로 입력](workflows.md)을 참고하세요.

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
