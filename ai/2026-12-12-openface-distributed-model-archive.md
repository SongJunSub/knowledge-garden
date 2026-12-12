---
title: "OpenFace(GeekNews 표기) — 공개 AI 모델·데이터셋을 BitTorrent로 보존하는 분산 아카이브, 이름은 'Pirate Face'와 교차확인된다"
source_title: "OpenFace - 공개 AI 모델과 데이터셋을 보존하는 분산 아카이브"
source_url: "확인 불가 (WebSearch 결과는 동일 개념의 'Pirate Face' 프로젝트를 가리킴, 이름 일치 확정 못함)"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38817"
published_at: "확인 불가"
summarized_at: "2026-12-12"
category: "ai"
tags: ["model-preservation", "bittorrent", "p2p", "open-weight", "archival"]
---
# OpenFace(GeekNews 표기) — 공개 AI 모델·데이터셋을 BitTorrent로 보존하는 분산 아카이브

> 출처: [OpenFace - 공개 AI 모델과 데이터셋을 보존하는 분산 아카이브](https://news.hada.io/topic?id=38817) (GeekNews 경유, 원문 접속 불가) · 정리일 2026-12-12

## 한 줄 요약

**Hugging Face 같은 배포처에서 모델이나 데이터셋이 내려가도 다시 받을 수 있도록, 자원봉사 노드들이 BitTorrent로 복제본을 여러 곳에 분산 보존하는 프로젝트다. 복제본이 적은 자료를 우선 복제하고, P2P와 HTTP 웹시드를 결합해 시더가 없어도 원본·미러가 살아있으면 내려받을 수 있게 한다.**

## 핵심 포인트

- **우선순위 기반 복제** — 자원봉사 노드는 복제본이 적은 모델·데이터셋을 우선 내려받아 공유한다. 디스크 용량을 직접 정하거나, 이미 보유한 Hugging Face 캐시를 그대로 공유할 수 있다.
- **P2P + HTTP 웹시드의 이중 안전망** — 피어가 없어도 원본이나 HTTP 미러가 살아있으면 거기서 받고, ***원본이 사라진 뒤에는 남은 복제본에서 받는다*** — BitTorrent의 BEP-19 웹시드 방식으로 "피어 0명"일 때도 다운로드가 끊기지 않게 한다.
- **제출·참여 구조** — 공개 Hugging Face 저장소를 제출할 수 있는 창구가 있다(Slack 발췌가 "제출하…"에서 끊겨 세부 절차는 확인 못함).

## 인상 깊은 문장

> "원본이 사라진 뒤에는 남아 있는 복제본에서 받음" — Slack 발췌(GeekNews 요약)

## 댓글

**원문 접속 실패, 프로젝트명 자체도 확정 못했다.** news.hada.io는 WebFetch로 ENOTFOUND. WebSearch로 "OpenFace"라는 이름의 모델 보존 프로젝트는 찾지 못했고, 대신 내용(BitTorrent 복제, BEP-19 웹시드, 복제본 적은 모델 우선, 자체 트래커 9/20 출시)이 거의 일치하는 **"Pirate Face"** 프로젝트가 여러 매체(runtimewire.com, braindetox.kr, zeli.app)에서 확인됐다. Pirate Face는 Apache-2.0·MIT 라이선스 모델만 다루고 66만9천여 개가 대상이라는 세부까지 서술된다. GeekNews가 "OpenFace"로 표기한 것이 ① 같은 프로젝트의 오기/의역, ② 전혀 다른 동명 프로젝트, ③ Pirate Face의 후속·분기 버전인지 **확정하지 못했다** — 그래서 source_name과 title에 불일치를 명시했다. BitTorrent v1이 수십 년 단위 보존에 적합한가에 대한 비판, 그리고 "실제로 피어만으로 서빙되는 비율"이 공개되지 않았다는 지적도 함께 확인됐다(과장 가능성에 대한 정직한 한계).

## 내 생각 · 적용점

### 핵심 전이 1 — 공개 모델의 "가용성"이 벤더 의존에서 커뮤니티 의존으로 이동하는 신호

[[2026-11-04-revolut-self-hosted-glm-ai-cost-cut-90]]과 [[2026-10-27-ibm-ceo-open-weight-onprem-cost-performance]]가 "오픈 웨이트를 자체 호스팅하면 비용이 준다"는 축이었다면, 이 프로젝트는 그 전제 조건 — ***오픈 웨이트가 계속 존재해야 한다*** — 를 커뮤니티가 직접 보장하려는 시도다. 벤더가 모델을 내려버리는 리스크(라이선스 변경, 회사 소멸, 정책 변경)에 대한 보험 성격.

### 핵심 전이 2 — 출처 불확실성 자체가 이 생태계의 특징

이름을 특정하지 못한 채 노트를 쓰는 경우가 이 가든에 늘고 있다([[2026-11-19-gemini-4-neon-unconfirmed-leak]], [[2026-11-18-gpt-6-2-astra-sol-unconfirmed-release]]). news.hada.io 자체가 막혀 있고 GeekNews 요약이 Slack 봇을 거쳐 한 번 더 번역·압축되는 파이프라인에서는, 고유명사 오기나 의역이 구조적으로 발생할 수밖에 없다는 걸 이번 사례가 다시 보여준다.

## 호스피탈리티 / CRS 적용 포인트

멀다 — AI 모델 가중치의 장기 보존은 CRS/PMS 운영과 접점이 없다. 다만 "벤더가 서비스를 내릴 때를 대비해 커뮤니티가 복제본을 분산 보관한다"는 원칙은, 자체 운영하는 온프레미스 LLM 가중치나 중요 참조 데이터의 백업 전략을 설계할 때 "단일 저장소 의존을 피한다"는 일반 원칙으로만 참고.

## 연관 자료

- [[2026-11-04-revolut-self-hosted-glm-ai-cost-cut-90]] — 계열, 오픈 웨이트 자체 호스팅이라는 같은 "벤더 의존 탈피" 축
- [[2026-11-19-gemini-4-neon-unconfirmed-leak]] — 계열, 출처·이름을 확정하지 못한 채 정리한 선행 사례

## 한 달 뒤 회고

*(2027-01-12 즈음 — news.hada.io 접속이 가능해지면 "OpenFace"와 "Pirate Face"의 관계를 확정하고, 실제 피어-only 서빙 비율이 공개됐는지 확인.)*
