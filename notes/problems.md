# 문제 기록 (초안) — Wagtail 8.1 · Django 6 · Python 3.12 로 올리기

작성일 2026-12-14. **초안이다.** 무엇을 올릴지는 고르는 사람이 정한다. 문제마다 `- [ ] 올림` 칸이 있다.
참고: `notes/request.md`(요청), `notes/keep.md`(유지할 기능 K1~K8), `notes/gap.md`(차이 분석, 줄 번호 P·C·T·F·D).
이 문서에서 코드는 고치지 않았다.

## 읽는 법
- **줄**: `gap.md`의 줄 번호다. 근거는 거기서 가져왔고, 문서 근거는 `gap.md` 머리의 약어(`W:x.y` = Wagtail 릴리스 노트, `D:x.y` = Django 릴리스 노트, `upg` = Wagtail 업그레이드 문서)를 그대로 쓴다.
- **판정**: `막음` = 풀지 않으면 설치나 앱 시작이 안 된다. `깨짐` = 올라가도 K 기능이 틀어질 위험이 있다.
- **확인 상태**: gap.md에서 `추측`이던 부분은 여기서도 「추측」이라고 적었다. 추측인 문제는 풀기 전에 먼저 해 보고 사실인지 가려야 한다.
- **확인 방법**: 고르는 사람이 직접 해 볼 수 있는 것만 적었다. 현재 값(올리기 전 기준)은 `keep.md`에 있다. 개발 서버는 `.\.venv\Scripts\python.exe manage.py runserver 8040`이다.
- **얽힘**: 서로 얽혀 함께 풀어야 하는 문제는 문제마다 적고, 맨 아래에 묶음으로 다시 모았다.

## 문제 한눈에

| # | 제목 | 판정 | 기능 | 확인 상태 | 얽힘 묶음 |
|---|---|---|---|---|---|
| PR-01 | Python 3.10 · 3.9 로는 Wagtail 8.1 이 안 깔린다 | 막음 | 전체 | 확인 | A |
| PR-02 | 핀이 Wagtail 2.16 · Django 4.0 에 묶여 있고, 한 번에 못 건넌다 | 막음 | 전체 | 읽은 행은 확인, 3.0~5.1 구간은 추측 | A |
| PR-03 | `wagtail.core` 경로와 앱 이름이 5.0 에서 사라진다 | 막음 | 전체 | 확인 (앱 이름 부분은 추측) | B |
| PR-04 | 패널 import 와 패널 클래스가 5.0 에서 사라진다 | 막음 | 전체 | 일부 추측 | B |
| PR-05 | StreamField 본문이 5.0 에서 JSON 형식을 요구한다 | 막음 | K2 K3 K4 K8 | 형식은 확인, 전환 절차는 추측 | A B |
| PR-06 | `modeladmin` 이 6.0 에서 사라진다 | 막음 | 관리자 편집 (앱 시작) | 확인 | C |
| PR-07 | wagtailfontawesome 이 `wagtail.core` 를 쓴다 | 막음 | 전체, K1 푸터 | 1.1.4 는 확인, 1.2.1 은 추측 | B |
| PR-08 | django-debug-toolbar 3.x 는 Django 5 이상에서 안 된다 | 막음 | 전체 | 확인 | D |
| PR-09 | 검색: `Query` 이동, 검색어 통계, 색인 | 막음 + 깨짐 | K5 | import 는 확인, 나머지는 추측 | B C |
| PR-10 | 태그와 페이지 모델 의존성 판 (taggit · modelcluster) | 깨짐 | K2 K3 K4 | 추측 | F |
| PR-11 | 템플릿의 `self` (페이지와 블록) | 깨짐 | K1 K2 K3 K4 | 추측 | F |
| PR-12 | `{% image … as … %}` 형태와 렌디션 | 깨짐 | K2 K3 K4 K8 | 추측 | E |
| PR-13 | API 기본 응답이 곧 계약인데 판마다 바뀔 수 있다 | 깨짐 | K7 | 추측 | - |
| PR-14 | 블로그 태그 경로와 미리보기 (`RoutablePageMixin`) | 깨짐 | K2 | 추측 | F |
| PR-15 | 2.16 DB 를 단계별로 옮기는 안전망 | 깨짐 | K8 | 확인 | A |
| PR-16 | 초기 데이터 fixture 에 `locale` 이 없다 | 깨짐 | K8 (새 환경 재현) | locale 부분은 확인 | B |
| PR-17 | 운영 스토리지 설정이 조용히 무시된다 + 관련 패키지 핀 | 막음 + 깨짐 | K8 (운영 이미지) | 설정 제거는 확인, 패키지 동작은 추측 | D |
| PR-18 | 운영 DB · 캐시 패키지 핀 | 막음 (운영) | 운영 | 메타데이터는 확인, API 호환은 추측 | D |
| PR-19 | 운영 Elasticsearch 설정이 6.0 에서 사라진다 | 막음 (운영) | K5 (운영) | 확인 | C |
| PR-20 | 사이트맵 경로와 i18n | 막음 (import) + 깨짐 | K1 (사이트맵) | import 는 확인, 항목 수는 추측 | B |

---

