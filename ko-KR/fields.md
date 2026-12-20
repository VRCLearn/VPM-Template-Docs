# 패키지 및 카탈로그 필드

VRCLearn 워크플로를 기준으로 설명합니다. 템플릿을 복사한 뒤 두 JSON 파일에서 대소문자 구분 없이 `vrclearn`을 검색해 작성자, 번역, 링크를 확인하세요。

## package.json

기본 위치는 `Packages/<package-id>/package.json`입니다. [배포 안내](package.md)의 최소 구성입니다.

```json
{
    "name": "com.alice.mytool",
    "version": "1.0.0",
    "displayName": "My Tool",
    "author": {
        "name": "Alice",
        "email": "alice@example.org"
    }
}
```

### 배포 필수 항목

| 필드 | 유형 | 용도 |
| --- | --- | --- |
| `name` | 문자열 | 의존성과 첨부 파일 이름에 쓰는 고정 ID. 점으로 구분한 두 구간 이상이어야 합니다. 각 구간은 영문 소문자나 숫자로 시작하며 이후에는 하이픈과 밑줄도 허용됩니다. |
| `version` | 문자열 | 안정 버전 `X.Y.Z`. 여러 자리 숫자 앞에 0을 붙이지 않으며 태그와 변경 기록에 맞춥니다. |
| `displayName` | 문자열 | 기본 표시 이름이자 수동으로 가져올 폴더 이름입니다. |
| `author` | 객체 | 패키지 작성자입니다. 다음 두 필드는 필수입니다. |
| `author.name` | 문자열 | 작성자 이름이자 수동으로 가져올 상위 폴더 이름입니다. |
| `author.email` | 필수 문자열 | 패키지 작성자의 연락처 이메일 주소입니다. 배포 매니페스트에 공개됩니다. |

Unity에서 `.unitypackage` 파일을 수동으로 가져올 때 기본 경로는 `Assets/<author.name>/<displayName>/`입니다. 두 이름 모두 각각 하나의 유효한 폴더 이름이어야 합니다. 이름 안의 공백은 유지되며 번역은 경로에 영향을 주지 않습니다.

### 선택 항목

| 필드 | 유형 | 용도 |
| --- | --- | --- |
| `unity` | 문자열 | 최소 Unity 주 버전과 부 버전입니다. 예시는 `2022.3`입니다. |
| `description` | 문자열 | 패키지 기본 설명입니다. |
| `author.url` | URL | 작성자 웹사이트입니다. |
| `license` | 문자열 | 라이선스 표현식입니다. 해당 라이선스 파일도 포함하세요. |
| `keywords` | 문자열 배열 | 패키지 키워드입니다. |
| `dependencies` | 객체 | 패키지 ID를 키로 하는 Unity Package Manager 의존성입니다. |
| `vpmDependencies` | 객체 | VPM ID와 버전 조건의 쌍입니다. 예시는 `{"nadena.dev.ndmf":">=1.0.0"}`입니다. 외부 인덱스에서 가져오려면 `vpmRepos`도 설정하세요. |
| `localizations` | 객체 | VRCLearn 확장입니다. 언어 및 지역별 표시 이름과 설명을 지정합니다. |
| `documentationUrl` | URL | 문서 URL입니다. 기본값은 저장소 README입니다. |
| `changelogUrl` | URL | 변경 기록입니다. 기본값은 해당 버전의 GitHub Release입니다. |
| `licensesUrl` | URL | 라이선스 링크입니다. 포함한 `LICENSE`가 루트 파일과 같으면 해당 태그의 파일을 기본으로 사용합니다. 그 외에는 패키지의 README.md가 루트 파일과 일치하고 `## License` 제목이 있으면 해당 태그의 그 섹션으로 연결합니다. |

### 자동 생성 항목

| 필드 | 생성 규칙 |
| --- | --- |
| `url` | 릴리스 ZIP의 직접 다운로드 URL로 입력값을 덮어씁니다. |
| `repository.type`、`repository.url`、`repository.revision` | 커밋을 지정하면 Git 유형, 복제 URL, 전체 커밋 SHA로 바꿉니다. |
| `sourceRevision` | 소스 커밋 SHA입니다. 외부 아티팩트에 포함하면 체크아웃한 커밋과 일치해야 합니다. |
| `zipSHA256` | 인덱스의 ZIP 해시입니다. 원본 매니페스트에 넣으면 빌드가 실패합니다. 외부 VPM 기록은 유지됩니다. |

## source.json

두 템플릿 모두 루트에서 읽습니다. 파일이 없으면 사이트 빌드를 건너뛰고 잘못된 파일은 오류로 처리합니다. [최소 구성](listing.md)을 참고하세요.

### 카탈로그 정보

| 필드 | 유형 | 용도 |
| --- | --- | --- |
| `name` | 필수 문자열 | 카탈로그의 기본 이름입니다. |
| `id` | 필수 문자열 | 고정 카탈로그 ID입니다. 변경하면 개별 카탈로그 ID도 달라집니다. |
| `url` | 필수 HTTPS URL | 복사 및 추가에 사용하는 공개 `index.json`의 전체 URL입니다. |
| `author` | 필수 객체 | 카탈로그 관리자입니다. 패키지 작성자와 별도로 설정합니다. |
| `author.name` | 필수 문자열 | 관리자 이름입니다. 인덱스의 `author`에 문자열로 출력합니다. |
| `author.url` | HTTPS URL | 관리자 홈페이지입니다. 인덱스의 `authorUrl`에 기록합니다. |
| `author.email` | 선택 문자열 | 카탈로그 관리자의 공개 연락처 이메일 주소입니다. |
| `description` | 문자열 | 카탈로그 기본 설명입니다. |
| `localizations` | 객체 | VRCLearn 확장입니다. 언어 및 지역별 제목과 설명을 지정합니다. |

