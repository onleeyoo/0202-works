# 0202 Desk

주소: https://desk.0202production.com (GitHub Pages + CNAME, DNS는 아임웹 도메인 레코드에서 desk → onleeyoo.github.io)

유정PD 전용 작업대 (Trello식 보드). 정적 페이지 하나(`index.html`) + Supabase.

- 탭: 할 일 · 매출관리 · SNS 운영(블로그/릴스/유튜브) · 업무일지 · 가계부
- 저장: Supabase 프로젝트 `0202transition-stats` 의 `public.desk_items` (user_id, coll, id, data jsonb)
  - coll: `tasks` | `sales` | `sns` | `ledger` | `journal` | `expense` | `worker` | `program` | `client` | `wedding` | `goals`
  - RLS: 본인 행만, 그리고 `public.desk_owner`에 등록된 계정만 읽기·쓰기
- 로그인: Supabase 이메일+비밀번호

## 카드 데이터 모양 (data jsonb)
- tasks: title, col(todo|doing|review|done), tag, note, due, checks[{t,done}], order
- sales(수입): title, client, kind, tax(세금계산서|원천징수|포인트|기타(현금)), amount(통장에 실제 들어오는 금액: 세금계산서는 VAT 포함, 원천징수는 3.3% 뗀 뒤), paid(bool), date(입금일 — 이 날짜의 달에 자동 집계), status, memo
- 매출관리는 장부 두 개(`salesBook`): 현금흐름(cash)은 입금일·payMonth 기준에 외주비는 실지급액(netPay), 손익(pl)은 작업한 달 기준(`workMonths`, `workStats`): sales는 workMonth → 제목의 월 → 메모의 "YYYY.MM 정산" → 연결된 외주비 wm → 입금일의 달(화면에 "작업월 추정" 표시), expense는 wm → payMonth. 남는 돈 = 계약 비용(VAT 제외) − 외주 지출. VAT는 tax가 세금계산서인 건만 뺌(exVAT), 나머지는 amount 그대로. "미입금"은 현금흐름, 작업자 계좌는 프로젝트 DB → 작업자에 있음
- expense(외주·지출): title, worker, type, tax, amount, sent(bool), date(지출일), project(연결된 sales id), memo, wm(원천징수 월), dateGuess(노션에 지출일이 없어 그 달 1일로 넣은 것)
  - 2026-11-29 노션 '공이공이 매출 관리'(PROJECT DB 176건, 외주/지출 DB 215건)에서 이관. 월별 수입 DB는 없앰
- sns: 콘텐츠 1개 = 카드 1장. 업로드 후에도 카드에 원고가 남아서 원고 보관함 역할까지 함
  - brand(pd 유정PD | bok 복쩡이의 세계쩡복 | only 온니유쀼) — 계정별 메뉴로 나뉨. bok·only는 블로그만
  - title, channel(reels|carousel|threads|blog|youtube|etc), topic(주제: 0202Transition, AI 활용, 채널 이야기, 여행…)
  - col(idea 아이디어 | prep 기획·대본 | make 촬영·제작 | review 검수 | upload 업로드 예정 | done 업로드 완료)
  - next(다음 할 일), date(업로드일), dm(댓글 키워드), link, result(성과 메모), hold(보류·폐기 → 보드에서 숨김), order
  - docs: plan(기획) · script(대본) · slides(캐러셀 장표) · caption(캡션·본문) · srt(자막) · blog(블로그 원고)
    - 채널별로 보이는 칸: 릴스·유튜브 = 기획/대본/캡션/자막, 캐러셀 = 기획/장표/캡션, 스레드 = 기획/본문, 블로그 = 기획/원고
  - notion: 옮겨 온 노션 페이지 주소 (2026-11-29 이관)
