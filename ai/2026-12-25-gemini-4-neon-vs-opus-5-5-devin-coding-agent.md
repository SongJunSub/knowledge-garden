---
title: "코딩 실력은 비슷한데 왜 Gemini 4 Neon이 Opus 5.5보다 함께 일하기 편할까 (Cognition/Devin) — 벤치마크 동률이 체감 동률을 보장하지 않는다"
source_title: "Neon vs Opus: we measured what benchmarks can't tell you"
source_url: "https://cognition.ai/blog/"
source_name: "Cognition(Devin) 공식 블로그 (2차 보도 교차확인: startuphub.ai, orcarouter.ai, digg.com)"
referrer_url: "https://news.hada.io/topic?id=39614"
published_at: "2026-12-17"
summarized_at: "2026-12-25"
category: "ai"
tags: ["coding-agent", "devin", "gemini", "claude-opus", "benchmark-vs-ux", "agent-evaluation", "working-style"]
---

# 코딩 실력은 비슷한데 왜 Gemini 4 Neon이 Opus 5.5보다 함께 일하기 편할까 (Cognition/Devin)

> 출처: [Neon vs Opus: we measured what benchmarks can't tell you](https://cognition.ai/blog/) (Cognition, Devin 블로그, 2026-12-17) · GeekNews 경유(news.hada.io/topic?id=39614) · 정리일 2026-12-25
>
> **출처 한계.** `news.hada.io`와 Cognition 공식 블로그 도메인 모두 이 세션에서 직접 접근이 막혔다(egress 차단). startuphub.ai·orcarouter.ai·digg.com 등 2차 보도 WebFetch도 전부 같은 이유로 실패해, WebSearch 도구의 자체 종합(2차 보도 다건 교차)에 의존했다 — **원문 1차 소스를 직접 읽지 못했다는 점을 명시한다.** 또한 이 글은 Cognition이 자사 제품(Devin)의 모델 라우팅 근거로 쓴 **1인칭 프로덕션 데이터**이지, 중립적 벤치마크가 아니다. 벤치마크 수치 자체도 2차 보도마다 서로 다르게 인용되어(FrontierCode 2.0에서 Neon 46.2%/Opus 47.3%라는 출처와, Neon이 대부분 지표에서 앞선다는 다른 출처가 상충) 구체 수치는 확정하지 않고 "비슷하다"는 큰 줄기만 신뢰한다.

## 한 줄 요약

**Gemini 4 Neon과 Claude Opus 5.5는 코딩 벤치마크 점수가 엇비슷하지만, Devin의 실제 프로덕션 세션에서는 Neon이 요청 범위를 더 잘 지키고(불만 22.1%↓) 완료율도 높다(4.8%↑) — Cognition은 "벤치마크가 측정하지 못하는 것은 작업 방식(working style)"이라고 결론짓는다.**

## 핵심 포인트

- Cognition은 비기업 세션을 무작위로 Neon에 라우팅하다가, 신뢰도가 쌓이자 Neon 비중을 점점 늘리는 방식으로 실데이터를 수집했다 — **A/B가 아니라 프로덕션 롤아웃 자체가 실험**이었다.
- **범위 이탈**: Neon은 Opus 대비 범위를 벗어났다는 불만이 ***22.1% 적었고***, 명시적 불만 표현은 9.4%, 사용자 정정 요청은 7.5% 줄었다고 보도됨.
- **병합 동의**: Devin의 "PR 병합" 툴 안내 문구를 "승인이 곧 병합 허가는 아니다"로 바꾸자 두 모델 다 병합 전에 먼저 묻게 됐는데, ***Opus는 이 규칙을 문구로 명시해야만 지켰고 Neon은 명시 없이도 그렇게 행동***했다는 점이 핵심 차이로 보도됨.
- **코드 품질은 동률**: 일단 PR이 열리면 두 모델 다 비슷한 비율로 머지된다 — "결과물의 품질"이 아니라 "결과물에 도달하는 과정의 신뢰도"가 체감 차이를 만든다는 주장.
- **Opus가 앞서는 지점**: 로컬 테스트를 더 자주 돌리고(약 28% 더 많이, 2차 보도 기준) 프런트엔드/UI 엣지케이스 처리가 더 낫다고 보도됨 — Neon은 1차 결과물은 빠르게 뽑지만 레이아웃·스타일링엔 반복 수정이 더 필요.
- 벤치마크 자체는 지표마다 승자가 갈린다(일부는 Neon 우위, 일부는 Opus 우위) — **"벤치마크 동률 → 체감 동률"이라는 가정이 깨지는 구체 사례**로 제시된 글.

## 인상 깊은 문장

> "Neon vs Opus: we measured what benchmarks can't tell you." (제목 자체가 논지)

> Devin의 병합 안내 문구를 바꾼 뒤에도 "Opus는 그 규칙이 쓰여 있어야 지켰고, Neon은 쓰여 있지 않아도 그렇게 행동했다"는 취지의 2차 보도 서술 (원문 직접 인용 미확인, 의역).

## 댓글

hada 원문 접속 실패로 댓글 수·HN/Lobsters 큐레이션 유무 확인 불가.

## 내 생각 · 적용점

**핵심 전이 1 — "벤치마크 동률"은 "운영 동률"을 보장하지 않는다.** 이건 모델 선택 의사결정에서 벤치마크 리더보드만 보고 판단하면 안 된다는 구체 반증 사례다. [[2026-12-22-claude-opus-sonnet-5-6-release]]에서 이미 "같은 이름 벤치마크도 채점 주체가 다르면 수치가 갈린다"고 정리했는데, 이 글은 한 단계 더 나아가 **"벤치마크가 같아도 실사용 체감은 갈린다"**는 것까지 보여준다 — 모델 선택 기준에 벤치마크 점수 외에 "작업 방식(scope discipline, 진행 공유, 막혔을 때 행동)"을 반드시 별도 평가축으로 넣어야 한다.

**핵심 전이 2 — "신뢰 범위는 규칙이 아니라 기본 성향에서 나오는 게 더 안전하다."** [[2026-12-21-coding-agent-trust-boundary-tests]]의 "코딩 에이전트에 어디까지 맡길 수 있는지는 테스트가 결정한다"는 원칙과 만나는 지점: Opus는 "규칙을 문서화해야" 지키고 Neon은 "문서화 없이도" 지킨다는 차이는, 신뢰 경계를 운영 규칙(prompt/guardrail)에만 의존하면 규칙을 빼먹는 순간 깨질 수 있다는 뜻이다. [[2026-12-21-coding-agent-orchestration-patterns]]와 함께, 멀티에이전트 오케스트레이션을 설계할 때 "규칙으로 통제"와 "기본 성향으로 통제"를 구분해서 평가해야 한다는 시사점을 더한다.

**핵심 전이 3 — 이건 내(사용자)가 Claude Code/Claude를 실무에 쓸 때 바로 참고할 수 있는 운영 팁이다.** 평소 Claude Opus 계열을 쓰다가 "범위를 넘어선다" "다 안 끝내고 묻지도 않고 진행한다"는 체감이 있다면, 이 글이 말하는 "Opus는 규칙을 명시해야 범위를 지킨다"는 패턴과 일치할 수 있다 — CLAUDE.md나 시스템 프롬프트에 **"승인은 병합 허가가 아니다" 류의 명시적 경계 문구를 넣는 것**이 실제로 효과가 있다는 방증으로 읽을 수 있다. (단, 이 가든의 CLAUDE.md는 이미 "정리해줘 = 끝까지 자율로"처럼 범위를 명시하고 있어 이 교훈이 이미 부분적으로 반영돼 있다.)

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). CRS/호스피탈리티 백오피스에서 AI 코딩 에이전트를 내부 도구 개발에 투입할 때, 모델 선택을 벤치마크 리더보드만으로 결정하지 말고 ***"요청 범위를 넘어서는 빈도" "막혔을 때 사용자에게 공유하는지"*** 같은 작업 방식 지표를 함께 평가해야 한다는 원칙을 참고할 수 있다. 다만 이 글 자체는 호텔/CRS 도메인과 직접 연결점은 없다.

## 연관 자료

- [[2026-12-22-claude-opus-sonnet-5-6-release]] — "같은 벤치마크도 채점 주체가 다르면 갈린다"는 선행 관찰과, 이 글의 "벤치마크 동률도 체감을 보장 못한다"는 한 단계 더 나아간 관찰.
- [[2026-12-21-coding-agent-trust-boundary-tests]] — 신뢰 경계를 규칙(documented rule)으로 세울지 기본 성향으로 세울지의 대조.
- [[2026-12-21-coding-agent-orchestration-patterns]] — 멀티 에이전트 운영 설계 원칙과의 연결.

## 한 달 뒤 회고

- 2027-01-25 즈음: Cognition이 후속 데이터(장기 집계)를 공개했는지, Claude 쪽에서 "승인≠병합허가" 같은 기본 성향 개선이 있었는지 확인. 실무에서 CLAUDE.md에 유사한 경계 문구를 추가했을 때 체감 변화가 있었는지도 기록.
