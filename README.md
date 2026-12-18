# ⚾ KBO 정규시즌 최종 순위 예측

7시즌(2018~2024) 기록을 직접 크롤링하고, 팀별 **승수·무승부 수를 포아송 회귀**로 예측해
진행 중인 2025 시즌 성적(팀당 115~122경기, 시즌의 약 83% 시점)에 잔여 경기 기대 승무패를 더해 최종 순위를 낸 공모전 프로젝트.

2025 오픈데이터 활용 KBO 빅데이터 콘테스트 **스마트융합대학장상** · 3인 팀(조장)

**프로젝트 상세 → [Notion 포트폴리오](https://zany-meeting-aba.notion.site/2025-KBO-ac583f9aaedb83b0beaa8164b7b245e2)**
**발표 보고서 → [Google Drive](https://drive.google.com/drive/folders/1Q3K9YiBtPmVPozQ_bJdL0rC-D6o4YxaY)**

## 핵심 포인트
- 수집: KBO 기록실은 Selenium + BeautifulSoup, Statiz 경기 기록은 requests + BeautifulSoup으로 크롤링
- 변수: OPS·wRC+·FIP·WHIP·팀 WAR·피타고리안 기대승률 등 세이버메트릭스 지표 + 부상·나이 변수
- 모델: 처음 쓴 XGBoost 계열 회귀가 성능이 나오지 않아, 승수는 경기를 치르며 쌓이는 횟수라는 점을 팀과 논의해 포아송 회귀로 전환

## 결과
| 지표 | 값 |
|---|---|
| 순위 정확 적중 | 10팀 중 6팀 (기준선 8팀) |
| 순위 평균 절대 오차 | 0.8계단 (기준선 0.6계단) |
| 스피어만 순위 상관 | ρ ≈ 0.87 (기준선 0.89) |

한계: 후반기 흐름(연승·연패)과 트레이드를 반영하지 못함 (최대 오차: 롯데 예측 3위 → 실제 7위) · 사후 비교(2026-11-30)에서 예측 당시 순위를 그대로 쓴 기준선(무승부를 뺀 승률순)이 모델보다 나았음. 다음에는 모델을 만들기 전에 기준선부터 정하고 비교할 것

## 파일 구성
| 파일 | 내용 |
|---|---|
| `KBO 데이터 크롤링 제출 코드.ipynb` | KBO 기록실(Selenium)·Statiz(requests) 크롤링, BeautifulSoup 파싱 |
| `KBO 전처리 및 EDA, 모델 제출 코드.ipynb` | 전처리 → EDA → 포아송 회귀 → 남은 경기를 반영한 순위 계산 |

## 기술 스택
`Python` `pandas` `scikit-learn` `Selenium` `requests` `BeautifulSoup` `seaborn`