- ledger: date, type(in|out), cat, amount, memo, created
- journal (id = YYYY-MM-DD): summary, done[{project,text}], decisions[], issues[], next[{project,text}], chats[{title,url}], memo(직접 쓴 메모 — 자동 작성 때 덮어쓰지 않기), source(claude|me)
  - 매일 밤 예약 작업이 그날 클로드 대화를 읽고 upsert. memo는 기존 값 유지.

## 화면 구성 (2026-11-30 개편)

- ~~오늘~~: 2026-12-05 메뉴에서 삭제 (renderHomeToday 코드는 남아 있음)
- **할 일** (첫 화면, 종 아이콘도 여기로): 달력(드래그로 날짜 이동, 끝낸 일 숨기기)·보드. 필터에서 '보관한 일' 보기
  - '오래 밀린 일 N' 탭: 기한이 2주 넘게 지난 일을 오늘로·체크·보관·모두 보관 (예전 오늘 화면의 정리 기능을 옮김)
- 메뉴 묶음: 할 일 / 업무 / 기록(업무일지, 만다라트) / 개인(가계부, 결혼준비)
  - 업무 = 콘텐츠(콘텐츠 리스트, 콘텐츠 달력) · 유정PD(프로그램, 콘텐츠) · 복쩡이(블로그 글, 블로그 협찬) · 온니유쀼 · 매출관리
  - 모바일 하단은 콘텐츠·프로그램 두 개로 줄이고, 계정은 콘텐츠 화면 위에서 고름
- ⌘K 검색: 제목·메모 외에 SNS 주제·댓글 키워드·원고(docs)까지 찾음
- **챙길 것** (2026-12-25): 대시보드 맨 위 `ckItems()`. 규칙으로만 찾음(AI 호출 없음)
  - 돈: 끝낸 외주·폴킴·컨설팅 일이 매출에 없음(`ckSale`, 다달이 정산하는 거래처는 달 단위), 매출 없는 협업 콘텐츠, 지난 입금 예정일, 현금영수증, 안 보낸 외주비
  - 콘텐츠·배포: 올릴 차례, 오래 안 올린 계정, 알리는 콘텐츠가 없는 업데이트, 배포 할 일 / 개발·버그: 버그 할 일, 프로그램 소개의 '남은 문제·구현 필요'
  - 할 일을 완료하면 `ckAsk`가 바로 "매출에 추가할까요?"를 물음. 넘긴 항목은 program/_ctskip.ck
