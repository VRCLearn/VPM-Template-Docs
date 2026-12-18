# 기존 프로젝트 이전

공개된 ZIP만 모으려면 [카탈로그를 만들고](listing.md) `githubRepos`에 기존 저장소를 지정합니다. 이전 태그, 첨부 파일, 배포 절차는 유지할 수 있습니다.

## 기존 Pages 주소 유지

1. 현재 인덱스를 저장하고 `id`, `url`, 패키지 ID, 버전, 다운로드 URL, 해시를 기록합니다. 배포 시 사이트가 교체되므로 같은 주소에서 제공하는 다른 페이지도 확인하세요.
2. [카탈로그 워크플로](https://github.com/VRCLearn/Template-VPM-Listing/blob/main/.github/workflows/build-listing.yml)와 루트의 `source.json`을 준비합니다. 기존 ID와 URL을 유지하고 출처를 배열로 지정합니다. 출력 인덱스의 버전 맵은 입력 형식과 다릅니다.
3. 로컬 이미지를 `website/`에 두고 경로, 두 테마, 링크, 번역을 확인합니다. 전환할 때 **Settings → Pages**에서 **GitHub Actions**를 선택합니다.
4. 전환 전에 [로컬 빌드](https://github.com/VRCLearn/VPM-Builder-Action/blob/main/docs/development.md)로 모든 버전과 다운로드 주소를 비교해 차이를 해결합니다. 같은 사이트에 두 워크플로가 동시에 배포하지 않도록 합니다.
5. 기본 브랜치에서 **Build VPM listing**을 실행하고 기존 인덱스 URL, 개별 패키지 URL, ZIP 해시를 확인합니다. 기존 릴리스와 태그는 유지합니다.

## 기존 빌드 유지

카탈로그만 필요하다면 루트에 매니페스트가 있는 공개 ZIP으로 충분합니다. 배포까지 맡기려면 같은 실행의 선행 작업에서 [파일 4개](workflows.md)를 준비하고 수동 검증 후 안정 버전 태그를 푸시합니다.

루트에서 `Packages/<id>/`로 옮기면 UPM의 Git 설치 URL이 달라집니다. 설치 안내도 확인하세요. 루트를 유지하려면 `package: .`을 지정합니다.

---

[문서 목록](README.md) · [English](../en-US/migration.md) · [日本語](../ja-JP/migration.md) · [繁體中文](../zh-TW/migration.md) · [简体中文](../zh-CN/migration.md)