## PR-01 — Python 3.10 · 3.9 로는 Wagtail 8.1 이 안 깔린다
- [ ] 올림
- **판정 / 기능**: 막음 / 전체
- **내용**: 지금 venv 는 Python 3.10.22, `runtime.txt` 는 `python-3.10.2`, `Dockerfile` 은 `python:3.9-slim`에 `python3.9 -m venv`다. Wagtail 8.1 은 Python 3.11 이상, Django 6.0 은 3.12~3.14 를 요구한다.
- **근거**: gap.md P1. 로컬(`.venv`, `runtime.txt`, `Dockerfile`), `upg`, PyPI 의 `wagtail/8.1` 메타데이터(`requires_python >=3.11`), `D:6.0`.
- **추측인 부분**: `Dockerfile` 의 apt 패키지(`mime-support`, `libpcre3`)가 새 Debian 이미지에서 없을 수 있다. 확인하지 못했다.
- **완료 상태**: `.venv` 가 Python 3.12 이고, `runtime.txt` · `Dockerfile` 이 같은 버전을 가리키며, 새 이미지에서 빌드가 끝난다.
- **직접 확인**: `.\.venv\Scripts\python.exe --version` 이 3.12.x 인지. `py -3.12 ..\setup\kituv.py pip list -p .venv` 가 오류 없이 나오는지. Docker 를 쓰면 `docker build .` 가 끝나는지.
- **얽힘**: PR-02 와 함께 풀어야 한다. Python 3.12 를 지원하는 구간이 Wagtail 5.2 · 6.x 에서 시작하므로 올리는 순서에 영향을 준다(묶음 A).

## PR-02 — 핀이 Wagtail 2.16 · Django 4.0 에 묶여 있고, 한 번에 못 건넌다
- [ ] 올림
- **판정 / 기능**: 막음 / 전체
- **내용**: `requirements/base.txt` 가 `wagtail>=2.16,<2.17`, `Django>=4.0,<4.1` 로 핀한다. Wagtail 8.1 은 `Django>=5.2`(5.2 · 6.0 · 6.1)를 요구한다. 문서는 「한 번에 한 feature release 씩」 올리고, Django · Python 은 Wagtail 과 따로 올리라고 한다. 읽은 지원표 행: 5.2 LTS = Django 3.2 · 4.1 · 4.2 · 5.0 / Python 3.8~3.12, 6.0~6.2 = Django 4.2 · 5.0 / Python 3.8~3.12, 6.3~6.4 = Django 4.2~5.2, 7.0~7.1 = Django 4.2 · 5.1 · 5.2, 8.0 = Django 5.2 · 6.0 · 6.1.
- **근거**: gap.md P2 · P3 · P4. 로컬(`requirements/base.txt`, `pip list`), `upg`.
- **추측인 부분**: Wagtail 3.0~5.1 구간이 각각 어느 Django · Python 을 지원하는지는 읽지 못했다.
- **완료 상태**: 설치된 Wagtail 이 8.1.x, Django 가 6.0.x 이고, 중간 단계마다 `manage.py check` 와 `keep.md` 점검이 통과했다는 기록이 남아 있다.
- **직접 확인**: `.\.venv\Scripts\python.exe -m pip list` 에서 wagtail 8.1.x 와 django 6.0.x 인지. `manage.py check` 가 오류 0 인지. 단계마다 `keep.md` 의 값과 같은지.
- **얽힘**: PR-01 · PR-05 · PR-15 와 함께 풀어야 한다(묶음 A). 어느 판에서 Python 3.12 로 바꿀지, 5.x 를 어디서 멈출지가 모두 이 순서에 달려 있다.

## PR-03 — `wagtail.core` 경로와 앱 이름이 5.0 에서 사라진다
- [ ] 올림
- **판정 / 기능**: 막음 / 전체
- **내용**: 소스 9개 파일(`base/blocks.py`, `base/models.py`, `blog/models.py`, `breads/models.py`, `locations/models.py`, `search/views.py`, `base/templatetags/navigation_tags.py`, `base/management/commands/load_initial_data.py`, `urls.py`)과 마이그레이션 8개가 `wagtail.core` 를 import 한다. `INSTALLED_APPS` 에도 `'wagtail.core'` 가 있다. 3.0 에서 이름이 바뀌고 5.0 에서 제거됐다(→ `wagtail`). `urls.py` 는 `from wagtail.core import urls` 를 쓰고, 8.1 문서 예시는 `from wagtail import urls` 다.
- **근거**: gap.md C1 · C2 · C8(import 부분). 로컬(grep), `W:3.0`, `W:5.0`("The modules `wagtail.core`, … are removed"), docs `getting_started/integrating_into_django`.
- **추측인 부분**: `INSTALLED_APPS` 의 옛 이름이 언제부터 오류인지, 그리고 오래된 마이그레이션 파일이 5.0 이상에서 어떻게 로드되는지는 읽지 못했다.
- **완료 상태**: `bakerydemo/` 안에서 `wagtail.core` 가 한 군데도 남지 않고, `manage.py check` 와 `manage.py migrate --plan` 이 import 오류 없이 끝난다.
- **직접 확인**: 저장소 전체에서 `wagtail.core` 를 검색해 0건인지. `.\.venv\Scripts\python.exe manage.py check`.
- **얽힘**: PR-04 · PR-07 과 같은 5.0 에서 한꺼번에 터져서 하나만 고치면 다음 import 오류가 먼저 나온다. 함께 풀어야 한다(묶음 B).

