# Slack 알림 전송 (notify-slack)

요약된 증시 유튜브 리포트를 Slack Incoming Webhook으로 전송하는 스킬.

## 사전 조건

- `config/monitor-config.json`의 `slack.webhook_url`이 설정되어 있어야 한다
- 값이 `"PLACEHOLDER"`이거나 비어있으면 이 스킬을 건너뛰고 안내 메시지를 출력한다:
  "⚠️ Slack 미설정: config/monitor-config.json의 slack.webhook_url을 Incoming Webhook URL로 변경해주세요."

## 실행 절차

### 1단계: 설정 확인

`config/monitor-config.json`에서 `slack.webhook_url`을 읽는다.
PLACEHOLDER이면 위 안내 메시지를 출력하고 종료한다.

### 2단계: 메시지 포맷 구성

요약 데이터를 Slack mrkdwn 포맷으로 구성한다:

```
📈 *주식 유튜브 모니터링 리포트* (YYYY-MM-DD HH:MM)

━━━━━━━━━━━━━━━━━━━━
*[채널명] 영상 제목*
• 핵심 내용 1
• 핵심 내용 2
• 핵심 내용 3
📊 종목/시장: 삼성전자, 코스피, ...
📉 전망: 강세/약세/중립 - 근거 설명
🔗 <영상URL|영상 보기>
━━━━━━━━━━━━━━━━━━━━
```

### 3단계: 메시지 전송

Bash에서 curl 명령어를 사용하여 Slack Webhook에 POST 요청을 보낸다:

```bash
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"text": "메시지 내용"}' \
  <webhook_url>
```

- 전체 메시지가 3000자를 초과하면 영상별로 분할하여 여러 번 전송한다
- 각 전송 사이에 1초 간격을 둔다

### 4단계: 결과 보고

```
📨 Slack 전송 결과
━━━━━━━━━━━━━━━━━━━━
전송 성공: N건
전송 실패: M건
```

## 에러 처리

- Webhook URL 형식 오류: 안내 메시지 출력 후 건너뛰기
- 전송 실패 (네트워크 오류): 경고 메시지 출력, 다음 단계(Notion 저장)는 계속 진행
- curl 사용 불가 시: WebFetch 도구로 POST 재시도
