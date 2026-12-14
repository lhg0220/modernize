# bakerydemo 현대화 — Wagtail 8.1 · Django 6 · Python 3.12 로 올리기

지금은 Wagtail 2.16.3 · Django 4.0.10 · Python 3.10.22 다(설치된 판 기준). 이 판을 아래 목표 판으로 올린다. 올리는 동안 사용자가 쓰는 기능은 그대로여야 한다.

| 목표 | Wagtail 8.1 · Django 6 · Python 3.12 |
|---|---|
| 지킬 것 | `notes/request.md` 대로 |
| 지킬 기능 체크리스트 | `notes/keep.md` |
| 차이 분석 · 문제 기록 | `notes/gap.md` · `notes/problems.md` — 어떤 문제를 올릴지는 사람이 고른다 |

## 폴더

| 폴더 | 역할 | Claude 권한 |
|---|---|---|
| `notes/` | 메모: 요청 · 지킬 기능 · 차이 분석 · 문제 기록 | 묻지 않고 쓴다 |
| `tests/expected/` | 테스트가 비교하는 기대값 | 고치지 않는다 |
| `requirements/` | 의존성 목록 | 묻고 고친다 |
| `.claude/` | 스킬 · 권한 설정 | 묻고 고친다 |

## 실행 환경

Windows 11 · PowerShell · RAM 13.9GB · CPU 논리 코어 8개. 가상환경을 켜지 않고 가상환경의 Python을 직접 부른다. 명령은 저장소 루트(이 파일이 있는 곳)에서 실행한다.

| 하는 일 | 명령 (PowerShell) |
|---|---|
| 앱 Python | `.\.venv\Scripts\python.exe` (Git Bash는 `.venv/Scripts/python.exe`) |
| 서버 | `.\.venv\Scripts\python.exe manage.py runserver 8040` |
| 테스트 | `.\.venv\Scripts\python.exe manage.py test` |

## 보고 형식

1. 결론 한 줄
2. 표 하나: 구분 | 항목 | 결과 | 근거(파일:줄 또는 명령 출력)
3. 내가 판단할 것

직접 확인하지 못한 것은 「추측」이라고 쓴다.

## 공통 규칙

- 목표 판(Wagtail 8.1 · Django 6 · Python 3.12)으로 한 번에 올린다.
- 테스트가 실패하면 테스트와 기대값은 고치지 않고 멈춘다.
- 커밋과 태그는 사람이 한다. 요청받지 않으면 `git commit` · `git tag`를 하지 않는다.