## PR-04 — 패널 import 와 패널 클래스가 5.0 에서 사라진다
- [ ] 올림
- **판정 / 기능**: 막음 / 전체 (모델 import 단계)
- **내용**: `base` · `blog` · `breads` · `locations` 의 `models.py` 4개가 `wagtail.admin.edit_handlers`(5.0 제거)와 `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel`(5.0 제거, `FieldPanel` 로 대체)을 쓴다.
- **근거**: gap.md C3. 로컬(grep), `W:3.0`, `W:5.0`.
- **추측인 부분**: `wagtail.images.edit_handlers` · `wagtail.snippets.edit_handlers` 모듈 자체의 제거 여부와 `PageChooserPanel` 의 상태는 문서에서 못 찾았다.
- **완료 상태**: 4개 `models.py` 가 새 경로의 패널만 쓰고, `manage.py check` 가 통과하며, 관리자에서 페이지 편집 화면이 열린다.
- **직접 확인**: `manage.py check`. `/admin/` 에서 블로그 글 하나를 열어 편집 화면이 뜨고 본문 · 이미지 선택이 보이는지.
- **얽힘**: PR-03 · PR-07(묶음 B), 그리고 같은 파일에서 `StreamField` 도 고치는 PR-05 와 함께 풀어야 한다.

## PR-05 — StreamField 본문이 5.0 에서 JSON 형식을 요구한다
- [ ] 올림
- **판정 / 기능**: 막음 / K2 K3 K4 K8
- **내용**: 모델 7개(Home · Standard · Gallery · Form · Bread · Blog · Location)가 `use_json_field` 없이 정의됐다. DB 의 `body` 컬럼 7개는 모두 `TEXT`(JSON 문자열)다. 5.0 에서 `use_json_field=True` 가 필수가 되고 6.0 에서 이 인자가 필요 없어진다. 문서에 데이터를 바꾸는 명령 절차는 없고, 5.x 를 건너뛰어도 되는지도 적혀 있지 않다.
- **근거**: gap.md C4 · D1. 로컬(`sqlite` 조회), `W:3.0`, `W:5.0`, `W:6.0`, docs `advanced_topics/streamfield_migrations`(TextField → JSON 절차는 없음).
- **추측인 부분**: 전환 절차(명령과 순서)와 5.x 를 건너뛸 수 있는지.
- **완료 상태**: 본문 7개 테이블이 새 형식으로 옮겨졌고, `keep.md` 의 글 · 빵 · 매장 · 홈 · 갤러리 · About 본문(문단과 이미지 블록)이 올리기 전과 같게 보인다.
- **직접 확인**: 본문이 다양한 페이지(`/blog/wild-yeast/`, `/breads/anpan/`, `/locations/london/`, `/about/`, `/gallery/`, `/`)를 열어 `keep.md` 2·8 장의 값과 같은지. `manage.py makemigrations --check --dry-run` 이 「변경 없음」인지. 옮기기 전과 후에 같은 글의 본문 텍스트를 저장해 비교해 볼 수 있다.
- **얽힘**: PR-02 의 5.x 경유와 PR-04 와 같은 파일을 고친다(묶음 A, B). PR-15 의 백업이 선행되어야 한다.

## PR-06 — `modeladmin` 이 6.0 에서 사라진다
- [ ] 올림
- **판정 / 기능**: 막음 / 관리자 편집 (`keep.md` 의 사용자 화면은 아님. 다만 앱이 뜨지 않는다)
- **내용**: `base/wagtail_hooks.py` 에 ModelAdmin 6개(BreadIngredient · BreadType · Country · People · FooterText 와 두 그룹)가 있고, `INSTALLED_APPS` 에 `wagtail.contrib.modeladmin` 이 있다. 6.0 에서 앱이 제거됐다. 대체는 별도 패키지 `wagtail-modeladmin` 이나 스니펫 뷰셋이다.
- **근거**: gap.md C5. 로컬, `W:5.1`(폐지 예고), `W:6.0`(제거).
- **추측인 부분**: 없음(문서로 확인).
- **완료 상태**: `INSTALLED_APPS` 에 제거된 앱이 없고, 관리자에서 Bread Categories · Bakery Misc 에 있던 데이터(빵 종류 · 재료 · 국가 · 사람 · 푸터 문구)를 계속 보고 고칠 수 있다.
- **직접 확인**: `/admin/` 에 로그인해 위 데이터가 메뉴에서 열리는지. 빵 종류와 국가가 `keep.md` 3장의 빵 정보와 같은 값인지.
- **얽힘**: PR-19 와 같은 6.0 제거 묶음이다(묶음 C). 해법(별도 패키지로 이어갈지 스니펫으로 옮길지)을 고르면 PR-02 의 설치 목록이 바뀐다.