- **외주 안 거래처** (2026-12-25): tasks.client = 이마트·오위스·스킨즈… (표시는 `외주-이마트`). 비어 있으면 제목에서 찾음(`CLIENTS`, `clientOf`). 필터 값은 `외주/이마트`
- **콘텐츠 리스트와 유정PD 콘텐츠 역할 나누기** (2026-12-25): 콘텐츠 리스트(content)는 모든 계정을 한 줄씩 보는 표(`ctListHTML`: 제목·계정·채널·방향성·날짜, 단계 칩 `ctF.s`, 채널 `ctF.lc`)와 먼저 할 것. 유정PD 콘텐츠(pd)는 단계 보드 + 방향성별 올린 것(`o.group`). 방향성 칩은 pd에만 있음
- **콘텐츠 화면** (2026-12-24): `renderContent` 하나를 content(전체)·pd·bok·only 탭이 같이 씀
  - 채널 칩: 전체는 같은 제목의 채널별 카드를 한 장으로 묶고, 채널을 고르면 그 채널만 보임
  - 먼저 할 것(`ctFirst`): 1순위(`pri`=1) → 날짜 급한 것(date, next 속 M/D, 연결된 할 일 due) → 업로드만 남은 것 → 검수·제작·기획. next에 기다리기·대기·보류가 있으면 뺌
  - 올렸어요: 올린 날을 골라 col=done, date 저장
  - 올린 것(`ctDoneHTML`): 최근에 올린 순서로 썸네일·날짜·채널별 ✓/아직. 카드가 없는 글도 같이 보이고, 하루가 지나도 맞는 카드가 없으면 새 카드(id `up…`)를 만듦. 지운 카드는 `_ctskip`에 남겨 다시 만들지 않음
  - 스레드는 우선이 아님(2026-12-25): 스레드만 있는 콘텐츠는 리스트 오른쪽 좁은 칸(`.ct-ts`), 릴스 등 메인이 있으면 왼쪽 표. 먼저 할 것에서도 1순위가 아니면 뒤로(`isTh`)
  - 포인트 가이드북 새로고침(`gdHTML`)은 온니유쀼와 결혼준비 두 곳에 있음. 결혼준비는 탭 줄 버튼 → 리뷰·포인트 탭에서 결과 표시
  - 순위(`pri` 1~3, 없으면 빈 값): 리스트·보드 카드·카드 창에서 고름. 단계 안에서 1→2→3→없음 순으로 정렬(`priOf`). 예전 star:true는 1순위로 봄
  - 방향성(`kind`): plugin 플러그인 공유 / tip 꿀팁 공유 / meme 밈 / talk 내 이야기 / collab 협업. 유정PD 콘텐츠만
  - 자동 체크(`igMatch`): 최근 30일 인스타 게시물에 댓글 키워드(dm)가 따옴표로 들어 있거나 카드의 캡션과 거의 같으면, 맞는 카드가 하나일 때 완료로 바꿈
  - 유튜브·블로그 자동 체크(`fdPairs`): `desk_feed`에 모인 새 글의 제목이 카드와 거의 같으면 완료로, 릴스 캡션과 같으면 그 릴스의 '쇼츠 올림'으로 바꿈
    - `desk_feed`: Supabase cron이 매시 9분에 공개 RSS(유튜브 채널, 네이버 블로그 bokjjeong)를 요청하고 11분에 저장. 주소와 마지막 성공 시각은 `desk_feed_req`
    - 스레드는 뮤즈(Meta AI)가 보냄: 콘텐츠 달력의 '뮤즈 연결' → Supabase 함수 `desk-muse`(MCP). 콘텐츠 카드는 보기 전용, 쓰기는 `report_threads_posts`뿐. 키는 해시만 `desk_muse`에 저장
- 온니유쀼 > 다이렉트 포인트 가이드북 `새로고침`: `desk-guide` 함수(본인 로그인만)가 guide.directwed.co.kr를 읽어 오고, 화면(`gdDiff`)이 `wedding/guide`와 비교해 바뀐 항목만 저장. 아직 안 받은(`later`/`can`) 연결 항목은 금액이 그대로 맞을 때만 같이 고침. 한 페이지라도 실패하면 아무것도 안 바꿈
- 복쩡이 > 블로그 협찬(탭 `spon`, coll `sponsor`): st = rec 추천 → go 신청해줘 → applied 신청함 → won 선정 / lost 미선정, skip 안 함. 선정되면 `글 만들기`로 복쩡이 블로그 카드 생성(snsId). 버드는 `desk-bird` 함수(MCP, 키는 `desk_bird` 표에 해시만)로 이 목록만 읽고 추천 추가·신청 결과 기록. 지우기는 화면에서만
- 할 일: 날짜 없는 일을 완료하면 due = 완료한 날(dueAuto), 완료를 풀면 다시 날짜 없음
- 할 일 카테고리 자동(`autoCat`): 제목으로 tag·program을 채우고 tagAuto=true. 직접 고르면 tagAuto=false라 안 건드림. 규칙은 AC_PROG(프로그램), AC_TAG(거래처·브랜드), 나머지는 지난 할 일 단어로 학습. 카테고리는 외주·폴킴·복쩡·유정PD·공이공이 프로덕션·콘텐츠공장·웨이비스냅·웨딩·일상만 쓰고 거래처 이름은 제목에
- 저장(`putDiff`): 있던 카드는 서버 최신 내용에 바뀐 칸만 얹음. 오래 열어둔 화면이 다른 곳에서 고친 내용을 되돌리지 않게
    - 블로그 카테고리로 계정을 나눔: 유정PD_ = 유정PD, 결혼 = 온니유쀼, 나머지 = 복쩡이
  - 업로드 예정 카드에 지난 날짜를 적으면 완료로 바꿈
  - 온니유쀼(`wIdeas`): 결혼준비 일정(t)·후기 포인트(v)에서 글감을 뽑음. 만든 카드는 wid로 연결
  - 숨긴 항목은 program/_ctskip {ig:[], w:[]}
