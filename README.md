# 빈판(BinPan)

전기·자동화설비·설비보전을 준비하는 수험생과 WorldSkills 실습생을 위한 가상 실습실입니다. 기구를 배치하고 직접 결선한 뒤 장비가 어떻게 움직이는지 확인하세요.

**[빈판에서 실습 시작하기](https://changhanahn.github.io/binpan/)** · [Windows 가상 PLC 연결판](https://github.com/changhanAhn/binpan/releases/tag/v2027.1.6)

## 처음 시작할 때

1. 첫 화면에서 **기능사**, **산업기사**, **기사** 중 준비하는 자격을 누르면 장비가 바로 열립니다. 자동화설비와 설비보전은 장비 상단의 자격 이름을 눌러 바꿀 수 있습니다. 왼쪽 위 나무판 로고로 돌아옵니다.
2. 자동화설비는 **공개 01**을 누르고 번호를 골라 운전 조건을 확인하세요. 기능사는 20문제, 산업기사는 15문제입니다. **공개문제 목록·문제지 PDF**를 열면 도면과 큐넷 원문을 볼 수 있습니다.
3. 설비보전에서는 시범 회로를 먼저 운전해 볼 수 있습니다. 직접 결선하거나 고장을 찾으려면 **공개문제 → 문제 풀기**를 누르세요. 문제지만 읽고 닫으면 작업 중인 회로가 유지됩니다.
4. **따라 하기**를 누르고 초록 테두리가 가리키는 곳을 조작하세요. **음성 켜기**를 누르면 설명을 들을 수 있습니다. 한국어 음성이 없으면 자막을 보며 따라가세요.
5. PC에서 마우스로 3D 장비를 돌리고 휠로 확대합니다. W·S는 확대·축소, A·D는 왼쪽·오른쪽, Q·E는 아래·위 이동입니다.

자동화설비에서 기능사와 산업기사를 오갈 때는 운전을 마치고 **단독 운전**을 선택하세요. 위쪽 자격 이름을 바꾸면 현재 장비를 닫고 다른 장비를 엽니다. 같은 탭에서 PLC 기종과 자격별 공개문제 번호를 기억합니다.

휴대폰은 **둘러보기**에서 사진을 좌우로 넘기세요. **3D로 보기**를 누른 뒤에는 한 손가락으로 돌리고 두 손가락으로 확대합니다. [전기 제어판](https://changhanahn.github.io/binpan/?tour=e) · [자동화설비](https://changhanahn.github.io/binpan/?tour=auto) · [설비보전](https://changhanahn.github.io/binpan/?tour=m) · [WorldSkills](https://changhanahn.github.io/binpan/?tour=w)

|실습|처음 해 볼 일|
|---|---|
|[전기기능사](https://changhanahn.github.io/binpan/Elec.html)|번호 단계에서 단자 번호를 적고 배관·배선을 마친 뒤 동작을 확인합니다.|
|자동화설비 [기능사](https://changhanahn.github.io/binpan/Station.html#basic) · [산업기사](https://changhanahn.github.io/binpan/Station.html#industrial)|공급부와 실린더를 확인하고 단속 운전으로 원판 한 개를 보냅니다. [배치·결선](https://changhanahn.github.io/binpan/Station.html#case2)에서는 기구부터 놓아 봅니다.|
|설비보전 [기능사](https://changhanahn.github.io/binpan/Maintenance.html#F1-1) · [산업기사](https://changhanahn.github.io/binpan/Maintenance.html#I1-1) · [기사](https://changhanahn.github.io/binpan/Maintenance.html#E1-2)|공기압·유압 회로의 연결을 확인하고 실린더가 도면 순서대로 움직이는지 봅니다.|
|[WorldSkills 국제경진대회](https://changhanahn.github.io/binpan/WorldSkill.html)|리옹 2024를 참고한 3MS 학습 장비에서 조립, 결선, 입출력 점검과 주문 선별을 연습합니다.|

웹에서는 내장 제어로 연습합니다. 전기기능장과 스마트팩토리 실습은 준비 중입니다.

실습하다 막히면 [의견 남기기](https://github.com/changhanAhn/binpan/issues)에서 종목, 문제 번호와 어느 동작에서 막혔는지 알려 주세요.

## 내 래더로 운전할 때

[Windows 연결판](https://github.com/changhanAhn/binpan/releases/tag/v2027.1.6)을 내려받고 압축을 모두 풉니다. `시작하기.txt`에서 종목을 찾고 아래 프로젝트 하나를 복사해 사용하세요. 제조사 프로그램과 시뮬레이터는 별도로 필요합니다.

|가상 PLC 예제|미쓰비시 GX Works2|LS XG5000|입출력표|
|---|---|---|---|
|자동화설비기능사 시험 2 공개 1번|Binpan-F-Q.gxw|Binpan-F-XGK.xgwx|basic_io.csv|
|자동화설비산업기사 공개 1번|Binpan-Q.gxw|Binpan-XGK.xgwx|station_io.csv|
|설비보전기사 공기압 2번 기본 동작|Binpan-M-Q.gxw|Binpan-M-XGK.xgwx|maint_io.csv|
|WorldSkills 리옹 3MS A1·A2|Lyon-Q.gxw|Lyon-XGK.xgwx|lyon_io.csv|

시험한 환경은 미쓰비시 GX Works2 1.536J, GX Simulator2, MX Component 5.000A의 32비트 통신 모듈과 LS XG5000 4.60, XG-SIM, XimUtil입니다. 제조사 기본 설치 경로를 사용하세요. 다른 버전이거나 설치 파일의 출처를 확인할 수 없는 경우 연결이 거절될 수 있습니다.

1. 사용할 가상 CPU 한 대만 같은 PC에서 RUN으로 둡니다. 미쓰비시 Q03UDVCPU 예제는 콘스턴트 스캔 15 ms로 설정합니다.
2. `Binpan-MPS.exe`를 실행합니다. 브라우저에서 과제를 열고 미쓰비시 또는 LS를 선택합니다.
3. **GX Works2 연동** 또는 **XG5000 연동**을 누릅니다. 자동화설비는 **연결**, 설비보전은 **가상 PLC 연결**, 리옹은 시운전에서 **가상 CPU 연결**을 누릅니다.
4. 실습 탭을 앞에 두고 화면을 켜 둡니다. 래더를 바꾸거나 실습을 마칠 때는 **연결 해제**를 누릅니다. 설비보전은 **연동 해제**입니다. 실습 탭을 모두 닫으면 약 1분 뒤 연결판도 종료됩니다.

강제 종료, 가상 CPU 정지 또는 응답 지연으로 끊기면 마지막 입출력 신호가 가상 CPU에 남을 수 있습니다. 기구와 입출력 상태를 확인하고 원점부터 다시 시작하세요.

**가상 실습 전용입니다.** 실제 PLC나 설비에 연결하거나 내려받지 마세요. 시험과 대회를 참고한 학습 예제입니다. 시험 기관의 공식 채점 프로그램이 아닙니다.

실행 파일에는 코드 서명이 없습니다. Windows에서 실행이 제한되면 학교 담당자에게 문의하세요. PowerShell에서 `Get-FileHash .\Binpan-MPS-Windows.zip -Algorithm SHA256`의 결과를 릴리스의 `.sha256` 파일과 대조할 수 있습니다. 해시의 대문자와 소문자는 구별하지 않습니다.

