---
title: "OpenAI, abc 추측 증명 논문 공개(openai/math 저장소 원문 직접 확인) — 리만 가설 때와 똑같은 패턴: 동료 심사 없이 벤더 혼자 '증명했다'"
source_title: "The abc conjecture (December 11, 2026 edition)"
source_url: "https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/README.md"
source_name: "openai/math GitHub 저장소 (원문 직접 확인)"
referrer_url: "https://news.hada.io/topic?id=38865"
published_at: "2026-12-11"
summarized_at: "2026-12-13"
category: "ai"
tags: ["openai", "abc-conjecture", "math", "lean", "unverified-claim", "peer-review"]
---
# OpenAI, abc 추측 증명 논문과 Lean 형식 증명 코드 공개 주장(openai/math 저장소, GeekNews 경유)

> 출처: [The abc conjecture (December 11, 2026 edition)](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/README.md) (openai/math GitHub, 원문 직접 확인) · [GeekNews](https://news.hada.io/topic?id=38865) 경유 · 정리일 2026-12-13

## 한 줄 요약

**OpenAI가 2026-12-11, 자사 `openai/math` 저장소에 수론의 대표 난제 abc 추측을 증명했다는 논문을 포함해 리만 가설·Schanuel 추측 등 총 12건의 프리프린트를 한꺼번에 공개했다 — 동료 심사나 제3자 검증 없이 벤더 자신의 발표뿐이다.**

## 핵심 포인트

- **주장의 정확한 형태** — 서로소인 양의 정수 a + b = c에서, 실수 ε > 0에 대한 c/rad(abc)^(1+ε)의 ***명시적 상한***을 제시하고, 유리수 ε에 대해 그 최소 상한을 계산하는 알고리즘까지 포함한다. README 원문 표현은 "A separate argument proves the abc conjecture"다.
- **같은 날 12건 동시 공개** — abc 추측뿐 아니라 Schanuel 추측, 확장 리만 가설 등을 포함한 12개 프리프린트가 한 번에 올라왔다. 저자 표기는 개별 연구자 이름 없이 "OpenAI"뿐이고, 어떤 내부 모델이 작성했는지도 명시하지 않는다.
- **Lean 검증 여부를 원문에서 확인 못함** — Slack 발췌는 "컴퓨터로 검증할 수 있는 Lean 형식 증명 코드를 함께 공개"라고 전하지만, 이 세션에서 직접 읽은 GitHub README에는 Lean이나 형식 검증에 대한 언급이 없었다. PDF 본문까지는 확인하지 못했다.
- **외부 검증 전무** — WebSearch로 교차확인한 여러 매체(aiweekly.co, ai-tldr.dev, cellcog.ai 등)도 하나같이 "OpenAI의 자체 발표이며 동료 심사나 독립 검증은 아직 없다"고 못 박는다. abc 추측은 望月新一(Mochizuki)의 IUT 이론 증명 논란으로 수학계에 이미 깊은 상처가 있는 주제라, 검증 없는 발표 자체가 더 민감하게 받아들여질 사안이다.

## 인상 깊은 문장

> "A separate argument proves the abc conjecture" — openai/math 저장소 README 원문 (WebFetch로 직접 확인)

## 댓글

**GeekNews 원문(news.hada.io)은 이 세션에서도 WebFetch ENOTFOUND**로 접속 불가해 hada 댓글 수·HN/Lobsters 큐레이션 여부를 확인하지 못했다. 대신 **openai/math GitHub 저장소 README를 WebFetch로 직접 열람**해 1차 소스를 확보했다(이 점에서 이전 세션들의 "WebSearch 교차확인뿐" 한계보다는 낫다). 다만 Slack 발췌가 언급한 "Lean 형식 증명 코드"는 README에서 확인하지 못했고, 증명 PDF 본문도 읽지 못했다. 이 노트에서 가장 중요하게 밝혀둘 점: **OpenAI 자신 외에 이 증명을 검증한 제3자가 아직 없다**는 사실이며, "증명했다"는 제목은 OpenAI의 주장을 그대로 옮긴 것이지 이 가든이 사실로 확인했다는 뜻이 아니다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든이 이미 두 번 겪은 "벤더가 유명 난제를 풀었다고 발표 → 수학계가 회의적으로 반응" 패턴의 세 번째 사례

[[2026-09-09-navier-stokes-proof-controversy]]는 OpenAI의 나비에-스토크스 증명 주장이 논란이 된 사례였고, [[2026-11-21-anthropic-alpoge-claude-riemann-hypothesis-proof-claim]]은 Anthropic/Claude가 리만 가설을 증명했다는 주장이 나온 지 며칠 뒤 OpenAI가 똑같이 리만 가설 증명을 들고나온 사례다(이번 abc 추측 발표도 같은 12건 묶음에 리만 가설이 포함돼 있다). 세 사례 모두 "동료 심사 이전에 언론·소셜에 먼저 발표"라는 같은 순서를 밟는다. [[2026-10-16-why-mathematicians-cry-openai-math]]가 지적한 "수학자들이 지쳤다"는 피로감이 이번에도 그대로 반복될 가능성이 높다.
### 핵심 전이 2 — "증명 자체의 진위"와 "증명 발표라는 미디어 이벤트의 진위"를 분리해야 한다

이 노트를 쓰면서 가장 공을 들인 부분은 "OpenAI가 abc 추측을 증명했다고 **발표한 사실**"은 1차 소스로 확인했지만 "**증명이 맞는지**"는 전혀 별개 질문이라는 점을 구분하는 것이었다. [[2026-11-26-scott-aaronson-ai-math-scale]]이 짚었을 법한 "AI 수학 주장의 스케일 문제"와 같은 축으로, 검증 안 된 주장의 양이 늘어날수록 검증 비용은 수학계가 떠안는다.

## 호스피탈리티 / CRS 적용 포인트

**멀다** — abc 추측 증명은 호스피탈리티/CRS 도메인과 직접 접점이 없다. 다만 "제3자 검증 없는 벤더 자체 주장을 그대로 믿지 않는다"는 원칙은 AI 벤더가 내놓는 모든 성능·보안 수치(CRS에 AI 기능을 도입할 때 받는 벤치마크 자료 포함)에도 동일하게 적용해야 한다.

## 연관 자료

- [[2026-09-09-navier-stokes-proof-controversy]] — 계열, OpenAI 수학 증명 주장이 논란이 된 첫 사례
- [[2026-11-21-anthropic-alpoge-claude-riemann-hypothesis-proof-claim]] — 계열, 며칠 전 Claude의 리만 가설 증명 주장과 이번 OpenAI 발표(같은 12건 묶음에 리만 가설 포함)의 직접적 선후관계
- [[2026-10-16-why-mathematicians-cry-openai-math]] — 계열, 반복되는 검증 없는 발표에 대한 수학계 피로감
- [[2026-11-26-scott-aaronson-ai-math-scale]] — 계열, AI 수학 주장이 양적으로 늘어나는 문제

## 한 달 뒤 회고

*(2027-01-13 즈음 — abc 추측 증명 주장에 대해 수학계(특히 望月新一 본인이나 IUT 관련 연구자)의 공개 반응이 나왔는지, Lean 검증 코드가 실제로 공개돼 mathlib 커뮤니티가 확인했는지 점검.)*
