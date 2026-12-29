# 웨이팅 프로그램

매장이 만석일 때 대기 고객을 등록하고, 테이블이 비면 순서대로 문자로 안내하는 Windows Forms 프로그램입니다.

## 담당

웨이팅의 기본 구조는 함동윤이 제시했고, 김승환이 이를 구체화해 구현했습니다.

| 기능 | 구현 | 코드 |
|---|---|---|
| 웨이팅 등록·순번 관리 | 김승환 | [WaitingForm.cs](SushiMobleWaiting/SushiMobleWaiting/WaitingForm.cs) |
| 테이블 상태 공유 | 김승환 | 웨이팅: [TableStateReader.cs](SushiMobleWaiting/SushiMobleWaiting/TableStateReader.cs), 키오스크: [TableStateStore.cs](../kiosk/TableStateStore.cs) |
| SOLAPI 문자 발송 | 김승환 | [SmsService.cs](SushiMobleWaiting/SushiMobleWaiting/SmsService.cs) |

팀 전체의 역할은 [팀 구성 및 역할](../README.md)에 있습니다.

### 커밋 작성자 표시에 대하여

팀 저장소에는 제가 구현한 코드가 제 계정이 아닌 다른 계정으로 올라갔습니다. 그래서 커밋 작성자와 실제 구현 담당자가 다릅니다.

- 웨이팅 프로그램: [`0a6091a`](https://github.com/SeungHwan6564/Moble-sushi/commit/0a6091a2a7337473d98ede8bac3f93b08d233443) (팀 원본 저장소에는 다른 계정으로 올라가 있어, 이 저장소에서 작성자 정보를 정정함)
- 키오스크의 테이블 상태 공유: [`9ae7272`](https://github.com/SeungHwan6564/Moble-sushi/commit/9ae7272ed49f490ffd54b87935893560c458c70c) (함동윤 계정으로 병합)
- 결제 후 테이블 해제 복구: [`6d7efc5`](https://github.com/SeungHwan6564/Moble-sushi/commit/6d7efc570af9f3487d223ed8ea669f1b822563a6) (본인 계정으로 커밋)

## 동작 흐름

1. 키오스크가 테이블 사용과 해제를 `%LOCALAPPDATA%/SushiMoble/table_state.json`에 기록합니다.
2. 웨이팅 프로그램이 이 파일을 1초마다 읽습니다.
3. 만석일 때만 휴대폰 번호로 대기를 등록하고, 대기 중인 번호의 중복 등록은 막습니다.
4. 테이블이 비워진 횟수(`ReleaseSequence`)가 늘면, 늘어난 수만큼 첫 번째 대기 팀에 입장 안내 문자를 보냅니다.
5. 발송에 성공하면 입장 처리하고, 남은 팀에 바뀐 순서를 문자로 알립니다.

## 실행 설정

문자 발송에는 환경 변수 `SOLAPI_API_KEY`, `SOLAPI_API_SECRET`, `SOLAPI_SENDER_NUMBER`가 필요합니다.