## PR-07 — wagtailfontawesome 이 `wagtail.core` 를 쓴다
- [ ] 올림
- **판정 / 기능**: 막음 / 전체, K1 푸터
- **내용**: 설치된 1.1.4 의 `wagtail_hooks.py` 가 `from wagtail.core import hooks` 와 `pkg_resources` 를 쓴다. 5.0 에서 `wagtail.core` 가 없어지면 훅 로드 때 ImportError 가 난다. 최신 1.2.1 은 Django · Wagtail 지원 메타데이터가 없고, 후속 후보 `wagtailfontawesomesvg` 는 PyPI 에서 404 다. 프런트는 `{% fontawesome_css %}` 로 이 패키지의 CSS 를 불러오고 푸터가 `fa fa-github` · `fa fa-twitter` · `fa-stack` 을 쓴다.
- **근거**: gap.md P8 · F2. 로컬(`.venv/.../wagtailfontawesome/wagtail_hooks.py`, `templates/includes/footer.html`, `head.html`), `W:5.0`, PyPI `wagtailfontawesome`.
- **추측인 부분**: 1.2.1 에서 `wagtail.core` import 가 고쳐졌는지.
- **완료 상태**: 앱이 이 패키지 없이 또는 새 방식으로 뜨고, 푸터 아이콘(깃허브 · 트위터 등)이 올리기 전과 같이 보인다. 관리자의 `fa-` 아이콘은 이 문제의 범위가 아니다(`올리지 않은 줄` 의 C6).
- **직접 확인**: `manage.py check`. 홈 화면 맨 아래 푸터 아이콘이 보이는지(`keep.md` 1장 푸터). 개발자 도구의 네트워크 탭에서 `fontawesome.css` 가 200 인지.
- **얽힘**: PR-03 · PR-04 와 같은 5.0 묶음(묶음 B). 어떤 방식을 고르든 PR-06 의 관리자 메뉴 아이콘과는 따로 봐야 한다.

## PR-08 — django-debug-toolbar 3.x 는 Django 5 이상에서 안 된다
- [ ] 올림
- **판정 / 기능**: 막음 / 전체
- **내용**: `requirements/base.txt` 가 `django-debug-toolbar>=3.2,<4`(설치 3.8.1)다. 3.x 는 Django 3.2~4.1 분류자만 있고, 9.0.0 은 `django>=5.2` 를 요구한다. `settings/base.py` 가 앱과 미들웨어에 항상 넣고, `urls.py` 는 `import debug_toolbar` 와 `__debug__/` 를 조건 없이 넣는다(운영에서도).
- **근거**: gap.md P9. 로컬(`settings/base.py`, `urls.py:7,19`), PyPI `django-debug-toolbar/3.8.1` · 최신판.
- **추측인 부분**: 없음.
- **완료 상태**: 선택한 Django 와 호환되는 판이 깔렸거나(또는 개발 환경에서만 쓰도록 분리됐거나), `manage.py check` 가 통과하고 운영 설정에서 `__debug__/` 가 노출되지 않는다.
- **직접 확인**: `manage.py check`. 운영 설정(`DJANGO_SETTINGS_MODULE=bakerydemo.settings.production`)으로 `check` 를 돌려 통과하는지. 서버를 띄워 `/__debug__/` 가 운영 설정에서 404 인지.
- **얽힘**: Django 5.1 이상 묶음(PR-17 · PR-18)과 같은 시점에 올라간다(묶음 D).

## PR-09 — 검색: `Query` 이동, 검색어 통계, 색인
- [ ] 올림
- **판정 / 기능**: 막음(import) + 깨짐(통계 · 색인) / K5
- **내용**: `search/views.py` 의 `from wagtail.search.models import Query` 는 `wagtail.contrib.search_promotions.models.Query` 로 옮겨졌다(`get()` · `add_hit()` 는 새 위치에 있다). 그 앱은 이미 `INSTALLED_APPS` 에 있다. DB 의 `wagtailsearch_query` · `wagtailsearch_querydailyhits` 에는 데이터가 있고(예: `bread` 12건), 옮겨지는지 못 읽었다. `wagtailsearch_indexentry` 와 FTS 테이블이 있어 업그레이드 뒤 `update_index` 가 필요한지, `from wagtail.search import index`(`People(index.Indexed)`, `SearchField`)가 8.1 에서 그대로인지도 못 읽었다.
- **근거**: gap.md C7 · C11 · D3 · D5. 로컬(`sqlite` 조회), `W:5.0`, `W:6.0`, `W:7.2`, docs `reference/contrib/searchpromotions`, `topics/search/backends`. 5.0 · 6.0 노트가 이동 시점을 다르게 적어 에이전트 보고서가 엇갈렸다.
- **추측인 부분**: 통계 테이블 이전, `update_index` 필요성, `wagtail.search.index` import 유지.
- **완료 상태**: `keep.md` 5장의 검색 결과가 같고(`bread` 6건 · `Iceland` 7건 · `yeast` 1건 · `Cupcake` 3건 · 빈 검색 · 결과 없음), 올리기 전 검색어 통계(`bread` 12건 등)가 그대로 있으며 새 검색이 통계에 더해진다.
- **직접 확인**: `/search/?q=bread` 등 keep.md 5장의 검색어를 입력해 건수와 라벨을 비교. 올린 뒤 `manage.py shell` 에서 `Query` 의 건수 합계가 올리기 전과 같은지(올리기 전 값을 먼저 적어 둘 것).
- **얽힘**: 같은 5.0 묶음(묶음 B)이고, 운영 검색 PR-19 와 같은 6.0 제거 묶음(묶음 C)이다.

