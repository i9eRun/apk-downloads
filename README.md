# Android APK 다운로드

안드로이드 앱 설치 파일을 모아 둔 곳입니다. 앱을 골라 `.apk` 파일을 내려받으세요.

| 앱 | 버전 | 다운로드 |
| --- | --- | --- |
| 내 서재 (Personal Reader) | 1.1.0 | [APK 직접 다운로드](https://github.com/i9eRun/apk-downloads/releases/download/personal-reader-v1.1.0/personal-reader-v1.1.0.apk) |

이전 버전과 배포 내용은 [전체 릴리스](https://github.com/i9eRun/apk-downloads/releases)에서 확인할 수 있습니다.

## 새 앱과 업데이트 배포

1. 앱의 소스 저장소에서 빌드와 검사를 완료합니다.
2. 설치할 APK의 패키지 이름, 버전, 서명과 SHA-256을 확인합니다. 기존 설치본을 업데이트하려면 같은 앱 서명 키를 사용합니다.
3. 이 저장소의 Releases에 `앱이름-v버전` 태그를 만들고, 이름이 같은 `앱이름-v버전.apk`를 첨부합니다. 릴리스 설명에 대상 기기, 주요 변경 사항, SHA-256을 적습니다.
4. 게시한 뒤 APK 링크의 다운로드를 확인하고 위 목록의 해당 앱 항목을 갱신합니다.

예를 들어 내 서재 1.1.0은 `personal-reader-v1.1.0` 태그와 `personal-reader-v1.1.0.apk` 파일을 사용합니다.

### GitHub Actions에서 게시

릴리스 초안에 파일을 직접 첨부하기 어려우면 [APK 배포 워크플로](https://github.com/i9eRun/apk-downloads/actions/workflows/publish-apk.yml)를 실행합니다. 비어 있는 초안의 태그, 빌드 아티팩트의 유효한 임시 다운로드 URL, APK의 SHA-256을 입력합니다. 해시가 일치하면 APK를 첨부하고 초안을 게시합니다.
