# 유지할 기능 — Wagtail 8.1 · Django 6 · Python 3.12 로 올리는 동안

`notes/request.md`의 「유지할 기능」 8개를 뼈대로 하고, 현재 코드(Wagtail 2.16 · Django 4.0)를 실행 중인 서버(`127.0.0.1:8040`)에서 하나씩 해 본 결과를 붙였다.
**실제로 그렇게 동작한 줄만** 남겼다. 괄호 안의 값은 올리기 전 기준값이므로 올린 뒤 같은 값이 나와야 한다.
확인 방법: HTTP 요청, DB 조회, 헤드리스 Chrome 클릭 (확인일 2026-12-14).

## 1. 메뉴 — 홈과 위 메뉴로 모든 화면에 간다. 좁은 화면에서는 ☰ 단추로 메뉴가 열린다
- [x] 로고(`/`)가 홈으로 연결된다.
- [x] 상단 메뉴가 Breads → Locations → Blog → Gallery → Contact Us → About 순서로 나오고, 각 링크가 해당 화면으로 간다.
- [x] 현재 섹션의 메뉴가 강조된다. (`/breads/` → `presentation breads active`)
- [x] 400px 폭에서 메뉴는 닫혀 있고 ☰만 보인다. 클릭하면 메뉴 6개가 모두 열리고(`aria-expanded=true`), 다시 클릭하면 닫힌다.
- [x] 1280px 폭에서는 ☰ 없이 메뉴가 항상 보인다.
- [x] 헤더에 검색창이 있고, 푸터 문구가 나온다.
- [x] 없는 주소는 404 화면이 나온다.
- [x] `/sitemap.xml`이 200이고 페이지 30개를 담는다.

## 2. 블로그 — 글 목록의 순서가 그대로이고, 태그를 누르면 그 태그의 글만 남는다
- [x] 글 목록이 발행일 내림차순이다.
  Icelandic Baking Show(3/21) → Desserts with Benefits(2/24) → Bread and Circuses(2/14) → Joy of (Baking) Soda(2/8) → Sliced Bread(2/2) → Tracking Wild Yeast(1/12)
- [x] 목록 상단에 태그 8개(baking, dessert, fermentation, fire, grain, sandwich, soda, yeast)가 정렬되어 나온다.
- [x] `/blog/tags/yeast/` → yeast 글 3건(Tracking Wild Yeast, Bread and Circuses, Joy of (Baking) Soda)만 남고 "Viewing all blog posts by yeast"가 뜬다.
- [x] `/blog/tags/dessert/` → 1건(Desserts with Benefits)만 남는다.
- [x] 없는 태그는 `/blog/`로 리다이렉트되고 "There are no blog posts tagged with …" 메시지가 뜬다. `/blog/tags/`도 `/blog/`로 간다.
- [x] 글 상세에 태그 버튼이 나오고 누르면 태그 목록으로 간다. (Tracking Wild Yeast → yeast, fermentation)

## 3. 빵 — 빵마다 원산지와 종류가 보인다
- [x] 목록에 빵 11개가 나오고 카드마다 Origin과 Type이 있다.
  (Bolani = Afghanistan / Flatbread, Black bread = Scandinavia / Rye bread, Bhakri = India·Pakistan / Unleavened Flatbread)
- [x] 상세에도 원산지와 종류가 나온다. (Anpan = Japan / Sweet bun)
- [x] `?page=2`, `?page=abc`, `?page=999`가 오류 없이 200으로 응답한다.

## 4. 매장 — 영업시간과 영업 상태 문구가 보인다
- [x] 목록 1개와 상세 6개(London, New York, Reykjavik, Höfn, Akranes, Wellington)가 열린다.
- [x] 상세에 요일별 영업시간과 휴무가 나온다. (London: MON 6 a.m. - 8 p.m., FRI Closed, SUN 9 a.m. - noon)
- [x] 영업 상태가 시각에 따라 바뀐다.
  월요일 17:03에는 6곳 모두 "This location is currently open"이 나온다.
  `is_open()`을 시각만 바꿔 호출하면 월요일 03:00과 금요일 12:00(London 휴무)에서 닫힘이 나온다. 닫힘 문구는 화면이 아니라 반환값으로 확인했다.
- [x] 상세에 Google Maps 스크립트가 들어간다.