## PR-10 — 태그와 페이지 모델 의존성 판 (taggit · modelcluster)
- [ ] 올림
- **판정 / 기능**: 깨짐 / K2 K3 K4
- **내용**: Wagtail 8.1 은 `django-modelcluster>=6.5,<7`(설치 5.3), `django-taggit>=5.0,<7`(설치 2.1.0)을 요구한다. 8.1 의 `<7` 때문에 Django 6 을 명시하는 taggit 7.0.0 은 못 쓰고 6.x 가 설치된다. modelcluster 6.5 는 Django 6.1 을 명시하고, 6.0 은 6.4.1 항목에서 추론한 것뿐이다. DB 의 taggit 마이그레이션은 `0004` 까지 적용돼 있다.
- **근거**: gap.md P5 · P6 · D6. `PyPI:wagtail/8.1`, 각 프로젝트 changelog, 로컬(`pip list`, `sqlite` 조회).
- **추측인 부분**: taggit 6.x 의 Django 6 동작, modelcluster 의 Django 6.0 동작, 새 taggit 마이그레이션이 기존 태그 데이터에 주는 영향.
- **완료 상태**: `keep.md` 2장의 태그 8개와 태그별 글(`yeast` 3건 · `dessert` 1건)이 같고 글 상세의 태그 버튼도 같다.
- **직접 확인**: `/blog/` 상단 태그 목록, `/blog/tags/yeast/` 와 `/blog/tags/dessert/` 의 글 목록과 순서를 비교. `manage.py migrate` 후 `Tag.objects.count()` 가 13(fixture 기준)과 같은지.
- **얽힘**: PR-14 · PR-11 과 같은 태그 화면에서 합쳐져 보인다(묶음 F).

## PR-11 — 템플릿의 `self` (페이지와 블록)
- [ ] 올림
- **판정 / 기능**: 깨짐 / K1 K2 K3 K4
- **내용**: 페이지의 `self` 를 `base.html:7`, `includes/head.html:16-23`(제목 · SEO · 설명), `includes/header.html:27`(`calling_page=self` → 메뉴 강조), `navigation_tags.py:81`(브레드크럼)이 쓴다. 블록 템플릿(`blockquote` · `heading_block` · `image_block` · `paragraph_block` · `embed_block`)은 블록 값을 `self` 로 쓴다. 2.16 은 `'self': self` 를 컨텍스트에 넣는다. 8.1 문서는 `page` 만 설명하고, 6.0~8.1 노트에서 `self` 제거 기록은 못 찾았다. 현재도 태그 목록 화면(`tag_archive` 가 직접 컨텍스트를 만듦)은 `self` 와 `page` 가 없어 제목이 비고, 메뉴 강조와 태그 목록이 없다. 이 현재 동작이 올린 뒤에도 같아야 한다.
- **근거**: gap.md T1 · T2. 로컬(템플릿 grep, `wagtail/core/models/__init__.py:1055`, 태그 화면 요청 결과), docs `topics/writing_templates`.
- **추측인 부분**: 8.1 에서 페이지 `self` 와 블록 `self` 가 계속 들어오는지.
- **완료 상태**: 올리기 전과 같은 값이다. 탭 제목은 `Wagtail demo bakery <페이지 제목>`(태그 화면은 제목 없음), 현재 섹션 메뉴가 강조되고(`/breads/` → `breads active`), 브레드크럼이 나오며 본문 블록(문단 · 이미지 · 인용 · 제목)이 보인다.
- **직접 확인**: `keep.md` 1장의 `/breads/` 메뉴 강조, 각 페이지의 탭 제목, 브레드크럼. 본문 블록이 많은 `/blog/wild-yeast/` 의 문단과 이미지가 그대로인지.
- **얽힘**: PR-10 · PR-14 와 함께 태그 화면에서 드러난다(묶음 F).

## PR-12 — `{% image … as … %}` 형태와 렌디션
- [ ] 올림
- **판정 / 기능**: 깨짐 / K2 K3 K4 K8
- **내용**: `{% image … fill-1920x600 as … %}` 와 `{% image … width-500 %}` 를 `gallery_page` · `blog_page` · `location_page` · `home_page` 등이 쓴다. 8.1 문서의 이미지 태그 설명에서 `as` 형태는 못 찾았다. 7.3 에서 JPEG 기본 품질이 85 에서 76 으로 바뀌었고, 8.0 에서 AVIF · WebP 를 PNG 로 바꾸지 않는다. 원본은 JPG · PNG 라 바이트만 달라질 가능성이 있다.
- **근거**: gap.md T3. 로컬, docs `topics/writing_templates`, `W:7.3`, `W:8.0`.
- **추측인 부분**: `as` 형태가 8.1 에서 유지되는지. 품질 변경이 보이는 차이를 만드는지.
- **완료 상태**: 홈 · 갤러리 · 글 · 빵 · About 의 이미지 14 · 11 · 2 · 2 · 1개가 모두 열리고(`keep.md` 8장), 크기가 같다.
- **직접 확인**: 각 화면의 이미지가 깨지지 않는지, 개발자 도구에서 이미지 요청이 모두 200 인지. 갤러리의 이미지 11개가 보이는지.
- **얽힘**: 없음. PR-11 과 같은 템플릿 점검에서 함께 보면 편하다(묶음 E).

