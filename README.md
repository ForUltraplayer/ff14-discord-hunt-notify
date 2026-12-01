# FFXIV 황금 마물 디스코드 알림기

[English](./README.en.md)

황금 지역 A/S급 마물을 발견하면 디스코드 웹훅으로 알림을 보내주는 로컬 실행형 프로그램입니다.

- 지역 / 좌표 표시
- 지도 이미지에 핀 찍어서 첨부

주의: 이 프로젝트는 아직 **충분한 검증이 끝나지 않은 프로토타입**입니다.
실사용 전 반드시 직접 테스트해 주세요.

## 전체 흐름

```
디스코드 웹훅 만들기 → 설정 파일 만들기 → 프로그램 실행 → ACT 오버레이 등록
```

네 단계를 **모두** 해야 알림이 옵니다.

---

## 단계 1: 디스코드 웹훅 만들기

알림을 받을 디스코드 채널에서 웹훅을 만듭니다.

1. 채널 이름 옆 톱니바퀴(설정) 클릭

![채널 설정](./docs/01.png)

2. `연동` → `웹훅` 클릭

![연동 > 웹훅](./docs/02.png)

3. `새 웹훅` 클릭

![새 웹훅 만들기](./docs/03.png)

4. `웹훅 URL 복사` 클릭 후 저장

![웹훅 URL 복사](./docs/04.png)

이 URL을 다음 단계에서 설정 파일에 붙여넣습니다.

---

## 단계 2: 설정 파일 만들기

`config/local.config.example.json` 을 복사해서 `config/local.config.json` 으로 만듭니다.

![설정 파일 예시](./docs/05.png)

```json
{
  "server": {
    "host": "127.0.0.1",
    "port": 5059
  },
  "identity": {
    "detectedBy": "무냥@초코보",
    "instanceLabel": ""
  },
  "discord": {
    "webhookUrl": "https://discord.com/api/webhooks/여기에_본인_웹훅"
  },
  "storage": {
    "recordsPath": "../data/records.jsonl",
    "imageOutputDir": "../data/images",
    "dedupeMinutes": 5
  }
}
```

꼭 바꿔야 하는 값:

- `discord.webhookUrl`: 단계 1에서 복사한 웹훅 URL
- `identity.detectedBy`: 디스코드에 표시될 감지자 이름 (예: `무냥@초코보`)

---

## 단계 3: 프로그램 실행

```text
start-live.bat
```

정상 실행되면 콘솔에 아래와 비슷하게 뜹니다.

```text
Starting live hunt notifier on port 5059...
Hunt notifier listening on http://127.0.0.1:5059
```

이 상태는 **서버만 켜진 것**입니다. 다음 단계까지 해야 알림이 옵니다.

서버를 처음 실행하면 `data/ingest-token.txt` 와 `data/bridge-token.js` 가 자동으로 만들어집니다.
오버레이 브리지는 이 토큰으로 서버에 접속하므로, **오버레이는 서버를 한 번 실행한 뒤에 등록하거나 새로고침**해 주세요.
토큰 파일은 직접 수정하거나 다른 사람에게 공유하지 않습니다.

> 테스트용은 `start-test.bat` 을 사용합니다.

---

## 단계 4: ACT 오버레이 등록

ACT에서 게임 로그를 프로그램으로 넘겨주는 브리지를 등록합니다.

### 4-1. 오버레이 추가

`Plugins` → `OverlayPlugin.dll` → `추가` 클릭

![추가 버튼](./docs/06.png)

### 4-2. 오버레이 설정

- 이름: `Hunt_Discord` (아무거나 가능)
- 프리셋: `커스텀`
- 유형: `MiniParse`

`확인` 클릭

![오버레이 생성 창](./docs/07.png)

### 4-3. 브리지 HTML 연결

URL 오른쪽 `...` 버튼 클릭

![URL 파일 선택 버튼](./docs/09.png)

릴리스 폴더 안의 `overlay/ingest-bridge.html` 선택

![ingest-bridge.html 선택](./docs/08.png)

경로 예시:

```text
file:///C:/Users/사용자/Downloads/ff14-discord-hunt-notify-win-x64-v0.1.0/overlay/ingest-bridge.html
```

