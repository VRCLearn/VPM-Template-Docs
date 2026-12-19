# 패키지 카탈로그 만들기

[Template-VPM-Listing](https://github.com/VRCLearn/Template-VPM-Listing)에서 **Use this template → Create a new repository**를 선택합니다. 예제에서 사이트는 `Alice/Catalog`, 이미 배포된 패키지는 `Alice/MyTool`에 있습니다. [패키지 템플릿](package.md)도 같은 설정을 사용합니다.

**Settings → Pages → Build and deployment → Source**에서 **GitHub Actions**를 선택합니다.

## 최소 구성

루트의 `source.json`을 수정합니다. 패키지와 별도의 카탈로그 ID를 정하고 URL에는 저장소 이름의 대소문자를 그대로 사용하세요.

```json
{
    "name": "Alice's Tools",
    "id": "com.alice.catalog",
    "author": { "name": "Alice" },
    "url": "https://alice.github.io/Catalog/index.json",
    "githubRepos": ["Alice/MyTool"]
}
```

예제에는 상단 정보 버튼이 없습니다. 표시하려면 `infoLink.url`과 `infoLink.text`를 함께 설정합니다. `githubRepos`를 변경해도 링크는 바뀌지 않습니다. [필드 참조](fields.md)에서 번역과 이미지도 확인하세요.

## 패키지 출처 선택

여러 출처를 함께 사용할 수 있습니다. 자신의 저장소도 명시해야 합니다.

- **GitHub Releases**는 `githubRepos`로 지정합니다. 초안은 건너뜁니다. 별도 매니페스트와 ZIP 해시가 있으면 ZIP을 다운로드하지 않아도 됩니다. 둘 중 하나가 없으면 ZIP을 읽습니다. 첨부된 매니페스트가 잘못되면 빌드가 실패합니다. 버전은 매니페스트에서 읽습니다. 특정 패키지만 선택하려면 `{"repo":"Alice/MyTool","packages":["com.alice.mytool"]}`을 사용합니다.
- **직접 다운로드**는 아래의 `packages`를 최소 구성에 추가합니다. 각 ZIP 루트의 매니페스트에 지정한 패키지 ID가 있어야 합니다.

```json
{
    "packages": [
        {
            "name": "com.alice.mytool",
            "releases": ["https://downloads.example.org/MyTool-1.0.0.zip"]
        }
    ]
}
```

**외부 VPM 인덱스**는 `vpmRepos`로 선택합니다. 다음은 내 도구와 함께 NDMF를 제공하는 예입니다.

```json
{
    "githubRepos": ["Alice/MyTool"],
    "vpmRepos": [
        {
            "url": "https://vpm.nadena.dev/vpm.json",
            "packages": ["nadena.dev.ndmf"]
        }
    ]
}
```

신뢰할 수 있는 16 MiB 이하의 인덱스만 사용하세요. 원본 다운로드 주소를 유지하며 원본 ZIP을 다시 검증하지 않습니다. 지정한 패키지가 없거나 같은 ID와 버전에 서로 다른 매니페스트가 있으면 빌드가 실패합니다. 사전 릴리스를 제외하려면 `stableOnly`를 `true`로 설정합니다.

패키지의 `vpmDependencies`에 필요한 버전을 지정합니다. 간접 의존성은 카탈로그에 자동 추가되지 않습니다. 사용자가 다른 출처를 이용할 수 없다면 각각 추가하세요.

## 디자인

`source.json`에서 `theme`를 생략하거나 `{}`로 두면 `#6CB6FF`와 `vibrant`를 사용합니다. 밝은 테마와 어두운 테마의 색상을 변경하려면 `theme.color`를 지정하세요. 기본 배색은 `tonal-spot`입니다. `theme.variant`만 지정하면 빌드에 실패합니다.

```json
{
    "theme": {
        "color": "#5F8A62"
    }
}
```

지원하는 색상 구성은 `vibrant`, `tonal-spot`, `fidelity`, `monochrome`, `neutral`, `expressive`, `content`, `rainbow`, `fruit-salad`입니다.

```json
{
    "bannerUrl": "website/banner.png",
    "bannerDarkUrl": "website/banner-dark.png",
    "faviconUrl": "website/favicon.png",
    "faviconDarkUrl": "website/favicon-dark.png"
}
```

이미지에는 HTTP(S) URL이나 설정 파일 기준 상대 경로를 사용합니다. 로컬 파일은 각각 8 MiB 이하로 제한됩니다. 배너는 AVIF, GIF, JPEG, PNG, WebP를, 아이콘은 ICO와 PNG를 지원합니다. Unity의 `Assets/`와 분리해 `website/`에 보관하세요. 어두운 테마용 이미지에는 기본 이미지가 필요합니다. 기본 이미지만 있으면 두 테마에서 공유합니다.

## 배포 결과 확인

기본 브랜치에 커밋하고 **Actions → Build VPM listing**을 확인합니다. 즉시 갱신하려면 기본 브랜치에서 수동 실행합니다.

| URL | 표시 내용 |
| --- | --- |
| `https://alice.github.io/Catalog/` | 최신 안정 버전, 없으면 최신 사전 릴리스 |
| `https://alice.github.io/Catalog/index.json` | 상단 버튼으로 추가하는 전체 목록 |
| `https://alice.github.io/Catalog/com.alice.mytool/index.json` | 해당 패키지만 포함한 목록 |

매일 변경 사항을 확인하고 같으면 배포를 건너뜁니다. [워크플로](workflows.md)와 [이전 안내](migration.md)도 참고하세요.

---

[문서 목록](README.md) · [English](../en-US/listing.md) · [日本語](../ja-JP/listing.md) · [繁體中文](../zh-TW/listing.md) · [简体中文](../zh-CN/listing.md)