## PR-13 — API 기본 응답이 곧 계약인데 판마다 바뀔 수 있다
- [ ] 올림
- **판정 / 기능**: 깨짐 / K7
- **내용**: `api.py` 가 세 엔드포인트(pages · images · documents)를 등록하고 `api_fields` 를 지정하지 않아 Wagtail 기본 응답이 곧 계약이다. 임포트는 8.1 문서에 있고, 8.1 은 v2 를 「변경 없음」으로 유지한다(8.2 부터 경고, 9.0 제거 예정). 3.x~8.x 사이 기본 `meta` · 상세 필드가 바뀌었는지는 못 찾았다.
- **근거**: gap.md C13. 로컬(`/api/v2/pages/` 응답), docs `advanced_topics/api/v2/configuration`, `W:8.0`, `W:8.1`.
- **추측인 부분**: 기본 응답 필드의 변화.
- **완료 상태**: `keep.md` 7장 의 값이 같다. 목록 항목은 `id` · `title` · `meta`(`type` · `detail_url` · `html_url` · `slug` · `first_published_at` · `locale`)이고, 페이지 30 · 이미지 37 · 문서 0건이며, 필터와 `limit` 상한이 같다.
- **직접 확인**: `/api/v2/pages/?limit=20`, `/api/v2/pages/34/`, `/api/v2/pages/?type=breads.BreadPage`, `/api/v2/images/?limit=2` 의 JSON 을 올리기 전에 저장해 두고 올린 뒤와 비교(항목 이름 · 값 · 순서).
- **얽힘**: 없음. 올리기 전 응답 저장이 선행되어야 한다.

## PR-14 — 블로그 태그 경로와 미리보기 (`RoutablePageMixin`)
- [ ] 올림
- **판정 / 기능**: 깨짐 / K2 (관리자 미리보기 포함)
- **내용**: `BlogIndexPage` 가 같은 이름의 `@route` 두 개로 `tags/` 와 `tags/<slug>/` 를 받고, `serve_preview(self, request, mode_name)` 를 직접 정의한다. 4.0 에서 `serve_preview` 가 `PreviewableMixin` 으로 분리됐고 `route` 는 `re_path` 로 넘어갔다(제거는 아님). 시그니처 변화는 못 읽었다.
- **근거**: gap.md C12. 로컬(`blog/models.py:181-202`), `W:4.0`.
- **추측인 부분**: 시그니처와 동작 변화 전체.
- **완료 상태**: `keep.md` 2장의 태그 경로 동작이 같다. `/blog/tags/yeast/` → 3건, 없는 태그 → `/blog/` 로 리다이렉트 + 안내 메시지, `/blog/tags/` → `/blog/`, `/blog/tags/yeast`(끝 슬래시 없음) → 301.
- **직접 확인**: 위 네 주소를 브라우저에서 열어 비교. 관리자에서 블로그 인덱스의 미리보기가 열리는지.
- **얽힘**: PR-10 · PR-11 과 같은 태그 화면(묶음 F).

## PR-15 — 2.16 DB 를 단계별로 옮기는 안전망
- [ ] 올림
- **판정 / 기능**: 깨짐 / K8
- **내용**: DB 에는 마이그레이션 185개가 적용되어 있고 `wagtailcore` 는 `0066_collection_management_permissions`(2.16 의 끝)까지다. 페이지 31(루트 포함) · 이미지 37 · 폼 제출 1건이다. 문서는 큰 스키마 변경을 한꺼번에 하면 실패할 수 있다고 하며 백업을 권한다. SQLite 는 3.53.1 이라 Django 5.1 이상의 최소 3.31 을 넘는다.
- **근거**: gap.md D2. 로컬(`sqlite` 조회), `upg`, `D:5.1`.
- **추측인 부분**: 없음(현재 DB 상태는 확인했다).
- **완료 상태**: 올리기 전 DB 파일(`bakerydemodb`)의 백업이 있고, 단계마다 `migrate` 가 오류 없이 끝나며, 마지막에 페이지 30(API 기준) · 이미지 37 · 문서 0 이 같다.
- **직접 확인**: 시작 전 `bakerydemodb` 를 복사해 둔다. 올린 뒤 `/api/v2/pages/` 의 `total_count` 가 30, `/api/v2/images/` 가 37 인지. `manage.py showmigrations` 에 미적용 표시가 없는지.
- **얽힘**: PR-02 · PR-05 와 함께 풀어야 한다(묶음 A). 이 문제는 다른 문제의 안전망이다.

## PR-16 — 초기 데이터 fixture 에 `locale` 이 없다
- [ ] 올림
- **판정 / 기능**: 깨짐 / K8 (새 환경 재현. 라이브 DB 는 해당 없음)
- **내용**: `base/fixtures/bakerydemo.json` 의 `wagtailcore.page` 31건에 `locale` 키가 하나도 없다. 7.3 노트는 「fixtures must give explicit locale_id」라고 한다. `load_initial_data` 를 `Procfile` · `.travis.yml` · `.gitpod.yml` 이 호출한다. fixture 에는 `wagtailsearch.query` · `wagtailsearch.querydailyhits` 도 있어 모델 이동의 영향이 있을 수 있다.
- **근거**: gap.md D4. 로컬(`"locale"` 검색 결과 0, 모델 집계), `W:7.3`.
- **추측인 부분**: 모델 라벨 이동이 fixture 로딩에 주는 영향.
- **완료 상태**: 빈 DB 에서 `migrate` 후 `load_initial_data` 가 끝나고, 페이지 30 · 이미지 37 · 빵 11 · 글 6 · 매장 6 이 로드된다.
- **직접 확인**: 새 DB 파일로 `manage.py migrate` → `manage.py load_initial_data` 를 돌려 오류가 없는지. 그 뒤 `keep.md` 의 화면 몇 개를 열어 본다.
- **얽힘**: PR-03 · PR-05 가 끝난 뒤에야 돌려 볼 수 있다(묶음 B).