### 4-4. 오버레이 켜기

아래 두 항목을 체크합니다.

- `오버레이 표시`: 게임 화면에 오버레이 창이 보입니다. 불필요하면 체크 해제해도 됩니다.
- `오버레이 켜기`: 반드시 체크해야 합니다.

![오버레이 표시 / 켜기 체크](./docs/10.png)

### 4-5. 연결 확인

정상이면 아래와 같이 표시됩니다.

```text
Bridge armed
Waiting for filtered log lines
```

![브리지 연결 화면](./docs/11.png)

---

## 알림 예시

마물을 감지하면 디스코드에 이런 알림이 옵니다.

![디스코드 알림 예시](./docs/12.png)

---

## 문제 해결

### `Local ingest failed` 가 뜨는 경우

브리지가 로컬 서버(`http://127.0.0.1:5059/ingest`)로 보내는 POST가 실패했을 때 뜹니다.

주요 원인:

1. **`start-live.bat`을 안 켰거나, 콘솔창을 닫음**
   프로그램 창이 닫히면 서버도 같이 종료됩니다.
2. **포트/엔드포인트가 다름**
   브리지는 기본적으로 `127.0.0.1:5059/ingest`로 보내는데, 서버가 다른 포트로 떠 있으면 실패합니다.
3. **ACT 오버레이가 예전 폴더를 보고 있음**
   릴리스 폴더를 새로 풀었는데, ACT URL이 이전 `overlay/ingest-bridge.html`을 가리키면 잘못된 endpoint 설정을 쓸 수 있습니다.
4. **5059 포트를 다른 프로그램이 잡고 있음**
   브리지가 접속은 했지만 우리 서버가 아니라서 404나 이상한 응답을 받을 수 있습니다.
5. **`Token mismatch` 또는 `HTTP 401` 이 뜸**
   오버레이가 서버의 토큰을 아직 읽지 못한 상태입니다. 서버를 먼저 켠 뒤 ACT 오버레이 설정에서 `새로고침` 을 누르세요.
   오버레이 URL이 지금 실행 중인 프로그램과 같은 폴더의 `overlay/ingest-bridge.html` 인지도 확인합니다.

### `Bridge connected` 인데 알림이 안 오는 경우

ingest는 성공했지만, 서버가 알림 대상이 아니라고 판단한 경우입니다.

- `no-hunt-match`: 마물 화이트리스트에 없는 몹
- `duplicate`: 이미 최근에 알린 마물 (중복 제한)
- `event-not-enabled`: 해당 이벤트가 비활성화 상태

이 경우 브리지 자체는 정상이며, 설정이나 감지 조건을 확인해야 합니다.

### 점검 방법

PowerShell에서 아래 명령어로 상태를 확인합니다.

```powershell
Invoke-RestMethod 'http://127.0.0.1:5059/health' | ConvertTo-Json -Depth 5
Invoke-RestMethod 'http://127.0.0.1:5059/debug/recent' | ConvertTo-Json -Depth 6
```

해석:

- `/health` 안 열림 → 서버 자체가 안 떠 있음
- `/health` 열림 + 오버레이에 `Local ingest failed` → ACT 오버레이 URL / 포트 / 구버전 폴더 문제
- `/debug/recent`에 이벤트가 보임 → ingest는 성공 중
- `/debug/recent`에 `no-hunt-match`만 뜸 → 브리지는 정상, 감지 조건 문제

---

## 개발자용

아래부터는 구조 설명, 테스트, 개발 메모입니다.

### 동작 흐름

1. OverlayPlugin 커스텀 오버레이가 게임 로그를 수집
2. 로컬 Node 서버가 `03 / 04 / 25 / 40 / 261` 로그를 파싱
3. 마물 테이블과 대조해 A/S급 여부를 판별
4. 월드 좌표를 인게임 맵 좌표로 변환
5. 디스코드 웹훅으로 텍스트 + 지도 핀 이미지를 전송

### 주요 기능

