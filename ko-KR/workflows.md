# 워크플로 참조

두 템플릿은 작업의 `uses`에서 [VPM-Builder-Action](https://github.com/VRCLearn/VPM-Builder-Action)을 호출합니다. 빌더는 워크플로와 같은 저장소의 같은 커밋에서 코드를 가져옵니다.

## build-listing.yml

호출한 저장소의 기본 브랜치에서만 사이트를 빌드합니다. Pages의 배포 원본을 GitHub Actions로 지정합니다. 빌드에는 `contents: read`가 필요하며 `ready`, `artifact_name`, `artifact_id`를 출력합니다. 템플릿의 배포 작업은 `actions: read`, `pages: write`, `id-token: write` 권한으로 같은 실행의 아티팩트 이름과 ID를 확인합니다.

| 입력 | 기본값 | 용도 |
| --- | --- | --- |
| `index-script` | 내장 빌더 | 사용자 지정 Python 스크립트의 저장소 상대 경로입니다. `--output PATH`와 읽기 전용 토큰을 전달하므로 신뢰할 수 있는 코드만 사용하세요. |
| `config-flag` | 생략 | 설정 경로를 전달할 옵션입니다. 예시는 `--config`입니다. |
| `indent` | `4` | 사용자 지정 인덱스를 현지화한 뒤 적용할 JSON 들여쓰기입니다. |

릴리스 이벤트나 기본 브랜치의 `source.json`, `website/`, 사이트 워크플로 변경 시 갱신합니다. 매일 공개된 `site.sha256`과 비교해 같으면 배포를 건너뜁니다. 수동 실행은 준비된 사이트를 다시 배포합니다. 예약 실행을 끄려면 저장소 변수 `VPM_SCHEDULED_REFRESH`를 `false`로 설정합니다.

자체 배포 과정에서 `GITHUB_TOKEN`을 사용하면 기본 브랜치에서 목록 빌드를 명시적으로 실행해야 합니다. 호출 작업에 `actions: write`가 필요합니다. 패키지 템플릿에는 이 단계가 포함되어 있습니다.

## release-package.yml

수동 실행은 검증만 수행합니다. 버전과 일치하는 새 안정 버전 태그를 푸시하면 배포됩니다. 빌드는 읽기 전용이며 배포에는 `contents: write`, 배포 후 사이트 갱신에는 `actions: write`가 추가로 필요합니다.

| 입력 | 기본값 | 용도 |
| --- | --- | --- |
| `package` | 자동 감지 | 예시는 `Packages/com.alice.mytool`입니다. 루트 패키지는 `.`을 지정하고 결과물을 체크아웃 경로 밖에 둡니다. |
| `unity-root` | `Assets/<author.name>/<displayName>` | 수동으로 가져올 경로입니다. |
| `root-guid` | 자동 생성 | 가져올 루트 폴더의 GUID입니다. |
| `refresh-listing` | `false` | 사이트 설정이 있으면 ZIP을 검증하고 배포 후 카탈로그를 갱신합니다. |
| `artifact-name` | 생략 | 같은 실행의 아티팩트를 사용해 빌드를 생략합니다. `package`, `unity-root`, `root-guid`와 함께 쓸 수 없습니다. |

## 자체 빌드 결과물 배포

선행 작업 `build`에서 `actions/upload-artifact`로 `release-assets/`를 `custom-release`라는 이름으로 업로드합니다. `jobs`에 다음 작업을 추가하고 자리표시자를 검토한 전체 커밋 SHA로 교체하세요.

```yaml
    release:
        needs: build
        permissions:
            contents: write
        uses: VRCLearn/VPM-Builder-Action/.github/workflows/release-package.yml@<full-commit-sha>
        with:
            artifact-name: custom-release
```

아티팩트 루트에 [배포 파일 4개](package.md)만 둡니다. `name`과 `version`을 매니페스트와 맞추고 그 디렉터리에서 다음 순서로 해시를 만듭니다.

```sh
sha256sum "$name-$version.zip" "$name-$version.unitypackage" package.json > SHA256SUMS.txt
```

ZIP 루트에는 첨부 파일과 바이트 단위로 일치하는 `package.json`과 해당 버전의 기록이 있는 `CHANGELOG.md`가 필요합니다. `url`은 `https://github.com/OWNER/REPO/releases/download/VERSION/NAME-VERSION.zip`입니다. `sourceRevision`이 있으면 체크아웃한 커밋과 일치해야 합니다.

UnityPackage의 gzip 내부 파일 이름은 `archtemp.tar`여야 하며 각 GUID에는 `pathname`과 `asset.meta`가 필요합니다. 제작자가 직접 가져올 내용을 확인하세요. 배포 전에 첨부 파일을 다시 내려받아 검증 작업의 해시와 비교합니다.

## 업데이트 정책

공개 템플릿의 사이트 빌드는 빌더의 `main`을 따릅니다. 패키지 빌드와 배포는 검토한 40자리 커밋 SHA로 고정합니다. 교체 전 변경 사항을 검토하고 수동으로 테스트하세요. 템플릿 자체의 워크플로 파일은 직접 갱신합니다. 장기간 활동이 없다면 예약 실행이 켜져 있는지 확인하세요.

---

[문서 목록](README.md) · [English](../en-US/workflows.md) · [日本語](../ja-JP/workflows.md) · [繁體中文](../zh-TW/workflows.md) · [简体中文](../zh-CN/workflows.md)
