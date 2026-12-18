# VRCLearn 현지화 확장

관리자는 카탈로그 번역을, 패키지 작성자는 버전별 번역을 제공합니다. 모든 언어가 인덱스 하나를 공유합니다. 다른 설정은 [필드 참조](fields.md)를 확인하세요.

## 번역 추가

루트의 `source.json`에서 카탈로그 설명만 번역하는 예입니다.

```json
{
    "name": "Example Package Listing",
    "description": "Browse packages for Unity.",
    "localizations": {
        "zh-CN": {
            "description": "浏览适用于 Unity 的软件包。"
        }
    }
}
```

패키지의 `package.json`에서는 `displayName`을 번역합니다. ID인 `name`은 유지합니다.

```json
{
    "name": "com.example.tools",
    "version": "1.2.0",
    "displayName": "VRCLearn Avatar Example",
    "description": "Tools for Unity projects.",
    "localizations": {
        "zh-CN": {
            "displayName": "VRCLearn Avatar Example"
        },
        "ja-JP": {
            "displayName": "VRCLearn アバターサンプル"
        }
    }
}
```

각 언어에는 지원되는 필드가 하나 이상 필요하며 값은 비어 있지 않은 문자열이어야 합니다. 번역이 없으면 해당 필드나 `localizations` 전체를 생략합니다. `ko-KR`, `en-US`, `zh-CN`처럼 언어와 지역을 모두 포함하는 BCP 47 태그를 사용합니다. `en`과 `zh-Hant`에는 지역이 없습니다. 대소문자를 구분하지 않으므로 `en-US`와 `en-us`는 같은 키입니다. 중복 키, 잘못된 태그, 지원하지 않는 필드는 빌드 오류를 일으킵니다.

## 표시할 문구 선택

필드마다 전체 태그가 일치하는 값을 먼저 찾습니다. 없으면 지역만 다른 후보를 ASCII 소문자 순으로 정렬해 해당 필드가 있는 첫 항목을 사용합니다. 문자 체계 등 다른 하위 태그는 같아야 합니다. 마지막으로 기본값을 사용합니다. 표시 이름이 없으면 패키지 ID를 표시하고, 설명이 없으면 생략합니다.

예를 들어 `en-GB` 이름과 `en-US` 설명이 함께 표시될 수 있습니다. `zh-Hant-TW`에 없는 필드는 `zh-Hant-HK`에서 가져올 수 있습니다.

## 변경 사항 반영

카탈로그 번역은 인덱스 최상위에 있으므로 사이트를 다시 빌드합니다. 패키지 번역은 각 릴리스의 매니페스트에서 가져오므로 새 버전을 배포하고 인덱스를 갱신합니다. 외부 VPM 기록은 원본 값을 유지합니다. 저장소의 매니페스트만 변경해도 이전 릴리스는 바뀌지 않습니다.

---

[문서 목록](README.md) · [English](../en-US/vpm-localization.md) · [日本語](../ja-JP/vpm-localization.md) · [繁體中文](../zh-TW/vpm-localization.md) · [简体中文](../zh-CN/vpm-localization.md)