- **프로그램 화면**: 목록(projects 탭) · 흐름 · 보드(sns 탭, snsView)
- 업무일지: 일지가 없는 날도 끝낸 할 일(doneAt)·올린 콘텐츠(date)를 보여줌
- **프로젝트 / 매출관리 / 업무일지 / 가계부**
- 색 규칙: 흰색·연회색, 주요 버튼은 검정(다크는 흰색), 보라는 그래프에만. 여백은 좌우 32·칸 사이 20·칸 안 24, 굵기 500 (index.html의 '전체 화면 공통 여백'). 빨강=밀림·지출, 초록=완료·수입. 프로젝트 라벨만 색 점.
- tasks 추가 필드: `archived`(보관), `doneAt`(완료한 날, 완료 처리 때 자동)

## 유정PD › 프로그램 › 흐름 (2026-12-11 추가)

- 유정PD 탭의 첫 화면. 프로젝트 하나를 골라, 지나온 일을 왼쪽부터 날짜순 노드로 잇고 오른쪽 끝에 '지금 · 다음' 칸
- 노드 출처: 완료한 할 일(doneAt, 없으면 due) · 업로드한 콘텐츠(date) · 업무일지(JMATCH로, 직접 추가한 프로젝트는 이름으로 찾은 줄, 같은 날 비슷한 제목은 하나만) · program.flow.items
- 남은 할 일·콘텐츠는 '지금 · 다음' 칸에 마감일순. 마감 지난 건 빨강
- program 문서의 선택 필드 `flow`:
  - phases[{name, from:"YYYY-MM-DD"}] — 있으면 이 구간 이름으로 묶음. 없으면 달마다 묶음
  - items[{date, t, kind(제작|배포|운영|기록…), src(예: 노션), note, st(done|issue)}] — 할 일에 없는 지난 기록을 직접 더할 때
- 확대·축소(−/+)와 고른 프로젝트는 이 브라우저에 기억 (desk-flowz, desk-flowp)

## 만다라트 (2026-12-05 추가, 12-23 목표 카드 형식에서 되돌림)

- 기록 › 만다라트 탭 (모바일 하단 '목표'). coll `goals`, id = 연도(예: `2027`)
- data: year, wish, center, date, themes[8]{name, items[], done[], key[]} — themes 순서는 바깥 블록 위치(좌상→우하, 가운데 제외). items는 8개 넘어도 됨(2열로 줄이 늘어남), done·key는 items와 같은 순번
- 화면(2026-12-28 개편): 얇은 선으로 이어진 표 한 장, 가운데 검은 주제 묶음, 주제마다 가운데에 검은 이름표. CSS는 `.gx`
- 칸 누르면 달성 체크(초록), 열쇠를 누르면 핵심 목표 표시, '편집'에서 글을 고치거나 '칸 추가'. notes(표 아래 메모)는 없애고 칸으로 옮김
- `cats`는 분야별 카드 형식(12-05~12-23) 때 데이터 백업. 화면에서는 안 씀

## 대시보드 (2026-12-23 추가)

- 메뉴 맨 위 대시보드 탭(#dash). 따로 만든 작업 페이지를 블록으로 모아 두고, 누르면 새 탭에서 열림
- 블록 목록은 `program` 컬렉션의 `_menu` 행: sections[{name, items[{icon, t, d, url}]}] — 이 행만 고치면 코드 수정 없이 반영. 저장소가 공개라 주소는 코드에 넣지 않음