## 5. 검색 — 검색하면 맞는 글 · 빵 · 매장이 나온다
- [x] `q=bread` → 빵 2건(Bagel, Black bread) + 글 4건.
- [x] `q=Iceland` → 매장 6곳 + 글 1건. `q=yeast` → 글 1건. `q=Cupcake` → 매장 3곳.
- [x] 결과마다 "Blog post:", "Location:", "Bread" 라벨이 붙는다.
- [x] 결과가 없으면 "No results found", 검색어가 비면 "You didn't search for anything!"이 나온다.
- [x] 헤더 검색창의 `/search?q=` 요청이 `/search/?q=`로 301 리다이렉트된다.
- [x] 검색어 통계가 기록된다. (`bread` 12건)

## 6. 문의 — 문의를 보내면 감사 화면이 뜬다
- [x] 필드 5개(Subject, Your Name, Your Email, Purpose, Body)가 있고 Purpose는 Comment · Question · Feedback 중에서 고른다.
- [x] 필수 값을 비우면 "This field is required."가 나오고 감사 화면은 뜨지 않는다.
- [x] CSRF 토큰이 없으면 403이다.
- [x] 정상 제출하면 "Thanks! We've received your message and will get back to you shortly."가 나온다.
- [x] 제출 데이터가 DB(`FormSubmission`)에 저장되고, 메일 내용이 서버 콘솔에 출력된다. (`EMAIL_BACKEND`=console)
- 확인용 제출은 삭제했다. 원래 1건만 남아 있다.

## 7. 외부 연동 API — /api/v2/pages/ 응답의 항목 이름과 값이 그대로다
- [x] `/api/v2/pages/`, `/images/`, `/documents/`가 모두 200이다. (페이지 30건, 이미지 37건, 문서 0건)
- [x] 페이지 목록 항목의 이름: `id`, `title`, `meta`. `meta` 안은 `type`, `detail_url`, `html_url`, `slug`, `first_published_at`, `locale`.
- [x] `detail_url`·`html_url`의 호스트는 `127.0.0.1:8000`이다. 사이트 설정 값이라 접속 포트와 무관하다.
- [x] 상세 `/pages/34/`는 `show_in_menus`, `seo_title`, `search_description`, `alias_of`, `parent`가 더해진다.
- [x] 필터가 동작한다. `type=breads.BreadPage` → 11건, `slug=anpan` → id 35, `search=yeast` → Tracking Wild Yeast, `order=-title`, `limit`, `offset`.
- [x] `limit`이 20을 넘으면 400 "limit cannot be higher than 20".
- [x] `fields=origin,bread_type`은 400 "unknown fields"다. 이 프로젝트는 `api_fields`를 지정하지 않았다.
- [x] 이미지 항목에 `download_url`(`/media/original_images/…`)과 `tags`가 있다.

## 8. 데이터 — DB의 페이지와 이미지가 그대로다
- [x] 기준값: 페이지 30개(빵 11 · 글 6 · 매장 6 포함), 이미지 37개, 문서 0개, 폼 제출 1건.
- [x] 홈, 갤러리, 글, 빵, About의 이미지가 모두 열린다. (`/media/` 이미지, 깨진 것 0)
- [x] 홈에 "Our most excellent bread"와 Breads · Locations · Blog 영역, 최근 글 6건이 나온다.
- [x] 본문 블록(문단 · 이미지)과 브레드크럼이 나온다.

## 목록에서 뺀 것 (해 볼 수 없었거나 하지 않았다)
| 뺀 항목 | 이유 |
|---|---|
| 하위 메뉴 드롭다운 | 현재 데이터에 하위 메뉴가 있는 항목이 없다. |
| 빵 12개 · 검색 10건 단위로 나뉨 | 빵 11개, 검색 최대 7건이라 나뉘지 않는다. 검색 템플릿에는 페이지 링크도 없다. |
| 비공개 글이 목록 · 검색에서 빠짐 | 확인하려면 데이터를 바꿔야 해서 하지 않았다. |
| 갤러리 모음, 사이드 메뉴, 목차 메뉴의 내용 | 이번에는 보지 않았다. 갤러리 이미지 11개가 열리는 것만 확인했다. |
| 실제 메일 발송 | 개발 환경이 console 방식이다. |

## 올릴 때 조심할 점 (확인 중 발견)
- 태그별 글 목록은 날짜순이 아니다. `yeast`에서 Tracking Wild Yeast → Bread and Circuses → Joy of (Baking) Soda 순이다. 올린 뒤에도 이 현재 순서와 비교한다.
- API는 `api_fields` 없이 Wagtail 기본 응답이 곧 계약이다. 버전이 바뀌면 기본 필드가 달라질 수 있으니 7번 값을 그대로 비교한다.
- 영업 상태는 서버 시각(`datetime.now()`)에 의존하므로 시간대 설정이 바뀌면 결과가 달라질 수 있다.
