<p align="center">
  <a href="https://www.moden-company.com/">
    <img src="assets/moden-logo.png" alt="주식회사 모든 MODEN 로고" width="112" height="112">
  </a>
</p>

<h1 align="center">MODEN 프린터 캐처</h1>

<p align="center">
  IP가 바뀌어 스캔이 멈췄을 때, 복합기의 SMB 스캔 경로를 이 PC의 바탕화면 <code>scan</code> 폴더로 연결합니다.
</p>

<p align="center">
  <a href="https://github.com/oiehnow/MODEN-Printer-Catcher/releases/latest"><strong>최신 버전 다운로드</strong></a>
  ·
  <a href="https://github.com/oiehnow/MODEN-Printer-Catcher/issues">문제 제보</a>
  ·
  <a href="https://www.moden-company.com/">주식회사 모든</a>
</p>

## 다운로드

| 파일 | 사용 방법 |
| --- | --- |
| `MODEN-Printer-Catcher-v*.exe` | 설치 없이 바로 실행합니다. |
| `MODEN-Printer-Catcher-v*-x64.msi` | Windows에 설치하고 시작 메뉴에서 실행합니다. |

릴리스에 있는 EXE와 MSI는 현재 코드 서명 전 배포본입니다. Microsoft Store용 패키지는 서명 후 제출할 예정입니다.

## 사용 방법

1. PC와 복합기를 같은 네트워크에 연결하고 앱을 실행합니다.
2. 감지된 복합기가 여러 대면 사용할 기기를 선택합니다. 프린터 관리자 로그인이 필요하면 해당 기기의 암호를 입력합니다.
3. 복합기 화면에 표시할 스캔 이름을 확인합니다. 기본값은 현재 PC의 IP 주소이고, 컴퓨터 이름을 선택하거나 직접 입력할 수 있습니다. 같은 이름이 있으면 해당 항목을 갱신합니다.
4. 새 공유가 필요한 경우 Windows 설정 변경 내용을 확인하고 승인합니다. 앱이 복합기에서 권한을 확인하고 경로를 저장하면, 복합기에서 해당 이름으로 스캔합니다. 저장 위치는 **바탕화면 → `scan`** 입니다.

설정 완료 화면의 **테스트 페이지 인쇄**로 Windows 인쇄 연결도 확인할 수 있습니다.

## 지원 환경

| 항목 | 지원 범위 |
| --- | --- |
| 운영체제 | Windows 10·11 x64 |
| 복합기 | Samsung X5230을 포함한 호환 SL-X52xxNR 계열, Samsung P7400 Series |
| 연결 | PC가 같은 네트워크에서 복합기의 웹 관리 화면에 연결할 수 있어야 합니다. 펌웨어에 따라 지원 범위가 달라질 수 있습니다. |

앱은 설치된 프린터와 네트워크에서 감지한 호환 복합기를 확인합니다. Windows에 등록되지 않은 프린터는 사용자 승인 후 등록을 시도합니다. SMB 공유에는 이 PC의 스캔 전용 계정을 사용합니다.

## 스캔이 들어오지 않을 때

앱에서 **점검 및 복구**를 실행하세요. 문제가 계속되면 **진단 보기 → 복사**에서 오류 코드와 실패한 단계를 확인할 수 있습니다. 문제를 제보할 때는 앱 버전, 복합기 모델, 오류 코드를 함께 적고 내부 IP나 컴퓨터 이름처럼 공개하기 어려운 정보는 가려 주세요.

[GitHub에서 문제 제보하기](https://github.com/oiehnow/MODEN-Printer-Catcher/issues)
