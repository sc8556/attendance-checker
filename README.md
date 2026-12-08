# 근태 점검 (attendance-checker)

[![tests](https://github.com/sc8556/attendance-checker/actions/workflows/test.yml/badge.svg)](https://github.com/sc8556/attendance-checker/actions/workflows/test.yml)

수기 근태 기록과 출입 단말 기록을 대조해서 문제가 있는 기록을 찾고, 자연어로 질문하면 AI가 조건을 뽑아 조회해 주는 앱. 
같은 판정을 MCP 서버로도 열어 두어 Claude Code 같은 AI 도구에서 바로 조회할 수 있음.

| 항목 | 내용 |
|---|---|
| 기술 | Python Flask, SQLite, Ollama + Qwen3 4B, MCP(Python SDK), Docker |
| AI 역할 | 질문에서 조회 조건만 뽑음. 실제 조회는 앱에 미리 만들어 둔 SQL이 함 |
| 검증 | 정답 12건 자동 테스트 통과(화면·MCP 경로 모두, push마다 GitHub Actions로 실행), AI 평가 24회 중 24회 통과(6차) |
| 데이터 | 시연용 가짜 데이터 (직원 12명, 2026-09-01부터 09-14까지 평일) |

## 화면

시연할 때만 서버를 켜기 때문에 동작 화면을 캡처로 남겼음.

### 정상 조회

"9월 2일 퇴근 미태그 보여줘"라고 물으면 AI가 뽑은 조건과 DB에서 찾은 결과를 함께 보여 줌.

![정상 조회](docs/images/01-result.png)

### 뜻이 모호한 질문

"늦게 온 직원 보여줘"는 기준이 없어서 조회하지 않고 다시 물어봄.

![되묻기](docs/images/02-clarify.png)

### 데이터가 없는 기간

"10월 1일 퇴근 미태그 보여줘"는 0건으로 처리하지 않고 데이터 기간 밖이라고 알려 줌.

![기간 밖](docs/images/03-out-of-range.png)

그 밖에 문제 종류별 카드(누르면 그 종류만 보기), 예시 질문 버튼, 초기화, 다크 모드, 휴대폰 화면 대응이 있음.

## 동작 방식

1. 사용자가 질문을 입력함. 예: 9월 2일 퇴근 미태그 보여줘
2. AI가 질문에서 날짜, 직원, 문제 종류 같은 조건을 JSON으로 뽑음
3. 앱이 조건을 검사함. 뜻이 모호하면 되묻고, 데이터 기간과 전혀 겹치지 않으면 안내만 함. 일부만 겹치면 겹치는 날짜만 조회함
4. 미리 만들어 둔 SQL에 조건을 넣어 조회하고 결과를 표로 보여 줌

AI에게 SQL을 직접 쓰게 하지 않은 이유는 검사 때문. AI가 만든 SQL은 매번 맞는지, 데이터를 지우거나 너무 많이 읽지 않는지 확인해야 함. 조건만 받으면 앱이 값 하나하나를 검사할 수 있고, 결과는 항상 실제 DB에서 나옴.

## MCP 서버로 쓰기

같은 판정을 세 경로로 쓸 수 있음. ① 웹 화면 ② 자연어 질문(앱 안의 Ollama가 조건을 뽑음) ③ MCP 서버(Claude Code, Claude Desktop 같은 AI 도구가 조건을 넣어 부름). 세 경로 모두 조건을 받아 검사한 뒤 미리 만들어 둔 SQL로 조회함. AI 도구가 SQL을 쓰거나 DB에 직접 붙지 않음.

MCP(Model Context Protocol)는 AI 도구가 바깥 프로그램의 기능을 「도구」로 부르게 하는 표준. `mcp_server.py`가 공식 Python SDK(`mcp` 패키지)로 만든 서버이고, 도구는 4개 모두 읽기 전용임.

| 도구 | 하는 일 | 인자 |
|---|---|---|
| `data_range` | 데이터 기간, 근무일, 직원 목록, 문제 종류 목록. AI 도구가 조건을 정하기 전에 먼저 부름 | 없음 |
| `find_issues` | 문제 기록 찾기 (`checks.py`의 6종 판정, 화면의 표와 같은 결과) | date_from, date_to, emp_id, issue_type (모두 생략 가능) |
| `employee_records` | 직원 한 명의 날짜별 수기 시각과 출입 기록 | emp_id, date_from, date_to |
| `time_difference` | 수기와 단말 시각이 N분 이상 차이 나는 기록 | side(출근/퇴근), min_diff, date_from, date_to, emp_id |

### Claude Code에서 쓴 화면

"9월 2일 퇴근 미태그 보여줘"라고 물으면 Claude Code가 `data_range`로 기간과 문제 종류 이름을 확인한 뒤 `find_issues`를 부르고, 돌아온 E002 9/2 한 건을 표로 정리해 줌.

질문을 넣고 답이 올 때까지의 흐름(13초).

![MCP 시연](docs/images/04-mcp.gif)

답이 온 화면.

![MCP 결과](docs/images/04-mcp-01-result.png)

상세 보기(ctrl+o)로 보면 도구에 넘긴 조건과 돌아온 JSON이 그대로 보임. `applied`가 실제 적용된 조건, `rows`가 조회 결과.

![MCP 도구 호출](docs/images/04-mcp-02-tool-call.png)

"10월 1일 퇴근 미태그 보여줘"는 화면·자연어 경로와 똑같이 0건이 아니라 기간 밖(`out_of_range`)으로 돌아옴. 조건 검사를 한 곳에서 하기 때문.

![MCP 기간 밖](docs/images/04-mcp-03-out-of-range.png)

### 안전장치

- 읽기 전용: SQLite를 `mode=ro`로 열어서 도구가 데이터를 바꿀 수 없음. 도구에도 읽기 전용 표시(readOnlyHint)를 붙임
- 고정 SQL: 도구는 조건만 받고 조회는 `checks.py`, `queries.py`의 SQL이 함. AI 도구가 SQL을 쓰지 않음
- 조건 검사 재사용: 도구가 받은 조건을 AI 응답과 같은 JSON으로 만들어 `nl_query.ask()`에 넘김. 날짜 형식, 보유 기간, 직원 존재, 문제 종류 허용값 검사를 한 곳에서 함. 기간 밖, 없는 직원, 형식 오류는 0건과 다른 `status`로 돌아옴
- 행 수 상한: 한 번에 500행까지만 돌려줌(`total`에 전체 건수)
- 새 데이터 없음: 화면과 같은 가짜 DB(`seed.py`)를 씀. DB가 없으면 처음 부를 때 만듦

### 설치와 연결

`uv`로 가상환경을 만들어 설치함. `mcp` 패키지는 웹 앱 실행에 필요 없어서 `requirements-mcp.txt`에 따로 둠.

```bash
uv venv
uv pip install -r requirements.txt -r requirements-mcp.txt
uv run python mcp_server.py        # stdio로 대기. 보통은 아래처럼 AI 도구가 직접 띄움
```

Claude Code 등록. 저장소 폴더에서 실행하면 그 폴더에서 `claude`를 켤 때 연결됨.

```bash
claude mcp add attendance -- uv --directory <저장소 폴더> run python mcp_server.py
claude mcp list                    # attendance: ... ✔ Connected
```

Claude Desktop은 설정 파일(`claude_desktop_config.json`)에 추가하고 앱을 다시 켬.

```json
{
  "mcpServers": {
    "attendance": {
      "command": "uv",
      "args": ["--directory", "<저장소 폴더>", "run", "python", "mcp_server.py"]
    }
  }
}
```

### 테스트

`tests/test_mcp_server.py` 27개. 전송 계층 없이 도구 함수를 직접 불러 정답 12건과 한 건씩 비교하고, 기간 밖·없는 직원·형식 오류 8가지가 조회 없이 `status`로 돌아오는지, DB가 실제로 읽기 전용인지, 행 수 상한이 걸리는지 확인함. 다른 테스트와 합쳐 80개 통과.

## 찾는 문제와 정답

출입 기록은 점심, 휴식 때문에 하루에도 여러 번 찍힘. 그래서 그날 첫 기록을 출근, 마지막 기록을 퇴근으로 봄.

| 문제 종류 | 뜻 | 심어 둔 정답 |
|---|---|---|
| 중복 기록 | 같은 기록이 두 번 찍힘 | E003 9/3, E007 9/10 |
| 기록 없음 | 그날 출입 기록이 없음 | E004 9/4, E008 9/9 |
| 출근 미태그 | 출근할 때 안 찍음 | E003 9/8, E008 9/11 |
| 퇴근 미태그 | 퇴근할 때 안 찍음 | E002 9/2, E005 9/7, E009 9/11 |
| 출근 시간 불일치 | 수기 기록과 10분 이상 차이 | E001 9/1, E010 9/14 |
| 퇴근 시간 불일치 | 수기 기록과 10분 이상 차이 | E006 9/8 |

정답 12건은 판정 SQL과 상관없이 직접 손으로 적었음(`answers.py`). 테스트에서 SQL 결과와 한 건씩 비교해서 빠진 것, 잘못 찾은 것, 중복이 하나도 없어야 통과함.

E011 송지호, E012 박다은은 나중에 추가한 직원으로 문제가 없는 정상 기록만 있음. 직원 이름은 모두 지어낸 이름.

## AI 평가

정답을 미리 정해 둔 질문 8개를 3번씩, 총 24회 실행함. AI가 뽑은 조건, 앱의 처리 결과, DB 조회 결과가 모두 맞아야 통과로 셈.

| 차수 | 바뀐 점 | 결과 |
|---|---|---|
| 1차 | 처음 실행 | 18/24. 하루짜리 질문에서 AI가 끝 날짜를 비워서 실패 (앱이 막아서 틀린 결과는 보여 주지 않음) |
| 2차 | AI 지시문에 예시 추가 | 24/24 |
| 3차 | 직원 이름 변경 | 24/24 |
| 4차 | 직원 2명 추가 | 24/24 |
| 5차 | 기간이 일부만 겹칠 때 처리 방식 변경 | 24/24 |
| 6차 | 직원 E011·E012의 데모 이름 변경 | [24/24](eval/results/2026-12-03-p8-attempt6/summary.md) |

응답 시간은 노트북 CPU 기준 7초에서 13초 정도.

질문과 정답 기준은 1차 이후 바꾸지 않았고, 실패한 기록도 지우지 않았음. 회차별 기록은 [`eval/results/`](eval/results/)에 있음.

참고할 점도 있음. 같은 질문에 같은 답이 나오도록 무작위성을 꺼 두어서(temperature 0) 3번의 결과가 똑같음. 그래서 3번 반복은 결과가 재현되는지 확인한 정도의 의미. 2차부터는 1차 실패를 보고 고친 뒤의 결과이고, 질문 8개에 대한 점수라서 일반적인 정확도로 볼 수는 없음.

## 모델 선택 이유

외부 AI API 대신 직접 실행하는 모델을 썼음. 근태 기록은 실제 업무라면 사내 데이터라서 질문이 외부로 나가지 않는 쪽을 택함. 호출 비용이 없고 모델 버전을 고정할 수 있다는 점도 이유.

Ollama는 GPU 없이 CPU로 모델을 돌릴 수 있고, 응답을 정해 둔 JSON 형식으로 받을 수 있음. 공식 Docker 이미지도 있어서 앱과 모델을 이미지 하나에 넣기 쉬움.

Qwen3 4B Instruct는 노트북과 8GB급 서버에서 앱과 함께 돌릴 수 있는 크기라서 골랐음(실행 중 약 4.9GiB). 생각 과정을 출력하지 않는 버전이라 짧은 답을 빨리 냄. 한국어 질문으로 먼저 시험해 보고 이 모델로 평가를 진행함.

후보였던 Qwen3 1.7B, Gemma 3 4B와 같은 질문으로 비교하지는 않았음. 가장 좋은 모델을 찾은 것이 아니라, 정해 둔 기준을 통과한 모델.

## 실행 방법

Docker로 실행하는 방법. AI 모델까지 이미지 안에 들어 있고, 메모리가 5GiB 정도 필요함.

```bash
docker build -t attendance-checker .
docker run -d -p 7860:7860 --name attendance attendance-checker
```

첫 빌드는 모델을 내려받느라 몇 분 걸림. 컨테이너를 켜고 1분쯤 지나면 http://localhost:7860 에서 쓸 수 있음.

밖에서 접속하게 하려면 Cloudflare Quick Tunnel을 씀. 실행할 때마다 주소가 바뀜.

```bash
cloudflared tunnel --url http://localhost:7860
```

개발 환경에서 직접 실행하는 방법. Ollama를 먼저 설치해야 함.

```bash
ollama pull qwen3:4b-instruct
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt -r requirements-mcp.txt
python seed.py      # 가짜 DB 만들기
pytest -q           # 테스트 80개, AI 없이 돌아감
python app.py       # http://localhost:5000
python eval/run_eval.py --label <이름> --note "<이유>"   # AI 평가 24회
```

## 파일 구성

| 파일 | 역할 |
|---|---|
| `seed.py` | 가짜 데이터 생성 |
| `answers.py` | 심어 둔 정답 12건 |
| `checks.py` | 문제 6종을 찾는 SQL |
| `ai.py` | AI 호출, 지시문, JSON 형식 |
| `nl_query.py` | AI 응답 검사, SQL 조회, 결과 상태 구분 |
| `queries.py` | AI 조회에 쓰는 SQL 3종 (문제 목록, 직원별 기록, 시간 차이) |
| `app.py`, `templates/`, `static/` | 웹 화면 |
| `mcp_server.py` | MCP 서버. 읽기 전용 도구 4개, 조건 검사는 `nl_query.py` 재사용 |
| `tests/` | 자동 테스트 80개 |
| `.github/workflows/test.yml` | push할 때마다 테스트 80개를 GitHub Actions로 실행. AI 평가는 실행하지 않음 |
| `eval/` | AI 평가 질문, 실행 스크립트, 결과 기록 |
| `Dockerfile`, `entrypoint.sh` | 앱과 AI 모델을 이미지 하나로 묶음 |

## 한계

- 답할 수 있는 질문은 문제 목록, 직원별 기록, 시간 차이 세 가지.
- AI 정확도는 질문 8개로만 확인함.
- 노트북과 터널로 공개해서 항상 접속되거나 주소가 고정되지는 않음. AI는 한 번에 질문 하나만 처리함.
- MCP 서버는 stdio 방식이라 같은 PC에서 띄운 AI 도구 하나와만 연결됨. 원격 접속(HTTP)은 지원하지 않음.

설계 과정과 결정 기록은 [`docs/2026-09-27-attendance-checker-design.md`](docs/2026-09-27-attendance-checker-design.md)에 있음.
