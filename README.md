# 0202 Desk

유정PD 전용 작업대 (Trello식 보드). 정적 페이지 하나(`index.html`) + Supabase.

- 탭: 할 일 · 매출관리 · SNS 운영(블로그/릴스/유튜브) · 업무일지 · 가계부
- 저장: Supabase 프로젝트 `0202transition-stats` 의 `public.desk_items` (user_id, coll, id, data jsonb)
  - coll: `tasks` | `sales` | `sns` | `ledger` | `journal`
  - RLS: 본인 행만, 그리고 `public.desk_owner`에 등록된 계정만 읽기·쓰기
- 로그인: Supabase 이메일+비밀번호

## 카드 데이터 모양 (data jsonb)
- tasks: title, col(todo|doing|review|done), tag, note, due, checks[{t,done}], order
- sales: title, client, kind, amount(공급가 원), date, col(quote|doing|billed|paid), memo, order
- sns: title, channel(blog|reels|youtube), col(idea|prep|make|review|upload|done), date, next, draft, link, views, order
- ledger: date, type(in|out), cat, amount, memo, created
- journal (id = YYYY-MM-DD): summary, done[{project,text}], decisions[], issues[], next[{project,text}], chats[{title,url}], memo(직접 쓴 메모 — 자동 작성 때 덮어쓰지 않기), source(claude|me)
  - 매일 밤 예약 작업이 그날 클로드 대화를 읽고 upsert. memo는 기존 값 유지.
