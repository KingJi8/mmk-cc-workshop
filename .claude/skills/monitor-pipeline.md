# 증시 유튜브 모니터링 파이프라인 (monitor-pipeline)

한국 증시 유튜브 채널을 모니터링하고, 신규 영상을 요약하여 Slack과 Notion에 전달하는 전체 파이프라인 오케스트레이터.

이 스킬은 다른 스킬들을 순서대로 실행한다. `/loop 1h /monitor-pipeline`으로 1시간마다 자동 실행할 수 있다.

## 실행 절차

시작 시 현재 시간을 기록한다: "🕐 모니터링 시작: YYYY-MM-DD HH:MM"

### Step 1: 신규 영상 발견

`.claude/skills/fetch-new-videos.md` 스킬의 절차를 따른다:
1. `config/monitor-config.json`에서 활성화된 채널 목록을 읽는다
2. 각 채널의 YouTube RSS 피드를 WebFetch로 가져온다
   - URL: `https://www.youtube.com/feeds/videos.xml?channel_id={channel_id}`
   - 프롬프트: "이 YouTube RSS 피드에서 각 영상의 videoId, title, published 날짜를 JSON 배열로 추출해줘. 형식: [{\"video_id\": \"...\", \"title\": \"...\", \"published\": \"...\"}]"
3. `data/processed_videos.json`을 읽어 이미 처리된 영상을 제외한다
   - 파일이 없으면 `{"processed": {}, "last_run": null}`로 시작한다

새 영상이 0개이면 "✅ 새로운 영상이 없습니다."를 출력하고 **종료**한다.

### Step 2: 영상 필터링

`.claude/skills/filter-videos.md` 스킬의 절차를 따른다:
1. `config/monitor-config.json`의 `filter` 설정을 읽는다
2. 제외 키워드(`#shorts`, `shorts`, `라이브`, `LIVE`)가 제목에 포함된 영상 제외
3. `max_age_hours`(기본 24시간)보다 오래된 영상 제외
4. `mmk youtube videotype <url>`로 Shorts 여부 확인하여 제외

필터링 후 영상이 0개이면 "✅ 필터를 통과한 영상이 없습니다."를 출력하고 **종료**한다.

### Step 3: 자막 추출 및 요약

`.claude/skills/summarize-video.md` 스킬의 절차를 따른다:
1. 각 영상에 대해 `mmk youtube transcript <url>` 실행
   - 실패 시 `--format json`으로 재시도
   - 둘 다 실패하면 "자막 없음"으로 표시
2. 자막이 15000자 초과 시 잘라내기
3. 각 영상에 대해 한국어 요약 생성:
   - **핵심 내용** (3~5개 불릿)
   - **언급된 종목/시장**
   - **시장 전망** (강세/약세/중립 + 근거)
   - **리스크 요인**

### Step 4: Slack 알림

`.claude/skills/notify-slack.md` 스킬의 절차를 따른다:
1. `config/monitor-config.json`의 `slack.webhook_url` 확인
2. `PLACEHOLDER`이면 스킵하고 "⚠️ Slack 미설정" 출력
3. 설정되어 있으면 Slack mrkdwn 포맷으로 요약 메시지 구성 후 curl로 POST 전송
4. 3000자 초과 시 영상별 분할 전송

### Step 5: Notion 저장

`.claude/skills/save-to-notion.md` 스킬의 절차를 따른다:
1. `config/monitor-config.json`의 `notion.database_id` 확인
2. `PLACEHOLDER`이면 스킵하고 "⚠️ Notion 미설정" 출력
3. 설정되어 있으면 Notion MCP `notion-fetch`로 DB 스키마 확인
4. Notion MCP `notion-create-pages`로 각 영상 페이지 생성

### Step 6: 상태 업데이트

처리 완료된 영상 ID를 `data/processed_videos.json`에 기록한다:

```json
{
  "processed": {
    "VIDEO_ID": {
      "title": "영상 제목",
      "channel": "채널명",
      "processed_at": "2026-04-09T07:00:00",
      "had_transcript": true
    }
  },
  "last_run": "2026-04-09T07:00:00"
}
```

또한 7일 이상 지난 기록은 자동으로 삭제하여 파일 크기를 관리한다.

### Step 7: 최종 리포트

```
📋 모니터링 리포트
━━━━━━━━━━━━━━━━━━━━
🕐 실행 시간: YYYY-MM-DD HH:MM
📡 체크한 채널: N개
🆕 발견된 신규 영상: N개
🔍 필터링 후 영상: M개
📝 자막 추출 성공: X/M개
📨 Slack: 전송완료 / 미설정 / 실패
💾 Notion: 저장완료 / 미설정 / 실패
━━━━━━━━━━━━━━━━━━━━
```

## 에러 처리

- 각 단계 실패 시 해당 단계를 건너뛰고 다음 단계로 진행한다
- 설정 파일이 없으면: "❌ config/monitor-config.json 파일이 없습니다. 설정 파일을 먼저 생성해주세요." 출력 후 종료
- Slack/Notion이 PLACEHOLDER인 경우는 에러가 아니라 정상적인 스킵이다
- 상태 파일 쓰기 실패: 경고 메시지 출력 (다음 실행에서 중복 처리될 수 있음을 안내)
