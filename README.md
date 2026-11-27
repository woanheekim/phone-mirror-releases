# Phone Mirror (배포용)

Windows에서 안드로이드폰 화면을 보고 조작하고, 아이폰 화면을 보는 프로그램입니다.
이 저장소에는 **설치 파일만** 올라갑니다. 소스 코드는 비공개 저장소에 있습니다.

## 다운로드
[Releases](../../releases/latest)에서 `PhoneMirror-Setup-<버전>.exe`를 받아 설치하세요.
설치된 앱은 실행할 때 이곳에서 새 버전을 확인해 자동으로 업데이트합니다.

사용 방법: [사용가이드.txt](사용가이드.txt)

## 오픈소스 고지
설치 파일에는 오픈소스 구성 요소가 포함되어 있습니다. 전체 고지: [licenses/license.txt](licenses/license.txt)

- **UxPlay** (아이폰 AirPlay 수신기, GPL-3.0): 소스 https://github.com/FDH2/UxPlay (커밋 566f3460e3cbb16c2c33a7ac607d3d2d0dd09b14)에
  [licenses/uxplay-skip-plugin-check.patch](licenses/uxplay-skip-plugin-check.patch)를 적용해 빌드했습니다.
- scrcpy-server (Apache-2.0), Android Platform-Tools (adb), GStreamer 등 (LGPL), Electron (MIT)