### 패키지 출처

하나 이상 지정하세요. 여러 출처를 함께 사용할 수 있습니다.

| 필드 | 유형 | 용도 |
| --- | --- | --- |
| `githubRepos` | 배열 | 각 항목은 `Owner/Repo` 문자열이거나 다음 두 필드를 포함하는 객체입니다. |
| `githubRepos[].repo` | 문자열 | 소유자를 포함한 GitHub 저장소 이름입니다. |
| `githubRepos[].packages` | 문자열 배열 | 포함할 패키지 ID를 하나 이상 지정합니다. |
| `packages` | 객체 배열 | 직접 다운로드입니다. 각 항목에 다음 두 필드가 필요합니다. |
| `packages[].name` | 문자열 | ZIP 내부 매니페스트와 일치해야 하는 패키지 ID입니다. |
| `packages[].releases` | URL 배열 | 버전별 HTTPS 직접 다운로드 링크입니다. 빈 배열은 허용되지 않습니다. |
| `vpmRepos` | 객체 배열 | 외부 인덱스입니다. 각 항목에 다음 두 필드가 필요합니다. |
| `vpmRepos[].url` | HTTPS URL | 원본 VPM 인덱스 URL입니다. |
| `vpmRepos[].packages` | 문자열 배열 | 가져올 ID를 하나 이상 지정합니다. 의존 패키지는 자동 추가되지 않습니다. |
| `stableOnly` | 불리언 | 기본값은 `false`입니다. 켜면 GitHub에서 사전 릴리스로 표시한 항목과 모든 출처의 사전 릴리스 버전을 제외합니다. |

### 웹사이트와 링크

모두 선택 사항입니다. 머리글 버튼을 표시하려면 다음과 같이 설정합니다.

```json
{
    "infoLink": {
        "url": "https://github.com/Alice/MyTool",
        "text": "Source and documentation"
    }
}
```

| 필드 | 유형 | 용도 |
| --- | --- | --- |
| `infoLink` | 객체 | 머리글 정보 버튼입니다. 객체를 제거하면 숨겨집니다. 출처나 작성자 URL을 변경해도 대상은 바뀌지 않습니다. |
| `infoLink.url` | HTTPS URL | GitHub 도메인은 GitHub 아이콘을, 나머지는 웹사이트 아이콘을 사용합니다. |
| `infoLink.text` | 문자열 | 도구 설명과 접근성 레이블입니다. URL만 입력하면 숨겨집니다. `Source and documentation`은 번역을 지원합니다. |
| `bannerUrl` | 문자열 | 기본 배너의 표시 비율은 5:1입니다. |
| `bannerDarkUrl` | 문자열 | 어두운 테마 배너입니다. `bannerUrl`이 필요합니다. |
| `faviconUrl` | 문자열 | 기본 사이트 아이콘입니다. |
| `faviconDarkUrl` | 문자열 | 어두운 테마 아이콘입니다. `faviconUrl`이 필요합니다. |
| `theme` | 객체 | Material 3 밝은 테마와 어두운 테마 설정입니다. 생략하거나 `{}`로 두면 `#6CB6FF`와 `vibrant`를 사용합니다. |
| `theme.color` | 문자열 | 테마 객체가 비어 있지 않으면 필수입니다. 6자리 16진수 색상(`#RRGGBB`)을 입력하세요. |
| `theme.variant` | 문자열 | 기본값은 `tonal-spot`입니다. [디자인](listing.md#디자인)을 참고하세요. |

<a id="theme-variants"></a>

### 사이트 색 구성표

VPM 빌더의 `theme.variant`에는 다음 9가지 값을 사용할 수 있습니다.

`tonal-spot`, `fidelity`, `monochrome`, `neutral`, `vibrant`, `expressive`, `content`, `rainbow`, `fruit-salad`

Package Maker 1.0.0은 기본적으로 `tonal-spot`을 기록하고 Vibrant를 선택하면 `vibrant`를 기록합니다. 다른 색 구성표를 사용하려면 `source.json`의 `theme`를 편집하세요. 아래 예시는 사이트에 `expressive`를 적용합니다. 기존 README 버튼 SVG는 변경되지 않습니다.

```json
{
    "theme": {
        "color": "#6CB6FF",
        "variant": "expressive"
    }
}
```

### 번역 적용

| 위치 | 필드 | 적용 대상 |
| --- | --- | --- |
| `package.json` | `localizations.zh-CN.displayName` | 패키지 표시 이름 |
| `package.json` | `localizations.zh-CN.description` | 패키지 설명 |
| `source.json` | `localizations.zh-CN.name` | 카탈로그 제목 |
| `source.json` | `localizations.zh-CN.description` | 카탈로그 설명 |

기본값만 변경하면 번역에 이전 이름이 남을 수 있습니다. [현지화](vpm-localization.md)도 확인하세요.

## 생성된 인덱스

전체 카탈로그는 `index.json`에 있으며 버전별 정보는 `packages.<id>.versions.<version>`에 있습니다. 입력의 `packages`는 직접 링크 배열이고 출력은 맵입니다. `<id>/index.json`은 별도 ID와 URL을 가지며 해당 패키지의 모든 버전만 포함합니다.

---

[문서 목록](README.md) · [English](../en-US/fields.md) · [日本語](../ja-JP/fields.md) · [繁體中文](../zh-TW/fields.md) · [简体中文](../zh-CN/fields.md)
