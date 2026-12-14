---
title: "당근의 Inbound Traffic 안정성 향상기: HAProxy → NLB → Istio Ingress Gateway 구간의 타임아웃 트러블슈팅 (당근마켓, 원문 네트워크 차단) — 범인은 애플리케이션이 아니라 그 앞단의 NLB 설정이었다"
source_title: "당근의 Inbound Traffic 안정성 향상기: HAProxy → NLB → Istio Ingress Gateway 구간의 타임아웃 트러블슈팅"
source_url: "https://medium.com/daangn/%EB%8B%B9%EA%B7%BC%EC%9D%98-inbound-traffic-%EC%95%88%EC%A0%95%EC%84%B1-%ED%96%A5%EC%83%81%EA%B8%B0-haproxy-nlb-istio-ingress-gateway-%EA%B5%AC%EA%B0%84%EC%9D%98-%ED%83%80%EC%9E%84%EC%95%84%EC%9B%83-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-ca60c01af1f1"
source_name: "당근마켓 기술 블로그 (Medium, 한국어판. 영문판 동시 게재: https://medium.com/daangn/improving-the-reliability-of-karrots-inbound-traffic-troubleshooting-timeouts-across-haproxy-31b360e38489)"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-14"
category: "backend"
tags: ["daangn", "haproxy", "nlb", "istio", "ingress-gateway", "grpc", "timeout", "troubleshooting"]
---

# 당근의 Inbound Traffic 안정성 향상기: HAProxy → NLB → Istio Ingress Gateway 구간의 타임아웃 트러블슈팅 (당근마켓)

> 출처: [당근의 Inbound Traffic 안정성 향상기](https://medium.com/daangn/%EB%8B%B9%EA%B7%BC%EC%9D%98-inbound-traffic-%EC%95%88%EC%A0%95%EC%84%B1-%ED%96%A5%EC%83%81%EA%B8%B0-haproxy-nlb-istio-ingress-gateway-%EA%B5%AC%EA%B0%84%EC%9D%98-%ED%83%80%EC%9E%84%EC%95%84%EC%9B%83-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-ca60c01af1f1) (당근마켓 기술 블로그) · Slack `#개발-뉴스-dev-news`(TechArticles 봇) 경유 · 정리일 2026-12-14
>
> **출처 한계**: 같은 글의 한국어판과 영문판 두 링크가 Slack에 1분 간격으로 함께 올라와, 번역본이라고 판단해 노트 1개로 통합했다(두 URL 모두 frontmatter `source_name`에 병기). `medium.com`은 WebFetch ENOTFOUND로 열람 불가했고 WebSearch로도 이 구체적 사례는 찾지 못해, Slack 봇의 3줄 불릿 요약에 전적으로 의존했다.

## 한 줄 요약

**당근의 인바운드 트래픽 경로(HAProxy → NLB → Istio Ingress Gateway)에서 특정 호출 pod에서만 발생하던 gRPC 타임아웃의 원인은 애플리케이션 코드가 아니라 NLB 설정이었다 — "특정 pod에서만"이라는 단서가 범인을 애플리케이션 레이어 바깥, 네트워크 경로 중간 지점으로 좁혀준 사례다.**

## 핵심 포인트

- **증상: 특정 호출 pod에서만 발생하는 gRPC 타임아웃** — 모든 트래픽이 아니라 특정 호출 pod에서만 간헐적으로 gRPC 타임아웃이 발생했다. 이 비균일성 자체가 원인 추적의 핵심 단서였을 것으로 보인다(원문 미확인이라 추정).
- **원인: NLB 설정** — 분석 결과 특정 호출 pod에서만 발생한 타임아웃의 원인은 NLB(Network Load Balancer) 설정에 있었다.
- **경로 전체가 용의선상** — HAProxy, NLB, Istio Ingress Gateway로 이어지는 인바운드 경로 전체를 추적 대상으로 삼았다는 점에서, 하나의 컴포넌트만 보지 않고 경로 전체를 가로지르는 디버깅 접근을 취했다.
- **일반 원칙: 복잡한 경로일수록 "어디서" 지연이 생기는지부터** — 클라우드 인프라의 복잡한 트래픽 경로에서 발생하는 네트워크 병목·연결 지연 문제를 추적하는 일반적 방법론으로 이 사례를 제시했다.

## 인상 깊은 문장

> (원문 미열람으로 직접 인용 생략.)

## 댓글

Slack TechArticles 봇이 당근마켓 기술 블로그(Medium)를 직접 긁어온 글로 hada 댓글 수·HN/Lobsters 큐레이션은 해당 없음. 한국어판 스레드에 답글 1개가 달려 있었으나 본문은 확인하지 못했다. NLB 설정의 구체적인 항목(타임아웃 값, 헬스체크 설정, Cross-Zone 여부 등 어느 쪽이었는지)은 원문 미열람으로 이 노트에 담지 못한 가장 큰 공백이다.

## 내 생각 · 적용점

### 핵심 전이 1 — 같은 회사, 같은 Istio 스택에서 반복되는 "트래픽은 반드시 샌다"는 교훈

[[2026-12-03-daangn-istio-xds-propagation-delay]]는 "배포 중 503"의 원인이 애플리케이션이 아니라 Istio 제어 평면(istiod)에서 데이터 평면(Envoy)으로 설정이 전파되는 지연이었음을 밝혔다. 이번 글도 구조가 똑같다 — **겉으로 보이는 증상(타임아웃, 503)의 원인이 애플리케이션 코드가 아니라 그 앞단의 인프라 레이어(NLB, xDS 전파)에 있었다.** 같은 회사가 인바운드 트래픽 경로의 서로 다른 지점(NLB ↔ Istio 제어 평면)에서 같은 교훈을 반복해서 얻고 있다는 점이, 이 경로 자체가 당근 인프라의 상시 관찰 대상임을 보여준다.

### 핵심 전이 2 — "특정 pod에서만"이라는 단서의 일반적 가치

비균일하게 발생하는 장애(모든 요청이 아니라 일부 pod·일부 시간대에만)는 종종 애플리케이션 로직이 아니라 그 바깥의 인프라 설정(로드밸런서, 네트워크 정책)에서 원인을 찾아야 한다는 신호다. 이는 디버깅 전략 자체의 일반 원칙으로, CRS의 간헐적 타임아웃 이슈를 다룰 때도 "균일한가 비균일한가"를 먼저 확인하는 체크리스트로 쓸 수 있다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS가 다수의 OTA·PMS 연동을 거쳐 들어오는 인바운드 API 호출에서 "특정 커넥션/특정 시간대에만" 간헐적 타임아웃이 발생한다면, 애플리케이션 로직보다 먼저 로드밸런서·Ingress 설정(타임아웃 값, 커넥션 재사용 정책)을 의심해 보는 체크리스트로 이 사례를 참고할 수 있다. 특히 멀티 리전·멀티 계정으로 트래픽이 여러 레이어를 거치는 구조라면 "어느 레이어에서 지연이 발생하는가"를 구간별로 분리해 추적하는 접근이 그대로 유효하다.

## 연관 자료

- [[2026-12-03-daangn-istio-xds-propagation-delay]] — 같은 당근마켓, 같은 인바운드 트래픽 경로(Istio)에서 "증상은 애플리케이션이지만 원인은 인프라 레이어"였던 선행 사례

## 한 달 뒤 회고

*(2027-01-14 즈음 — 원문을 열람할 수 있게 되면 NLB 설정의 구체적 원인 항목을 확인하고, 당근의 인바운드 트래픽 경로(HAProxy/NLB/Istio) 관련 노트가 더 쌓이는지 추적한다.)*
