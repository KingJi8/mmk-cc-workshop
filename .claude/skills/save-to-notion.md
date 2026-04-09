# Notion 데이터베이스 저장 (save-to-notion)

요약된 증시 유튜브 데이터를 Notion 데이터베이스에 저장하는 스킬.
Notion MCP 도구를 사용한다.

## 사전 조건

- `config/monitor-config.json`의 `notion.database_id`가 설정되어 있어야 한다
- 값이 `"PLACEHOLDER"`이거나 비어있으면 이 스킬을 건너뛰고 안내 메시지를 출력한다:
  "⚠️ Notion 미설정: config/monitor-config.json의 notion.database_id를 Notion 데이터베이스 ID로 변경해주세요."

## 실행 절차

### 1단계: 설정 확인

`config/monitor-config.json`에서 `notion.database_id`를 읽는다.
PLACEHOLDER이면 위 안내 메시지를 출력하고 종료한다.

### 2단계: 데이터베이스 스키마 확인

Notion MCP `notion-fetch` 도구로 데이터베이스 정보를 가져온다:
- `url` 파라미터: `https://www.notion.so/{database_id}` 형식으로 요청
- 응답에서 데이터베이스의 속성(property) 이름과 타입을 파악한다

### 3단계: 데이터베이스가 없는 경우 생성 안내

데이터베이스를 찾을 수 없으면 다음을 안내한다:
"Notion 데이터베이스를 찾을 수 없습니다. 다음 속성을 가진 데이터베이스를 생성해주세요:"
- 제목 (Title): 영상 제목
- 채널 (Select): 채널명
- URL (URL): 영상 링크
- 업로드일 (Date): 영상 업로드 날짜
- 전망 (Select): 강세/약세/중립
- 요약 (Rich Text): 요약 내용

### 4단계: 각 영상 데이터 저장

각 영상에 대해 Notion MCP `notion-create-pages` 도구를 사용하여 페이지를 생성한다.

데이터베이스 스키마에 맞춰 속성을 매핑한다:
- **제목 속성** (Title 타입) → 영상 제목
- **채널 속성** (Select 타입) → 채널명
- **URL 속성** (URL 타입) → 영상 URL
- **날짜 속성** (Date 타입) → 업로드 날짜
- **전망 속성** (Select 타입) → "강세" / "약세" / "중립"

페이지 본문(content)에는 전체 요약을 Markdown 형식으로 작성한다:
```markdown
## 핵심 내용
- 포인트 1
- 포인트 2

## 언급된 종목/시장
- 종목 목록

## 시장 전망
- 전망 내용

## 리스크 요인
- 리스크 목록
```

### 5단계: 결과 보고

```
💾 Notion 저장 결과
━━━━━━━━━━━━━━━━━━━━
저장 성공: N건
저장 실패: M건
```

## 에러 처리

- Notion MCP 도구 사용 불가: 안내 메시지 출력 후 건너뛰기
- 데이터베이스 ID 오류: "Notion 데이터베이스 ID를 확인해주세요." 메시지 출력
- 개별 페이지 생성 실패: 해당 영상 경고 출력, 나머지 영상은 계속 저장
- 속성명 불일치: 스키마에서 가장 유사한 속성에 자동 매핑 시도
