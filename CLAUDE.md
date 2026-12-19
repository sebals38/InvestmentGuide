# InvestmentGuide

시장 국면과 주식 노출 상한을 매일 계산해 웹 대시보드로 보여 주는 개인 투자 저장소. 매수·매도는 사람이 정하고, 여기서는 정해 둔 규칙을 기계적으로 계산만 한다.

판정 규칙은 `README.md` 3절, 바꾼 이유는 `CHANGELOG.md`에 있다.

## 실행하는 파일

| 파일 | 하는 일 |
|---|---|
| `dashboard.py` | ▶ 데이터 수집 → 국면 판정 → 대시보드 생성. `report/history.csv`에 오늘 판정을 기록 |
| `backtest.py` | ▶ 같은 규칙을 과거 전체에 돌려 점검 |
| `dip_study.py` | ▶ 고위험 자산의 하락 시 진입 기준 점검 (참고용) |
| `check_sources.py`, `check_krx.py` | ▶ 시세 소스와 KRX 로그인 진단 |

`engine.py`(국면 판정), `data.py`(수집), `stocks.py`(종목 비중·섹터), `render.py`(화면)는 위 파일이 불러 쓴다.

## 자동 실행

GitHub Actions의 `daily.yml`이 평일에 하루 두 번 `dashboard.py`를 돌리고 `docs/`, `report/`, `data/`를 커밋·푸시한다. `backtest.yml`은 수동 실행이다. 원격이 매일 바뀌므로 작업 전에 pull이 필요한지 먼저 확인한다.

## 입력과 출력

- 설정: `config.yaml`. 규칙과 기준 숫자, 종목·섹터 목록은 모두 여기에만 있다.
- 입력: Yahoo Finance, FRED, ECOS(한국은행), KRX. 받은 값은 `data/`에 저장하고, 수집에 실패하면 이 값을 쓴다.
- 출력: `docs/index.html`(공개 대시보드), `report/`(판정 이력, 백테스트 결과).
- `account.yaml`을 만들어 계좌 값을 넣으면 `local/dashboard.html`이 추가로 생긴다(둘 다 git 제외).

## 주의

- `docs/`는 인터넷에 공개된다. 계좌 금액이나 개인정보가 들어가지 않게 한다.
- 규칙 숫자는 코드가 아니라 `config.yaml`에서 바꾸고, 바꾼 이유를 `CHANGELOG.md`에 적는다. 손실 중에는 바꾸지 않고, 변경 간격은 최소 30일이다. 요청 없이 바꾸지 않는다.
- `engine.py`는 대시보드와 백테스트가 같이 쓴다. 고치면 양쪽 결과가 바뀐다.
- `data/market.csv`, `report/history.csv`, `config.yaml`의 `position_weight_cap_pct`·`position_warn_pct`·`position_stop_pct`·`account_drawdown_stop_pct`·`account_soft_drawdown_pct`는 KiwoomApi 저장소도 읽는다. 이름이나 위치를 바꾸기 전에 알린다.
- `.env`와 예전 키 파일(`fred_api_key.txt`, `ecos_api_key.txt`, `krx_login.txt`)은 내용을 출력하거나 커밋하지 않는다. 지금 코드가 읽는 것은 `.env`뿐이다.

## 가상환경

- 이 저장소의 `.venv` (Python 3.13). GitHub Actions는 3.12를 쓰므로 3.13에서만 되는 문법은 피한다.
- 패키지는 `requirements.txt`. 기본 브랜치는 `master`.
