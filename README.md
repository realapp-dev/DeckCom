# DeckCom PC 컴패니언

DeckCom PC 컴패니언은 Windows PC에서 실행되는 전체 기능판입니다. 같은 네트워크의 Android용 DeckCom 앱과 연결하면, 구형 안드로이드 폰이나 태블릿을 PC 보조 버튼판(단축키, 매크로, 미디어·볼륨 제어)과 실시간 시스템 모니터링 화면으로 사용할 수 있습니다. Xbox 패드 방식도 지원합니다.

**Android용 DeckCom 앱이 필요합니다.** 이 PC 프로그램만으로는 버튼판과 모니터링 화면을 사용할 수 없습니다.

## 다운로드와 설치

1. [최신 릴리스](https://github.com/PARKYANGJIN/DeckCom/releases/latest)에서 `DeckCom-Setup-1.0.0.exe`를 받습니다.
2. 설치 파일을 실행합니다. 관리자 권한이 필요합니다.
3. Windows SmartScreen이 "Windows의 PC 보호" 화면을 띄우면 **추가 정보**를 누른 뒤 **실행**을 누릅니다. 설치 파일에 코드 서명 인증서가 없어서 이 안내가 나올 수 있습니다.
4. 설치 위치는 `C:\Program Files\DeckCom` 입니다. 시작 메뉴에 DeckCom 바로 가기가 생기고, 바탕 화면 바로 가기는 선택할 수 있습니다.
5. "Xbox 패드 방식용 드라이버(ViGEmBus) 설치"는 기본으로 선택되어 있습니다. 이미 설치되어 있으면 건너뜁니다.
6. 설치가 끝나면 "DeckCom 실행"을 선택한 상태로 마칠 수 있습니다.

Windows 시작 시 자동 실행은 설치 프로그램이 정하지 않습니다. DeckCom을 실행한 뒤 트레이 메뉴나 대시보드의 "윈도우 시작 시 자동 실행"에서 켜면 됩니다.

## Xbox 패드 방식

이 전체 기능판은 Xbox 패드 방식을 지원합니다. ViGEmBus 드라이버가 필요하며, 설치 파일에 ViGEmBus 1.22.0 공식 설치 프로그램이 들어 있습니다. ViGEmBus 프로젝트는 개발이 종료되었습니다.

드라이버가 없어도 버튼, 단축키, 미디어, 모니터링 기능은 키보드 방식으로 사용할 수 있습니다.

Microsoft Store판은 게임패드 키보드 방식만 지원합니다.

## 제거

Windows 설정의 앱 목록에서 **DeckCom**을 제거합니다. 제거해도 ViGEmBus는 남습니다. 다른 프로그램이 사용할 수 있기 때문입니다. 드라이버까지 지우려면 앱 목록에서 "Nefarius Virtual Gamepad Emulation Bus Driver"를 따로 제거하세요.

## 라이선스

- DeckCom 고지: `LICENSES/DeckCom-NOTICE.txt`
- ViGEmBus: BSD 3-Clause, `LICENSES/ViGEmBus-LICENSE.txt`
- Go 런타임: `LICENSES/Go-LICENSE.txt`
