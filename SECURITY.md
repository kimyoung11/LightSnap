# Security and privacy

## macOS 0.2.0

LightSnap은 macOS Accessibility 권한으로 사용자가 선택한 앱의 현재 창 위치와 크기를 읽고 변경합니다. 전역 단축키 등록과 앱 내부 단축키 편집을 사용하며, 일반 키 입력 전체를 수집하거나 서버에 전송하는 기능은 구현하지 않았습니다.

단축키 설정은 로컬 UserDefaults에 저장하고 복원·지연 기록은 메모리에만 보관합니다. 사용자가 저장한 진단 JSON과 복사한 실행 정보에는 앱 경로, 사용자 폴더 이름, PID, 앱 이름, 시스템 버전 등이 포함될 수 있습니다. 공개하기 전에 검토·익명화해 주세요.

이 저장소는 API 키나 개인 인증서 없이 빌드할 수 있습니다. 서명용 개인키·인증서·계정 토큰을 저장소, 이슈, PR, 로그에 올리지 마세요. CI의 checkout은 읽기 권한만 사용하고 인증 정보를 Git 설정에 유지하지 않도록 구성합니다.

## Windows 0.1.1

Windows 10 1607+ / 11 x64용 C++17/Win32 테스트 배포본(prerelease)입니다. `RegisterHotKey`로 등록한 조합을 수신하고 창 전환·파괴 이벤트와 Win32 API로 창을 제어합니다. 전체 키 입력 수집·자동 권한 상승·네트워크 전송은 구현하지 않았습니다.

설정은 `%LOCALAPPDATA%\LightSnap\settings.ini`에 저장합니다. 복원 이력과 최근 성공 지연은 메모리에 보관하고 진단은 요청할 때 표시합니다. 로그인 실행을 사용자가 켜면 HKCU Run에 EXE 경로를 등록합니다. macOS의 UserDefaults·진단 JSON 설명과 구분합니다.

Windows 0.1.1의 빌드·격리 Win32 검사·PE 보호 검사는 CI를 통과했습니다. Defender의 해당 CI 시점 파일 검사에서 위협 보고는 없었으나, 정식 Authenticode 서명은 `NotSigned`, V3 실환경 검사는 `not_tested`입니다. 안랩 분석·V3 경고 해제·SmartScreen 평판 확보는 완료로 표시하지 않습니다. 자세한 증거와 한계는 [Windows 보안 안내](docs/WINDOWS_SECURITY.md)와 [검증 기록](VALIDATION.md)을 확인하세요.

## 취약점 제보

보안 취약점이나 실제 자격증명을 공개 이슈에 게시하지 마세요. 저장소의 비공개 취약점 제보 기능이 활성화되어 있다면 해당 기능을 이용합니다. 사용할 수 없다면 민감한 내용 없이 관리자에게 비공개 연락 방법을 요청해 주세요.

현재 구현과 보완 제안의 차이는 [보안·로그 계획](docs/SECURITY_AND_LOGGING.md), 서명·공증 절차와 CI 격리는 [배포 가이드](docs/RELEASING.md)에 정리했습니다. 자동 익명화·전용 비밀정보 CI 검사는 아직 구현되지 않았습니다.
