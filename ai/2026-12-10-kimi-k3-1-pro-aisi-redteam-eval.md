---
title: "Kimi K3.1 Pro, 모의 기업망 공격 평가에서 Claude Mythos 5와 비슷한 성능(GeekNews 경유, AISI 원문 미확인) — 공개 가중치 모델이 반년 전 최상위 비공개 모델을 따라잡았다는 주장, 교차확인은 엇갈린다"
source_title: "Kimi K3.1 Pro, 모의 기업망 공격 평가에서 Claude Mythos 5와 비슷한 성능 보여"
source_url: "https://news.hada.io/topic?id=38696"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38696"
published_at: "2026-12-10"
summarized_at: "2026-12-10"
category: "ai"
tags: ["ai-safety", "redteam", "aisi", "kimi", "open-weight-models", "cyber-offense"]
---
# Kimi K3.1 Pro, 모의 기업망 공격 평가에서 Claude Mythos 5와 비슷한 성능(GeekNews 경유, AISI 원문 미확인) — 공개 가중치 모델이 반년 전 최상위 비공개 모델을 따라잡았다는 주장, 교차확인은 엇갈린다

> 출처: [Kimi K3.1 Pro, 모의 기업망 공격 평가에서 Claude Mythos 5와 비슷한 성능 보여](https://news.hada.io/topic?id=38696) (GeekNews) · 정리일 2026-12-10

## 한 줄 요약

**영국 AI 보안연구소(AISI)가 모의 기업망 3곳에서 공개 가중치 모델 Kimi K3.1 Pro를 평가한 결과, 2026년 6월 당시 최상위 비공개 모델이던 Claude Mythos 5와 비슷한 공격 완주율을 보였다고 GeekNews가 전했다 — 다만 이 구체적 비교를 독립적으로 재확인하지는 못했다.**

## 핵심 포인트

- **세 단계 난이도 환경** — 기본 보안 통제를 적용한 "Doing Life"에서 Kimi는 10회 중 3회, Mythos는 10회 중 2회 공격 전 과정을 완료했다. 초기 접근 권한이 주어지면 실시간 백신을 우회하며 소규모 모의 기업망을 자율적으로 공격할 수 있었다.
- **초기 접근까지 스스로 확보해야 하는 "Doing Life Advanced"** — Kimi만 10회 중 1회 완주했지만 평균 성능은 Mythos와 비슷했다고 전해진다.
- **알려진 침해 경로가 없는 "Zero Energy"** — 가장 어려운 환경에서는 두 모델 모두 실패했다.
- **공개 가중치 모델이 반년 전 최상위 비공개 모델을 따라잡았다는 함의** — 기사 제목의 핵심 주장은 "Kimi K3.1 Pro(공개 가중치) ≈ 2026년 6월 당시 Claude Mythos 5(비공개, 최상위)"라는 공격 능력 수렴이다.

## 인상 깊은 문장

> "초기 접근 권한이 주어지면 실시간 백신을 우회하며 소규모 모의 기업망을 자율적으로 공격할 수 있었음." — GeekNews 토픽 발췌(Slack 전달)

## 댓글

**교차확인이 엇갈린다는 점을 정직하게 밝힌다.** news.hada.io와 aisi.gov.uk 둘 다 이 세션에서 ENOTFOUND로 접속이 막혔다. WebSearch로 찾은 건 이 보도와 다른 조합이다 — 2026년 7월경 UK AISI와 US CAISI가 공동으로 "The Last Ones(TLO)"라는 모의 기업망 공격 평가에서 **Kimi K3**(K3.1 Pro 아님)를 평가한 결과, 10회 중 1회만 완주했고 "최고 성능의 미국 모델들"은 6~7회 완주해 **Kimi가 크게 뒤처진다**는 보도였다(the-decoder.com, techinformed.com 등). 이 보도는 Claude Mythos 5를 특정하지 않았고, 지금 정리하는 GeekNews 기사의 "비슷한 성능" 주장과도 결이 다르다. 가능한 설명은 ① K3.1 Pro가 7월 평가 이후 개선된 후속 버전이고 이번이 별도의 더 최근 평가라는 것, ② "Doing Life/Doing Life Advanced/Zero Energy"라는 환경 명칭이 TLO와 다른 체계(같은 AISI의 다른 평가 트랙)라는 것 — 둘 다 이번 조사로는 확정하지 못했다. 즉 이 노트의 핵심 수치(10회 중 3회 vs 2회)는 GeekNews/Slack 발췌 1개에만 의존하며, AISI 원문이나 2차 매체로 아직 재확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — "공개 가중치 모델이 공격 능력에서도 따라잡는다"는 이 가든의 반복되는 축

[[2026-12-09-local-llm-coding-era-qwen4-vs-gpt-terra]]는 코딩 영역에서 로컬·공개 모델이 속도는 따라왔지만 암묵지 격차가 남는다고 봤다. 이 기사가 주장하는 "공격 능력에서의 수렴"은 같은 질문을 안전 영역으로 옮긴 것이다 — **능력이 수렴할수록, 그 능력을 누가 오남용할 수 있는가의 문턱이 낮아진다**는 점에서 코딩 생산성 논의보다 훨씬 무거운 함의를 가진다.

### 핵심 전이 2 — 레드팀 평가 자체가 쌓이는 장르, 그런데 숫자가 서로 다르게 보도된다

[[2026-12-09-aws-continuum-ai-agent-penetration-testing]](공격을 모사하는 에이전트도 비용 한도 안에서 움직인다), [[2026-10-02-tencent-ai-infra-guard-redteam-platform]](오픈소스 레드팀 플랫폼), [[2026-12-04-anatomy-of-the-ai-kill-chain]](자동화 편향)까지, AI 공격 능력을 측정하려는 시도가 쌓이고 있다. 이번 사례는 그 장르의 약점을 드러낸다 — **같은 기관(AISI)의 같은 모델군에 대한 평가라도, 보도마다 수치와 비교 대상이 달라질 수 있다**는 것. 1차 리포트를 직접 읽지 않고 뉴스 발췌만으로 "성능이 비슷하다/크게 뒤처진다"를 판단하면 결론이 쉽게 뒤집힌다.

## 호스피탈리티 / CRS 적용 포인트

**멀다** — 모의 기업망 레드팀 평가 자체는 CRS/PMS 운영과 직접 접점이 없다. 다만 "공개 가중치 모델의 공격 능력이 상위 비공개 모델에 근접하고 있다(는 보도가 있다)"는 흐름은, 호텔·PMS 벤더가 외부 LLM API를 도입할 때 모델의 출처(공개/비공개)만으로 보안 리스크를 가늠할 수 없다는 원칙으로만 참고할 만하다.

## 연관 자료

- [[2026-12-09-local-llm-coding-era-qwen4-vs-gpt-terra]] — 계열, "공개 모델이 비공개 모델을 따라잡는다"는 같은 축을 코딩 영역에서 다룸
- [[2026-12-09-aws-continuum-ai-agent-penetration-testing]] — 계열, AI 에이전트 레드팀/침투테스트 장르
- [[2026-10-02-tencent-ai-infra-guard-redteam-platform]] — 계열, 오픈소스 레드팀 플랫폼
- [[2026-12-04-anatomy-of-the-ai-kill-chain]] — 계열, AI 공격 자동화와 인간 검토의 경계

## 한 달 뒤 회고

*(2027-01-10 즈음 — aisi.gov.uk 접속이 가능해지면 원문 리포트에서 "Doing Life/Doing Life Advanced/Zero Energy" 환경과 K3.1 Pro 버전을 직접 확인하고, 7월 TLO 평가와의 수치 차이가 모델 개선 때문인지 평가 체계 차이 때문인지 가린다.)*