## PR-17 — 운영 스토리지 설정이 조용히 무시된다 + 관련 패키지 핀
- [ ] 올림
- **판정 / 기능**: 막음(패키지) + 깨짐(설정) / K8 (운영 이미지)
- **내용**: `settings/production.py` 가 `STATICFILES_STORAGE`(whitenoise)와 `DEFAULT_FILE_STORAGE`(S3 · GCS)를 쓴다. Django 5.1 에서 이 설정들이 제거돼(→ `STORAGES`) 오류 없이 무시된다. 운영에서 업로드 이미지가 S3 · GCS 대신 로컬 디스크로 저장되고, 정적 파일 매니페스트도 적용되지 않을 수 있다. 관련 핀: whitenoise `>=5.0,<5.1`(Django 3.0 까지 분류), django-storages `>=1.8,<1.9`, boto3 `==1.9.189`(최신 boto3 는 `botocore<1.45` 를 요구해 `botocore<1.13` 과 직접 충돌), google-cloud-storage `==1.20.0`(Python 3.7 까지 분류).
- **근거**: gap.md C9 · P10 · P11 · P12 · P13. 로컬(`production.py`), `D:4.2`, `D:5.1`, PyPI 각 프로젝트 메타데이터.
- **추측인 부분**: 오래된 핀이 3.12 에서 실제로 안 도는지, django-storages 의 Django 6 지원(메타데이터만 읽었다).
- **완료 상태**: `production.py` 의 스토리지가 `STORAGES` 로 설정돼 있고, 운영 설정으로 이미지를 올리면 의도한 저장소에 저장되며, 정적 파일이 whitenoise 로 서빙된다.
- **직접 확인**: 운영 설정으로 `manage.py check --deploy`. 관리자에서 이미지를 하나 올려 저장 위치를 확인(로컬 `media/` 인지 버킷인지). `manage.py collectstatic --noinput` 이 끝나는지.
- **얽힘**: Django 5.1 이상 묶음(PR-08 · PR-18)이고(묶음 D), K8 의 이미지 보존과 맞닿아 있다.

## PR-18 — 운영 DB · 캐시 패키지 핀
- [ ] 올림
- **판정 / 기능**: 막음 (운영) / 운영 DB · 캐시
- **내용**: dj-database-url `==0.4.1`(Python 3.5 까지 분류, 최신 3.1.2 는 Django 4.2 이상), django_cache_url `==2.0.0`(Python 3.5 까지 분류, 최신 3.4.6 은 Django 4.2~6.0), django-redis `==5.2.0`(Django 4.0 까지, 최신 7.0.0 은 `Django>=5.2,<7`). `production.py` 가 `dj_database_url.config(conn_max_age=500)` 와 `django_cache_url.config()` 를 호출하는데, 새 판에서 같은 호출이 되는지는 못 읽었다. django-redis 는 설정 코드가 직접 쓰지 않고 `CACHE_URL` 환경변수로 간접 사용한다.
- **근거**: gap.md P14 · P15. 로컬(`production.py`), PyPI 각 프로젝트 메타데이터.
- **추측인 부분**: 새 판의 API 호환.
- **완료 상태**: 새 판으로 올린 뒤 운영 설정에서 `DATABASE_URL` 과 `CACHE_URL` 로 DB · 캐시가 연결된다.
- **직접 확인**: 운영 설정으로 `manage.py check` 와 `manage.py showmigrations`. `DATABASE_URL`(예: sqlite · postgres) 과 `CACHE_URL` 을 바꿔 가며 연결되는지.
- **얽힘**: PR-17 과 같은 묶음 D.

## PR-19 — 운영 Elasticsearch 설정이 6.0 에서 사라진다
- [ ] 올림
- **판정 / 기능**: 막음 (운영, `ELASTICSEARCH_ENDPOINT` 를 설정한 경우) / K5 (운영)
- **내용**: `production.py` 가 `wagtail.search.backends.elasticsearch5` 와 `from elasticsearch import RequestsHttpConnection`, aws-requests-auth 를 쓴다. 6.0 에서 Elasticsearch 5 · 6 백엔드가 제거됐다. 8.1 은 Elasticsearch 7 · 8 · 9 와 OpenSearch 2 · 3(modelsearch)을 쓴다. 개발 기본(DB 백엔드)은 영향이 없다.
- **근거**: gap.md P16. 로컬(`production.py`), `W:6.0`, `W:7.2`, docs `topics/search/backends`.
- **추측인 부분**: 새 `elasticsearch` client 에 `RequestsHttpConnection` 이 있는지.
- **완료 상태**: 운영에서 Elasticsearch 를 쓸지 DB 백엔드로 갈지가 정해졌고, 정해진 방식으로 `keep.md` 5장의 검색이 같다.
- **직접 확인**: 운영 설정에 `ELASTICSEARCH_ENDPOINT` 를 주고 `manage.py check`. 선택한 백엔드로 `manage.py update_index` 후 `/search/?q=bread` 결과를 비교.
- **얽힘**: PR-09 · PR-06 과 같은 6.0 제거 묶음(묶음 C). 쓰지 않기로 하면 이 문제는 「올리지 않음」으로 옮길 수 있다.

