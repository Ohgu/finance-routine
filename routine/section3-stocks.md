# SECTION 3 — 관심 기술주 (매크로와 분리) · 갱신본

두 → **다섯 종목**으로 확장(2026-07-18). 각 종목 = **주가(전일대비·일중레인지) + 최근 뉴스/공시 + 한 줄 코멘트**.
가격 fetch는 `docs/network-allowlist.md` 방식(네이버 API, allowlist 활성화 시). 미활성 시 WebSearch + "데이터 미확보".

## 종목 리스트 (fetch용 코드)
| 종목 | 시장·코드 | 사업 요약 | 검색 키워드 | 커버 앵글 |
|---|---|---|---|---|
| 토모큐브 (Tomocube) | KOSDAQ 475960 | 홀로토모그래피(holotomography) 무표지(label-free) 3D 정량 위상 이미징 현미경. 바이오→반도체 유리기판 검사(HT-T1, TGV 무파손 3D 검·계측) 피벗 | `토모큐브 475960 주가`, `토모큐브 공시 뉴스`, `Tomocube holotomography` | 비바이오(반도체 검사) 피벗 진척·고PER 부담 |
| 레이저쎌 (LASERSSEL) | KOSDAQ 412350 | 면광원(Area Laser) 첨단 패키징 장비 — LSR·LCB·LSB·BSOM + 신규 LPB(프로브카드 본딩). HBM·2.5D/3D 적층·초박형 NAND·warpage 연동 | `레이저쎌 412350 주가`, `레이저쎌 수주 공시`, `Laserssel laser bonding HBM` | 수주·고객 다변화 턴어라운드, 테마 수급 변동성 |
| 코스텍시스 (Kostec Sys) | KOSDAQ 355150 | 저열팽창·고방열 반도체 패키징 소재. KCMC(구리-몰리브덴 이종접합 복합재) 플랫폼, SiC/GaN 전력반도체 Chip/Via Spacer·방열 기판 | `코스텍시스 355150 주가`, `코스텍시스 수주 공시`, `KCMC chip spacer SiC GaN` | 전력반도체·방열 사이클, 소재 국산화 |
| 예스티 (YEST) | KOSDAQ 122640 | 반도체·디스플레이 열처리/온도제어 장비. 핵심축 HPA(고압 어닐링, High Pressure Annealing) — 125매급 세계최초 수주(2026 하반기 납품), HBM·하이브리드 본딩 연동. 2차전지 장비 병행 | `예스티 122640 주가`, `예스티 HPA 수주 공시`, `Yest HBM annealing` | HPA 매출 본격화·HBM capex 연동, 마진 개선 |
| 이수페타시스 (ISU Petasys) | **KOSPI 007660** | 초고다층 MLB(Multi-Layer Board) PCB. AI 가속기(엔비디아 H100/B200/GB200, 매출비중 ~42%)·네트워크 스위치·서버용 기판. 40층+ MLB 고수율 = TTM·이수페타시스 2곳 | `이수페타시스 007660 주가`, `이수페타시스 수주 증설 공시`, `ISU Petasys MLB Nvidia AI PCB` | AI 인프라 capex 슈퍼사이클·증설(capa) 진척 |

## 출력 포맷 (종목별)
```
[종목명 / 시장 코드] ₩XX,XXX (전일 ±X.X%, 일중 XX,XXX~XX,XXX / 기준 시각)
 - 최근 뉴스/공시: ...
 - 코멘트: ...
```

## 주의
- 이수페타시스는 **KOSPI(거래소)** — 나머지 4개는 KOSDAQ. 네이버 API 엔드포인트는 동일.
- 각 주가에 **기준 시각/기준일** 명시. 미확보 시 추정 없이 "데이터 미확보".
- 매수/매도 추천 금지 — 팩트·뉴스·시그널 체크. 금융 자문 아님.
