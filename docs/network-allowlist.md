# 네트워크 egress allowlist — 기술주 시세 fetch 활성화

## 문제 진단 (2026-07-18 확인)
이 루틴 세션의 조직 **network egress 정책이 "일반 웹 호스트 전면 차단(allowlist-only)"** 상태다.
- `curl`·WebFetch로 시세 사이트(네이버·야후·stooq·Investing·Company Guide) 접속 시 게이트웨이가
  **CONNECT 단계에서 403**(`connect_rejected … policy denial`)으로 거부.
- Wikipedia·example.com조차 403 → 특정 사이트 anti-bot이 아니라 **정책 차단**이 원인.
- 세션 내부에서 열려 있는 외부 경로는 **WebSearch(Anthropic 인프라 경유)** 와 **인증 MCP 서버**(Gmail/GitHub/PubMed)뿐.
- WebSearch는 얇은 코스닥 스몰캡의 **일일 종가를 신뢰성 있게 못 물어옴**(검색 인덱스 지연) → 기술주 종가 상시 미확보.

프록시 정책 README 원칙: *"정책 403은 우회하지 말고 보고하라."* → 세션 내부 도구로는 해결 불가.

## 해결책 (환경 설정에서 수행 — 세션 밖)
환경(Claude Code on the web)의 **network 정책을 아웃바운드 허용 또는 신뢰 allowlist**로 변경하고,
아래 호스트를 allowlist에 추가한다. 문서: https://code.claude.com/docs/en/claude-code-on-the-web (network policy 항목)

### 추가할 호스트 (443/HTTPS)
| 호스트 | 용도 |
|---|---|
| `polling.finance.naver.com` | 네이버 실시간 시세 JSON API (당일 현재가·전일대비) |
| `m.stock.naver.com` | 네이버 모바일 종목 통합 JSON (레인지·거래량 등) |
| `api.finance.naver.com` | 네이버 일봉 시계열(siseJson) — 특정일 종가 조회 |
| `finance.naver.com` | 폴백(HTML) |
| `query1.finance.yahoo.com` | 야후 chart API 폴백(JSON) |
| `stooq.com` | CSV 종가 폴백 |

### 정책 변경 후 검증
```
curl -sS "$HTTPS_PROXY/__agentproxy/status"   # recentRelayFailures 가 비면 OK
curl -sS "https://polling.finance.naver.com/api/realtime/domestic/stock/475960"
```

## 활성화 시 시세 fetch 방식 (루틴에 반영)
- **당일 현재가/전일대비**: `GET https://polling.finance.naver.com/api/realtime/domestic/stock/{code}`
- **특정일(예: 직전 거래일) 종가**: `GET https://api.finance.naver.com/siseJson.naver?symbol={code}&requestType=1&startTime=YYYYMMDD&endTime=YYYYMMDD&timeframe=day`
- 코스피/코스닥 모두 동일 엔드포인트. 실패 시 야후(`query1.finance.yahoo.com/v8/finance/chart/{code}.KS|.KQ`) → stooq CSV 순 폴백.
- 폴백까지 모두 실패하면 추정 없이 **"데이터 미확보"** 표기 유지.

> 정책이 열리기 전까지는 기존 WebSearch 열화 모드(최근 확인가 + 미확보 명시) 유지.