## PR-20 — 사이트맵 경로와 i18n
- [ ] 올림
- **판정 / 기능**: 막음(import) + 깨짐(항목 수) / K1 (사이트맵)
- **내용**: `urls.py` 가 `wagtail.contrib.sitemaps.views.sitemap` 을 쓰는데 8.1 에 그대로 있는지 못 읽었다. 8.1 은 i18n 이 켜져 있으면 사이트맵에 모든 로케일을 넣는다. `WAGTAIL_I18N_ENABLED=True` 에 언어 3개(en · de · ar)가 설정돼 있어서, 현재 DB 의 로케일은 en 하나뿐이지만 `sitemap.xml` 항목 수(현재 30)가 달라질 수 있다.
- **근거**: gap.md C8 · D7. 로컬(`urls.py`, `sqlite` 조회, `keep.md` 1장), `W:8.1`.
- **추측인 부분**: `sitemap` 뷰의 유무, 항목 수 변화.
- **완료 상태**: `/sitemap.xml` 이 200 이고 페이지 URL 30개를 담는다(`keep.md` 1장). 달라지면 의도한 변화인지 고르는 사람이 확인한다.
- **직접 확인**: `/sitemap.xml` 을 열어 `<loc>` 개수를 센다. 올리기 전 30.
- **얽힘**: PR-03 의 `urls.py` 수정과 같은 파일이다(묶음 B).

---

## 얽힘 묶음 (함께 풀어야 하는 문제)

| 묶음 | 문제 | 왜 얽히는가 |
|---|---|---|
| **A. 올리는 경로** | PR-01, PR-02, PR-05, PR-15 | Python 3.12 를 지원하는 구간(Wagtail 5.2 · 6.x 와 Django 4.2 · 5.0)에서 StreamField 전환(5.0)을 마쳐야 하고, 문서가 한 판씩 올리라고 하므로 순서가 곧 해법이다. 단계마다 DB 백업(PR-15)이 필요하다. |
| **B. 5.0 에서 한꺼번에 터지는 것** | PR-03, PR-04, PR-05, PR-07, PR-09, PR-16, PR-20 | 5.0 에서 `wagtail.core` · 패널 · StreamField 형식 · `Query` 가 함께 바뀐다. 하나만 고치면 다음 import 오류가 먼저 나와서, 앱을 띄워 보려면 모두 같이 고쳐야 한다. fixture(PR-16)와 사이트맵(PR-20)은 이것들이 끝나야 돌려 볼 수 있다. |
| **C. 6.0 에서 사라지는 것** | PR-06, PR-09, PR-19 | `modeladmin` · Elasticsearch 5 백엔드 · 옛 `Query` 경로가 6.0 에서 함께 제거된다. |
| **D. Django 5.1 이상** | PR-08, PR-17, PR-18 | Django 5.1 의 설정 제거와 Django 5/6 지원 패키지가 같은 시점에 필요하다. 운영 설정(`production.py`)을 한 번에 손본다. |
| **E. 템플릿 점검** | PR-11, PR-12 | 같은 화면 점검에서 함께 보면 편하다. 서로 의존하지는 않는다. |
| **F. 태그 화면** | PR-10, PR-11, PR-14 | K2 의 태그 화면은 태그 의존성(PR-10) · 템플릿 `self`(PR-11) · 라우팅(PR-14)이 모두 걸린다. 이상이 생기면 원인이 어느 쪽인지 가리기 어렵다. |

---

## 올리지 않은 줄 (gap.md 에서 문제로 안 올린 것)
- **P7** (그 밖의 Wagtail 8.1 의존성): `requirements` 가 핀하지 않아 pip 가 풀 것으로 보이고, 막는 핀이 없다. PR-02 를 풀 때 `pip check` 로 드러난다.
- **P17** (psycopg2 · uwsgi · django-dotenv): 범위가 최신 판을 허용하고, django-dotenv 는 소스가 순수 파이썬이라 막는 증거가 없다. 막힘이 드러나면 PR-17 · PR-18 에 합친다.
- **C6** (관리자 아이콘 이름 `fa-*`): 관리자 화면의 표시 문제이고 `keep.md` 의 사용자 화면 · API 가 아니다. 폰트가 6.0 에서 제거됐다는 사실은 PR-06 · PR-07 을 풀 때 같이 보인다.
- **C10** (`USE_L10N`, `DEFAULT_AUTO_FIELD`, `INDEX` 키): `USE_L10N` 은 무시되고, `DEFAULT_AUTO_FIELD` 는 명시돼 있어 영향이 없으며, `INDEX` 는 DB 백엔드에서 쓰이는지 못 읽었지만 기능이 깨질 근거가 없다.
- **C14** (문의 폼 `AbstractEmailForm`): 제거가 없고, 3.0 의 주소 검증과 6.4 의 중복 필드 검증은 현재 값(주소 2개, 필드 5개)이 모두 통과한다. 올린 뒤 `keep.md` 6장을 한 번 돌려 보면 충분하다.
- **T4** (태그 라이브러리 로드): 제거 기록이 없고 이 프로젝트가 커스텀하지 않는다.
- **F1** (Bootstrap 3 · jQuery 1.12.4 · html5shiv · respond): `static/` 에 자체 포함된 정적 파일이라 Wagtail · Django 판과 무관하다. ☰ 메뉴는 이미 400px 폭에서 열리고 닫히는 것을 확인했다.
- **F3** (정적 파일 서빙, 소스맵): `.map` 파일이 있고 다른 정적 파일에 소스맵 참조가 없다. `collectstatic` 결과는 PR-17 확인에 포함된다.
- **D7** (로케일): DB 에 `en` 하나뿐이고 로케일이 비어 있는 페이지가 0건이라 문제는 없다. 사이트맵 영향은 PR-20 에서 본다.