- A급 / S급 BNpcNameID 화이트리스트 기반 감지
- 일반 몹 / NPC를 이용한 테스트 모드
- 디스코드 웹훅 알림
- 지역명 / 맵 좌표 / 월드 좌표 기록
- Dawntrail 6개 지역 공식 지도 배경 합성
- 로컬 디버그 엔드포인트 제공

### 지원 지도

- 오르코 파차
- 코자말루 카
- 야크텔 밀림
- 샬로니 황야
- 헤리티지 파운드
- 리빙 메모리

### 폴더 구조

- `src/server.mjs`: HTTP 서버 엔트리
- `src/lib/parser.mjs`: ACT 로그 파서
- `src/lib/hunts.mjs`: 마물 매칭 로직
- `src/lib/projector.mjs`: 월드 좌표 → 맵 좌표 / 픽셀 좌표 변환
- `src/lib/png-renderer.mjs`: 지도 이미지 렌더링
- `src/lib/discord.mjs`: 디스코드 웹훅 전송
- `overlay/ingest-bridge.html`: OverlayPlugin에서 불러올 커스텀 오버레이
- `config/local.config.example.json`: 실사용 설정 템플릿
- `config/hunts.as-whitelist.json`: A/S급 BNpcNameID 화이트리스트
- `config/tracked-targets.outrunner.json`: 일반 몹 테스트용 예시

### 테스트 방법

시뮬레이션 이벤트:

`/simulate/spawn` 은 `--enable-simulate` 를 붙여 실행했을 때만 열립니다. 실사용 실행(`start-live.bat`, `start-test.bat`)에서는 꺼져 있습니다.

```powershell
node src/server.mjs --config config/example.config.json --hunts config/hunts.sample.json --enable-simulate
```

`/ingest` 와 `/simulate/spawn` 은 `X-Hunt-Token` 헤더(값은 `data/ingest-token.txt`)와 `Content-Type: application/json` 이 있어야 받습니다.

```powershell
$token = (Get-Content data/ingest-token.txt -Raw).Trim()
Invoke-WebRequest http://127.0.0.1:5055/simulate/spawn `
  -Method POST `
  -ContentType 'application/json' `
  -Headers @{ 'X-Hunt-Token' = $token } `
  -InFile samples/simulated_spawn.json
```

일반 몹 테스트 대상: 아웃러너, 네크로시스
→ `config/tracked-targets.outrunner.json`

### 디버그 명령

```powershell
# 상태 확인
powershell -ExecutionPolicy Bypass -File scripts/debug-local-state.ps1

# 플레이어 좌표 확인
powershell -ExecutionPolicy Bypass -File scripts/debug-player.ps1

# 헬스 체크
Invoke-WebRequest http://127.0.0.1:5059/health | Select-Object -Expand Content
```

### 설정 개요

`config/local.config.example.json` 기준:

- `server`: 로컬 서버 주소 / 포트
- `identity`: 감지자 이름, 인스턴스 표시값
- `discord`: 웹훅 설정
- `storage`: 기록 파일 / 이미지 출력 폴더 / 중복 제한 시간
- `parser`: ACT 로그 필드 인덱스
- `maps`: 지도별 좌표 변환 설정

### 마물 감지 방식

`config/hunts.as-whitelist.json` 에 A급 / S급 BNpcNameID 화이트리스트가 들어 있습니다.

실제 디스코드에 표시되는 몹 이름은 고정 테이블이 아니라 **실시간 로그의 `name` 값**을 사용합니다.

### 지도 자산

Dawntrail 공식 지도 배경 다운로드:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/download-official-dawntrail-maps.ps1
```

저장 위치: `maps/official`

### 참고 사항

- 로컬에서 실행되는 구조입니다.
- ACT / OverlayPlugin 옆에서 같이 돌리는 도구입니다.
- `config/local.config.json`, `data/` 등 로컬 민감 정보는 git에서 제외되어 있습니다.
- 로컬 서버는 토큰이 없는 `/ingest` 요청을 거부하고, `/debug/*` 응답에는 CORS 헤더를 붙이지 않습니다. 브라우저에서 열린 다른 웹페이지가 가짜 알림을 보내거나 디버그 정보를 읽지 못하게 하기 위한 것입니다.
