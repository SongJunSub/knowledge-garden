---
title: "AWS 환경에서의 양자 내성 암호(PQC) 전환 가이드 - 파악·적용·cBOM 관리라는 3단계"
source_title: "AWS 환경에서의 양자 내성 암호(PQC) 전환 가이드"
source_url: "https://aws.amazon.com/ko/blogs/tech/post-quantum-cryptography-migration-on-aws/"
source_name: "AWS 기술 블로그(한국)"
referrer_url: "Slack #개발-뉴스-dev-news (TechArticles 봇)"
published_at: "2026-12-30"
summarized_at: "2026-12-30"
category: "backend"
tags: ["post-quantum-cryptography", "aws", "ml-kem", "ml-dsa", "cbom", "security-migration"]
---

# AWS 환경에서의 양자 내성 암호(PQC) 전환 가이드

> 출처: [AWS 환경에서의 양자 내성 암호(PQC) 전환 가이드](https://aws.amazon.com/ko/blogs/tech/post-quantum-cryptography-migration-on-aws/) (AWS 기술 블로그) · 정리일 2026-12-30
>
> **출처 한계**: `aws.amazon.com` egress 차단으로 원문 직접 확인은 못 했다. Slack TechArticles 봇이 원문을 읽고 작성한 요약에 의존했고, NIST 표준·ML-KEM·ML-DSA 같은 용어는 실제 NIST PQC 표준화 결과와 일치하는 일반적으로 알려진 사실이라 봇의 요약이 허구는 아닐 가능성이 높다고 판단했다. 다만 AWS가 실제로 제시한 구체적 서비스별 적용 범위·일정은 확인하지 못했다.

## 한 줄 요약

**양자 컴퓨터가 현재 암호 체계를 위협할 미래에 대비해, AWS가 "현황 파악 → 적용·검증 → cBOM으로 운영 관리"라는 3단계 PQC(양자 내성 암호) 마이그레이션 전략을 제시했다.**

## 핵심 포인트

- 양자 컴퓨팅 발전이 기존 암호 체계(RSA, ECC 등)에 잠재적 위협이 될 수 있다는 전제에서 출발.
- NIST 표준 알고리즘인 **ML-KEM**(키 교환), **ML-DSA**(서명)을 선제적으로 적용할 것을 권장.
- 전환 단계: ① 현재 암호화 체계 파악 및 우선순위 식별 → ② 저장/전송 데이터에 PQC 적용 및 검증 → ③ **cBOM(암호화 자재 명세서, Cryptography Bill of Materials)**으로 전환된 체계를 지속 관리.
- 전송 구간은 하이브리드 키 교환(기존 + PQC 병행), 인증·서명에는 ML-DSA를 우선 적용.
- 서비스별 특성에 맞춰 단계적으로 마이그레이션할 수 있는 가이드와 검증 환경을 제공한다고 밝힘.

## 인상 깊은 문장

> "암호화 자재 명세서(cBOM)를 활용해 전환된 체계를 체계적으로 관리하고 운영한다." (Slack 봇 요약, 원문 재인용 여부 미확인)

## 댓글

원문 접속 차단으로 실제 반응은 확인 못 했다.

## 내 생각 · 적용점

이 가든에는 이미 PQC/암호 관련 글이 세 개 있다 — [[2026-12-04-cloudflare-post-quantum-transition-2027]](Cloudflare의 PQC 전환 일정), [[2026-12-12-cryptographers-demand-model-access-anthropic-openai]], [[2026-12-28-google-gemini-cryptography-restriction]](AI 모델의 암호 공격 연구 제한). 흥미로운 대조는, 앞의 두 글이 "**AI가 암호를 깨는 것**을 막으려는" 움직임이라면, 이번 AWS 글은 "**양자 컴퓨터가 암호를 깨는 것**에 대비하려는" 움직임이라는 점이다. 둘 다 2026년 말 시점에 "현재의 암호 체계가 곧 깨질 수 있다"는 공통 위협 인식에서 나온 반응이지만, 위협의 주체(AI vs 양자 컴퓨터)가 다르다. **cBOM**이라는 아이디어(SBOM의 암호화 버전)는 "무엇을 어떤 알고리즘으로 암호화하고 있는지"를 자산 목록처럼 관리한다는 점에서, 기술부채를 눈에 보이게 만드는 좋은 패턴이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음.** CRS·PMS가 다루는 결제 카드 정보(PCI-DSS 영역)는 장기간 저장되는 데이터라, "지금 당장"보다 "10년 뒤 양자 컴퓨터가 등장했을 때 지금 암호화해 저장한 데이터가 깨질 수 있다"는 **harvest now, decrypt later** 위협에 노출돼 있다. 결제·개인정보를 다루는 시스템이라면 "지금 쓰는 암호 알고리즘 목록(cBOM 개념)"부터 정리해두는 것이 이 글이 주는 가장 실질적인 첫걸음이다.

## 연관 자료

- [[2026-12-04-cloudflare-post-quantum-transition-2027]] — Cloudflare의 PQC 전환 일정, 같은 기술(ML-KEM/ML-DSA)을 CDN 레이어에서 적용하는 사례.
- [[2026-12-28-google-gemini-cryptography-restriction]] — 위협의 주체가 "AI"로 다른, 암호 안전성에 대한 거울상 대응.

## 한 달 뒤 회고

2027-01-30 즈음: AWS가 실제로 cBOM 관련 서비스나 도구(예: KMS 통합)를 출시하는지, 아니면 가이드 수준에 머무는지 확인한다.
