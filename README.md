# 탭모니터  ·  Windows + Android

안드로이드 태블릿에 PC의 두 번째 바탕 화면을 띄우세요. USB 또는 같은 Wi-Fi에서 창을 옮겨 쓰거나 화면을 복제할 수 있습니다.

## AI와 함께 연결하기

아래 상자를 복사해 사용하는 AI 채팅에 붙여 넣으세요. 이미 설치했다면 멈춘 단계나 오류 문구만 덧붙이면 됩니다.

```text
https://raw.githubusercontent.com/j-keen/TabMonitor/main/AI-SETUP.md 를 읽고 내 PC와 태블릿에 맞게 탭모니터 연결을 도와줘. 직접 확인할 수 없는 정보만 물어보고, 한 번에 한 단계씩 진행해 줘. 마지막에는 PC와 태블릿에 서로 다른 창이 뜨는지 같이 확인해 줘.
```

링크를 읽지 못하는 AI에는 [AI 연결 가이드](AI-SETUP.md)의 내용을 복사해 주세요. 일반 채팅에서는 사용자가 화면을 보고 직접 조작합니다. 계정, 비밀번호, PIN, 전체 로그는 보내지 마세요.

## [Windows 설치 파일 다운로드 (약 69 MB)](https://github.com/j-keen/TabMonitor/releases/download/v0.9.0-beta.1/TabMonitor-Setup.exe)

**첫 공개 베타 · Windows 11 x64 권장 · 태블릿 한 대**  
PC에서 위 파일만 받으세요. Android 앱이 포함되어 있습니다. [전체 파일과 체크섬](https://github.com/j-keen/TabMonitor/releases/tag/v0.9.0-beta.1)

개발 환경은 Intel 그래픽 노트북과 Lenovo Idea Tab Pro입니다. 다른 PC에서의 새 설치와 다른 태블릿, 외장 모니터가 추가된 구성은 아직 검증 중입니다. PC 설치 파일은 코드 서명이 없어 경고가 표시될 수 있습니다. 보안 기능을 끄지 마세요.

### 처음 연결하기

인터넷 연결, 관리자 승인 권한, 데이터 전송용 USB 케이블이 필요합니다. 기존 Sunshine의 화면 출력, 인코더, 네트워크 설정이 변경됩니다. 이미 사용 중이면 설정을 먼저 백업하세요. 중요한 작업을 저장하고 시작하세요.

1. PC에서 **TabMonitor-Setup.exe**를 실행하세요. 설치가 끝나면 **처음 연결하기**가 열립니다. 다시 열 때는 시작 메뉴의 **탭모니터 초기 설정**을 검색하세요.
2. **1번**으로 Sunshine을 설치하고 **2번**에서 Virtual Driver Control을 열어 가상 디스플레이 드라이버 한 대를 설치하세요. 설치된 항목은 건너뛰세요.
3. **3번**으로 해상도를 추가하세요. 재시작 안내가 나오면 PC를 재시작하고 **탭모니터 초기 설정**을 다시 여세요.
4. **4번**으로 이 PC의 Sunshine 관리 화면을 열어 로컬 계정을 만드세요. 주소는 `https://localhost:47990`입니다. 기존 계정이 있으면 그대로 사용하세요.
5. **5번**에서 Google 약관을 확인하고 USB 도구를 설치하세요. 태블릿의 개발자 옵션에서 USB 디버깅을 켜고 대상 태블릿 한 대만 연결하세요. 본인 PC의 연결 요청만 허용하세요.
6. **6번**에서 모델명을 확인하세요. 허용 창이 늦게 뜨면 태블릿에서 승인 후 6번을 다시 누르세요. 열린 탭모니터 관리자에 4번에서 만든 계정을 입력해 **저장**하고 **지금 연결**을 누르세요. 태블릿 앱 설치와 페어링이 진행됩니다.

다음부터는 바탕화면 **탭모니터 연결**을 사용하세요. Wi-Fi는 첫 연결 후 신뢰하는 같은 네트워크에서 태블릿 앱을 열어 사용하세요. 첫 설정에서는 60Hz 저발열 모드를 사용합니다.

### 연결이 안 될 때

- **USB 도구 해시 변경** · [Google 공식 페이지](https://developer.android.com/tools/releases/platform-tools)에서 Windows용 압축 파일을 받아 `%LOCALAPPDATA%\Programs\TabMonitor\platform-tools\adb.exe` 경로가 되도록 압축을 푼 뒤 6번을 다시 누르세요.
- **해상도 추가 실패** · 드라이버 도구에서 2944×1840, 2208×1380, 1472×920과 각각의 세로 방향을 60Hz로 등록하세요. XML 설정은 `C:\VirtualDisplayDriver\vdd_settings.xml`을 사용합니다. 변경 전 사본은 같은 폴더에 남습니다.
- **검은 화면 또는 끊김** · 태블릿 잠금을 풀고 USB로 다시 연결하세요. 화질을 절약으로 낮춰 보세요. 잠금 복귀나 복제 전환 중 주 화면이 잠깐 전송될 수 있습니다. 민감한 창은 먼저 닫으세요.
- **문제 신고** · [Issues](https://github.com/j-keen/TabMonitor/issues)에 Windows 버전, GPU, 태블릿 모델과 증상을 적어 주세요. 계정, PIN, IP 주소, 기기 일련번호, 전체 로그는 올리지 마세요.

### PC에 남는 항목과 제거

탭모니터는 로그인 시 자동 실행과 5분 간격의 감시 작업을 등록합니다. 지정한 모델의 USB 장치가 연결되면 앱 설치와 연결을 시도합니다. 사용 후에는 트레이에서 종료하고 필요에 따라 USB 디버깅 권한을 취소하세요.

트레이에서 종료한 뒤 Windows 설치된 앱에서 탭모니터를 제거하세요. 태블릿 앱, Sunshine, 가상 드라이버는 각각 별도로 제거합니다. 기존 Sunshine 설정은 자동 복구되지 않습니다. 재설치용 설정과 로그는 `%APPDATA%\TabMonitor`에 남습니다. 이전에 사용한 설정이 있으면 초기 설정에서 모델 선택을 건너뜁니다.

### 소스 및 라이선스

[수정된 Android 앱 전체 소스 다운로드](https://github.com/j-keen/TabMonitor/releases/download/v0.9.0-beta.1/TabMonitor-Android-source.tar.gz) · [GPL v3](ANDROID-LICENSE.txt)

[Moonlight Android v12.2](https://github.com/moonlight-stream/moonlight-android/tree/v12.2) 기반입니다. 2026년 12월 공개본에서 자동 연결, 화면 제어, 한국어 안내와 화질 설정을 변경했습니다. 소스에는 네이티브 하위 모듈도 포함합니다. JDK 21, Android SDK 37, NDK 29.0.14206865를 준비하고 경로에 한글이 없는 폴더에서 `gradlew.bat assembleNonRootDebug`로 빌드합니다. 배포 서명 키는 포함하지 않습니다.

Windows 관리자는 별도 비공개 소스 프로그램입니다. [Sunshine](https://github.com/SunshineStream/Sunshine), [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver), Google Platform Tools는 초기 설정 시 각 배포처에서 받습니다.
