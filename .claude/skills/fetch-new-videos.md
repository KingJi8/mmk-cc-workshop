# 신규 영상 발견 (fetch-new-videos)

YouTube 채널들의 RSS 피드에서 새로운 영상을 발견하는 스킬.

## 실행 절차

### 1단계: 설정 파일 읽기

`config/monitor-config.json` 파일을 읽어서 `channels` 배열에서 `enabled: true`인 채널 목록을 가져온다.

### 2단계: 처리 완료 상태 읽기

`data/processed_videos.json` 파일을 읽는다. 파일이 없으면 빈 상태로 시작한다:
```json
{"processed": {}, "last_run": null}
```

### 3단계: 각 채널의 RSS 피드 가져오기

활성화된 각 채널에 대해 WebFetch 도구를 사용하여 RSS 피드를 가져온다:

- URL: `https://www.youtube.com/feeds/videos.xml?channel_id={channel_id}`
- 프롬프트: "이 YouTube RSS 피드에서 각 영상의 videoId, title, published 날짜를 JSON 배열로 추출해줘. 형식: [{\"video_id\": \"...\", \"title\": \"...\", \"published\": \"...\"}]"

각 채널의 RSS 피드에서 다음 정보를 추출한다:
- `video_id`: `<yt:videoId>` 태그 값
- `title`: `<title>` 태그 값
- `published`: `<published>` 태그 값 (ISO 8601)
- `url`: `https://www.youtube.com/watch?v={video_id}`
- `channel_name`: 설정 파일의 `name` 값
- `channel_id`: 설정 파일의 `channel_id` 값

### 4단계: 이미 처리된 영상 제외

`data/processed_videos.json`의 `processed` 객체에 있는 video_id를 가진 영상은 제외한다.

### 5단계: 결과 출력

새로운 영상 목록을 사용자에게 보여준다:

```
📡 신규 영상 발견 결과
━━━━━━━━━━━━━━━━━━━━
채널 체크: N개
신규 영상: N개

[채널명] 영상 제목
📅 업로드: YYYY-MM-DD HH:MM
🔗 https://www.youtube.com/watch?v=...
```

## 에러 처리

- RSS 피드 가져오기 실패: 해당 채널을 건너뛰고 경고 메시지 출력 후 다음 채널 진행
- 활성화된 채널이 없으면: "활성화된 채널이 없습니다. config/monitor-config.json을 확인하세요." 출력
- 상태 파일 손상 시: 빈 상태로 초기화하여 진행
