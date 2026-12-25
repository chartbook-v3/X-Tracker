# X-Tracker

글로벌 빅테크·AI·반도체·매크로 주요 인사 및 핵심 기관 65개 계정의 X(트위터) 실시간 게시글을 24시간 감시해 텔레그램 채널(`@chartbookx`)로 전송하는 전용 봇입니다.

## 주요 기능
- 고빈도 핵심 인물·기관 단독 쿼리 및 2~3인 소그룹 총 39개 쿼리 분할 수집 (`when:2h` / 저빈도 `when:1d` 병행)
- 핵심 기술·시장 발언을 포함한 45자 이상 `@` 답글 선택 허용, 빈 리포스트·잡담 차단 및 특정 공식 계정 메인 게시물 전용 필터 지원
- X Snowflake Status ID 기반 정확한 UTC 발행시각 및 작성자 핸들 1:1 실증 검증
- Gemini Flash 한국어 완역 + 무료 Google Translate 자동 폴백
- GitHub Actions 24시간 Zero-Lag 릴레이 및 `sent_history.json` 원격 병합 동기화
