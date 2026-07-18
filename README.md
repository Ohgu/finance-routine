# finance-routine

일일 투자 트래킹 루틴(호르무즈·유가 + 재고 위험구간 + 관심 기술주) 관련 설정·스펙 저장소.

## 문서
- [`docs/network-allowlist.md`](docs/network-allowlist.md) — 기술주 시세 fetch가 막히는 원인(네트워크 egress 정책)과
  해결(allowlist 호스트 추가 + 네이버 API fetch 방식).
- [`routine/section3-stocks.md`](routine/section3-stocks.md) — SECTION 3 관심 기술주 갱신본(5종목):
  토모큐브(475960)·레이저쎌(412350)·코스텍시스(355150)·예스티(122640)·이수페타시스(007660).

## 현재 상태
- 기술주 실시간가: 네트워크 정책이 외부 직접접속을 차단 → WebSearch만 가능(스몰캡 종가 지연).
  정책을 allowlist로 열면 네이버 API로 정확한 종가 fetch 가능(위 문서 참조).