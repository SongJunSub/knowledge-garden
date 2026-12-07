---
title: "GeekNews Weekly #387 양자내성암호 전환, 뭐가 급해진 걸까요? — '2048비트 RSA를 AI가 깼다'는 소문이 퍼진 경로를 보면, 이 가든이 12월 내내 쌓은 PQC 노트들의 진짜 위치가 보인다"
source_title: "GeekNews Weekly #387"
source_url: "https://news.hada.io/weekly/202649"
source_name: "GeekNews Weekly (주간 다이제스트)"
referrer_url: "https://news.hada.io/weekly/202649"
published_at: "2026-12-07(추정)"
summarized_at: "2026-12-07"
category: "weekly"
tags: ["geeknews-weekly", "post-quantum-cryptography", "pqc", "rsa", "anthropic", "misinformation", "cirg"]
---
# GeekNews Weekly #387 양자내성암호 전환, 뭐가 급해진 걸까요?
> 출처: [GeekNews Weekly #387](https://news.hada.io/weekly/202649) (GeekNews Weekly) · 정리일 2026-12-07
>
> **출처 한계**: `news.hada.io`는 egress 차단(ENOTFOUND)으로 원문을 열지 못했다. Slack 발췌는 "AI가 RSA를 깼다는 소문이 어떻게 퍼졌나"와 "양자내성암호는 여전히 안전하다"는 두 꼭지를 가리키다 끊겼고(스레드 댓글 4개, 리액션 1), 이번 주 다이제스트에 다른 소식이 더 있었는지는 확인하지 못했다. 이 노트는 ***Slack이 보여준 이 한 가지 테마(PQC 전환 소문 대 사실)만***을 대상으로 한다.

## 한 줄 요약

**이번 위클리가 다룬 "AI가 RSA를 깼다"는 소문은, Anthropic이 11월 30일 공개한 격자 암호 이론 논문 4편을 11월 29일 공개된 CIRG(Cryptography Incident Review Group) 웹사이트가 먼저 알렸고, 그 사이 공백을 SNS 추측(Elon Musk 포함)이 "2048비트 RSA 해독"으로 과장해 채운 전형적인 와전 사례다 — 실제 결과는 RSA와 무관한 격자 암호 연구였다.**

## 핵심 포인트

- **소문의 발화점**: 2026년 11월 29일 새로 결성된 독립 연구자 21명 그룹 **CIRG**가 공개 웹사이트를 열면서 ***"Anthropic이 암호학에서 큰 발견을 했다"는 기대감***이 먼저 돌았다(WebSearch 교차확인: fastcompany.com).
- **와전 경로**: 앱 개발자 Franz Bruckhoff가 "Anthropic 모델이 2048비트 RSA를 깼다"는 추측을 올렸고, ***Elon Musk가 "몇 명한테서 들었다"***고 반응하며 소문이 증폭됐다(WebSearch 교차확인: wccftech.com).
- **실제 발표(11월 30일)**: Anthropic이 공개한 건 ***격자 암호(lattice cryptography)에 관한 이론 연구 논문 4편***이며, RSA나 실전 공격과는 무관했다. 주류 격자 시스템에 대한 고전적 공격 성능 개선도 없었다고 보고됐다(WebSearch 교차확인: bleepingcomputer.com, tomshardware.com).
- **당사자 해명**: Musk는 이후 ***"이 결과는 RSA와 무관하다, 그 소문은 처음부터 터무니없었다"***고 직접 정리했다(WebSearch 교차확인: wccftech.com).
- **표준 안전성**: ML-KEM 등 ***실제 표준으로 쓰이는 알고리즘은 여전히 안전***하다는 평가가 CIRG와 Anthropic 양쪽에서 공통으로 나왔다 — Slack 발췌의 "양자내성암호는 여전히 안전하다"는 제목과 일치.
- **이 가든의 기존 PQC 노트군과의 관계**: 이 사건(11/29~30)은 이 가든이 이미 다룬 PQC 전환 서사와 ***시간상 바로 앞뒤에 걸쳐 있다*** — [[2026-12-01-anthropic-cirg-lattice-cryptography-assessment]](CIRG 평가 자체), [[2026-12-04-pqc-transition-joint-statement-8-companies]](8개사 공동성명), [[2026-12-06-anthropic-openai-joint-statement-cryptography-advances]](발견자 증언 앵글)가 같은 사건을 서로 다른 조각(평가/업계 대응/증언)으로 다뤘고, 이번 위클리는 ***"소문이 퍼진 경로" 자체를 조명하는 네 번째 조각***이다.

## 인상 깊은 문장

> "I will say that the result does not concern RSA; I think it's okay to defuse that rumor since it was silly to begin with." (Elon Musk, wccftech.com 재인용, WebSearch 교차확인)

## 댓글

GeekNews 원문(hada.io) 댓글 수는 WebFetch 차단으로 확인하지 못했다. Slack 스레드에는 댓글 4개·리액션 1개가 달려 있었으나 본문은 받지 못했다. 이 소문 확산 경위는 bleepingcomputer·tomshardware·cybernews·pcrisk·wccftech·fastcompany 등 ***6개 이상의 독립 매체가 거의 동일한 타임라인(11/29 CIRG 공개 → 소문 확산 → 11/30 Anthropic 논문 공개 → RSA 무관 확인)***으로 일치해, 사실관계 자체의 신뢰도는 높다고 판단한다. **다만 평가의 톤은 매체마다 갈린다** — 일부는 "소문이 과장된 공포였을 뿐"이라 정리하고, 일부(technologyreview.com)는 결과 자체를 "galactic(엄청난)" 하다고 평가해 "소문은 틀렸지만 결과 자체는 작지 않다"는 더 미묘한 입장을 취한다. 이 차이를 단일 결론으로 뭉개지 않고 남겨둔다.

## 내 생각 · 적용점

- **전이 1 — 벤더발 보안/암호학 소식은 "발표 공백기"에 가장 쉽게 왜곡된다**: CIRG 웹사이트 공개(11/29)와 Anthropic 실제 논문 공개(11/30) 사이의 ***하루라는 공백***이 소문이 자리 잡을 틈을 만들었다. 이는 이 가든이 반복해서 세우는 원칙("벤더 발표의 1차 소스가 나오기 전 2차 추측에 과도하게 반응하지 않는다")을 다시 확인해준다.
- **전이 2 — 같은 사건을 다루는 여러 노트를 쓸 때는 "압축"이 아니라 "이 노트가 메우는 공백이 뭔지"로 가치를 판단한다**: [[2026-10-19-geeknews-weekly-380-torvalds-folio-refcount-followup]]이 먼저 세운 원칙("다이제스트 노트의 가치는 선행 노트의 어느 불확실성을 줄였는가")을 그대로 따르면, 이 노트의 기여는 ***"소문이 어떻게 퍼졌는가"라는 경위 서사***를 기존 PQC 노트군에 추가한 것이다 — 평가([[2026-12-01-anthropic-cirg-lattice-cryptography-assessment]])나 업계 대응([[2026-12-04-pqc-transition-joint-statement-8-companies]])과는 다른 축.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**. "소문과 사실을 구분해서 보안 공포에 즉각 반응하지 않는다"는 원칙은, CRS 운영자가 벤더(클라우드·PMS·결제 게이트웨이)발 보안 공지나 SNS 루머를 접했을 때 ***1차 소스(벤더 공식 발표) 공개를 기다렸다가 대응을 결정하는 운영 수칙***으로 그대로 옮길 수 있다. 다만 이번 사건 자체(격자 암호 이론 연구)는 CRS 암호 설정과 직접 접점이 없으므로, 기존 PQC 노트들이 이미 남긴 "TLS/키교환 전환 원칙"을 재작성하지는 않는다.

## 연관 자료

- [[2026-12-01-anthropic-cirg-lattice-cryptography-assessment]] — CIRG의 평가 자체를 다룬 선행 노트, 이번 소문의 발화점(CIRG 웹사이트 공개)과 직결
- [[2026-12-03-nsa-immediate-pqc-transition-recommendation]] — PQC 즉시 전환을 권고한 NSA 발표, 이번 사건과 같은 전환 서사의 한 축
- [[2026-12-04-pqc-transition-joint-statement-8-companies]] — 8개사 공동성명, 같은 11월 말~12월 초 사건을 업계 대응 앵글로 다룸
- [[2026-12-05-got-pqc-haproxy-tls-checker]] — PQC 전환의 실무 점검 도구, "소문이 아니라 실제 설정 여부를 확인한다"는 이 노트의 결론과 같은 방향
- [[2026-12-06-anthropic-openai-joint-statement-cryptography-advances]] — 같은 사건을 발견자 증언 앵글로 다룬 선행 노트
- [[2026-10-17-claude-nist-curve-seed-origin]] — Claude와 암호 표준의 접점을 먼저 다룬 배경 노트
- [[2026-10-19-geeknews-weekly-380-torvalds-folio-refcount-followup]] — "다이제스트 노트는 압축이 아니라 공백을 메운다"는 원칙을 먼저 세운 선행 위클리 노트

## 한 달 뒤 회고

2027-01-07 즈음 — CIRG의 후속 평가나 Anthropic의 추가 해명이 나왔는지, "galactic한 결과"라는 technologyreview.com의 평가와 "소문일 뿐이었다"는 다른 매체들의 평가 중 어느 쪽이 더 정확했는지 점검한다.
