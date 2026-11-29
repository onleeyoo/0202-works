# 0202 Desk

유정PD 전용 작업대 (Trello식 보드). 정적 페이지 하나(`index.html`) + Supabase.

- 탭: 할 일 · 매출관리 · SNS 운영(블로그/릴스/유튜브) · 가계부
- 저장: Supabase 프로젝트 `0202transition-stats` 의 `public.desk_items` (user_id, coll, id, data jsonb)
  - coll: `tasks` | `sales` | `sns` | `ledger`
  - RLS: 본인 행만, 그리고 `public.desk_owner`에 등록된 계정만 읽기·쓰기
- 로그인: Supabase 이메일+비밀번호

## 카드 데이터 모양 (data jsonb)
- tasks: title, col(todo|doing|review|done), tag, note, due, checks[{t,done}], order
- sales: title, client, kind, amount(공급가 원), date, col(quote|doing|billed|paid), memo, order
- sns: title, channel(blog|reels|youtube), col(idea|prep|make|review|upload|done), date, next, draft, link, views, order
- ledger: date, type(in|out), cat, amount, memo, created
