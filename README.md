# Buddy Safe

[Buddy](https://github.com/ghorbelhamdi/buddy-android)(AI 에이전트가 안드로이드 폰을 대신 조작하는 앱)를 개인이 고친 **비공식 빌드**의 배포용 레포입니다.
원본 개발자가 만들거나 보증한 앱이 아닙니다. 문제가 있으면 원본이 아니라 이 레포에 알려 주세요.

원본과 다른 점:

- 국내 금융·카드·증권·가상자산·본인인증 앱 51개를 읽기 전용으로 잠금 (목록에 있는 앱만)
- 한국어 결제·전송·삭제 버튼 판별 개선
- 원격 접속, SSH 서버, 다른 기기 연결 기능 끔
- 화면 읽기 결과를 압축해 토큰 사용량 절감
- 업데이트를 원본이 아닌 이 레포에서 확인

버튼 판별은 이름 없는 버튼 등을 놓칠 수 있습니다. 중요한 계정에서는 직접 지켜보세요.

## 설치

[Releases](https://github.com/miky-hash/buddy-safe-releases/releases)에서 `buddy.apk`를 받아 엽니다. Android 11 이상, 64비트 폰이 필요합니다.

원본 Buddy나 다른 키로 서명된 빌드가 이미 있으면 위에 덮어 설치할 수 없습니다. 앱에서 백업한 뒤 지우고 설치하세요.

## Updating

앱이 하루에 한 번 이 레포의 새 릴리스를 확인해 알려 줍니다. 새 `buddy.apk`를 받아 기존 앱 위에 설치해도 되고,
[Obtainium](https://obtainium.imranr.dev)에 이 레포 주소를 넣어도 됩니다. 대화와 설정은 유지됩니다. `buddy.apk.sha256`으로 받은 파일을 확인할 수 있습니다.

## 라이선스

원본과 이 빌드의 앱 코드는 [Apache-2.0](LICENSE)이고, 저작권은 Buddy 원작자에게 있습니다. 이 빌드는 원본 3.0.0
([`e064944`](https://github.com/ghorbelhamdi/buddy-android/commit/e064944))을 수정한 것입니다.

APK에는 PRoot(GPL-2.0), talloc(LGPL-3.0), JLaTeXMath(GPL-2.0 이상, 링크 예외), libandroid-shmem(BSD-3-Clause) 등이 들어 있습니다.
이들의 소스와 라이선스 전문은 각 릴리스의 `third-party-sources.tar.gz`에 있습니다.
