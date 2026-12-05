---
title: "Got PQC? — 웹사이트 TLS 양자내성 키 교환 확인 도구 (HAProxy, GeekNews 경유) — 지원 여부가 아니라 실제로 선택했는지를 보여준다"
source_title: "Got PQC? - 웹사이트가 TLS 연결에 양자내성 키 교환을 쓰는지 확인하는 도구"
source_url: "https://news.hada.io/topic?id=38381"
source_name: "GeekNews (HAProxy 공개)"
referrer_url: "https://news.hada.io/topic?id=38381"
published_at: "2026-12-05 (Slack 공유일 기준 추정)"
summarized_at: "2026-12-05"
category: "ai"
tags: ["post-quantum-cryptography", "tls", "haproxy", "x25519mlkem768", "cdn", "출처한계"]
---
# Got PQC? — 웹사이트 TLS 양자내성 키 교환 확인 도구 (HAProxy, GeekNews 경유) — 지원 여부가 아니라 실제로 선택했는지를 보여준다
> 출처: [Got PQC?](https://news.hada.io/topic?id=38381) (GeekNews, HAProxy 공개) · 정리일 2026-12-05

## 한 줄 요약

**HAProxy가 공개한 웹 도구는 "서버가 양자내성 키 교환을 지원하는가"가 아니라 "TLS 1.3 핸드셰이크에서 실제로 어떤 방식을 선택했는가"를 보여준다 — 지원해도 일반 브라우저 연결에서 기존 방식을 우선 선택하면 노란색으로 경고한다.**

## 핵심 포인트

- HAProxy가 공개한 웹 도구로, 도메인을 입력하면 **TLS 1.3 연결에서 서버가 실제로 선택한 키 교환 방식**을 보여줌
- 양자내성 키 교환이 적용된 연결에서는 **`X25519MLKEM768`**처럼 실제로 선택된 방식을 보여줌. 이 방식은 X25519와 ML-KEM-768을 결합한 것으로, 결과 화면에는 **TLS 버전과 암호 스위트**도 함께 표시됨
- 서버가 양자내성 키 교환을 지원해도 **일반 브라우저 연결에서 기존 방식을 우선 선택**하면 노란색으로 표시함
- CDN이 HTTPS 연결을 처리하는 사이트에서는 **외부에 공개된 CDN의 TLS 설정**이 검(이 지점에서 발췌가 끊겨, CDN 뒤 오리진 서버의 실제 설정과 어떻게 구분해 보여주는지는 확인하지 못했다)

## 인상 깊은 문장

> "서버가 양자내성 키 교환을 지원해도 일반 브라우저 연결에서 기존 방식을 우선 선택하면 노란색으로 표시함" (Slack 발췌 요약)

## 댓글

hada.io 원문 댓글 수·HN/Lobsters 큐레이션 여부 미확인(원문 접속 차단). **출처 한계**: `news.hada.io`가 WebFetch로 접근 불가해 Slack 발췌 불릿(마지막이 "CDN이...검"에서 절단)으로 작성했다. 도구의 정확한 URL(가칭 "Got PQC?")은 WebSearch로도 특정하지 못했다 — HAProxy의 PQC 관련 공식 문서(glossary·블로그)는 확인했지만, 이 체크 도구 자체의 페이지는 검색 결과에 나타나지 않았다. 대신 HAProxy Enterprise 3.2+/Community 3.3+가 하이브리드 PQC를 네이티브로 지원하며 TLS 1.3과 AWS-LC 또는 OpenSSL 3.5+가 필요하다는 배경 정보는 HAProxy 공식 glossary 페이지로 교차 확인했다. 도구 자체의 세부 동작(색상 기준, CDN 구분 방식 등)은 Slack 발췌만을 근거로 한다.

## 내 생각 · 적용점

- **전이 1 — "지원"과 "선택"을 구분하는 게 이 PQC 전환 물결 전체의 핵심 함정이다**: [[2026-12-04-cloudflare-post-quantum-transition-2027]]이 "트래픽의 73%는 보호되지만 인증서는 아직"이라고 짚은 것과 같은 구조다 — 서버가 PQC를 지원한다고 발표해도, 실제 핸드셰이크에서 그 방식이 **협상되고 선택됐는지**는 별개 질문이다. 이 도구는 그 간극을 사용자가 직접 확인하게 해준다.
- **전이 2 — PQC 전환은 "버전만 올리면 되는" 것과 "직접 확인해야 하는" 것으로 나뉜다**: [[2026-12-04-tailscale-v1106-post-quantum-key-exchange]]는 둘 중 하나만 안전해도 되는 이중 키교환 설계로 "버전만 올려도 적용되는" 사례였다. 반면 이 도구는 그 반대편 — **벤더가 지원을 발표해도 내 사이트가 실제로 적용받고 있는지는 스스로 측정해야 한다**는 교훈을 준다. [[2026-12-03-nsa-immediate-pqc-transition-recommendation]]의 "즉시 전환" 권고를 실무에서 검증할 도구로 볼 수 있다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). 온다가 운영하는 B2B 연동 도메인(CRS API, 채널 매니저 엔드포인트)이 CDN을 거치는 경우, 이 도구로 외부에 노출된 TLS 설정이 실제로 PQC를 선택하는지 주기적으로 점검할 수 있다 — 코드 변경 없이 바로 쓸 수 있는 자가진단 도구라는 점에서 다른 CRS 적용 항목보다 실제 운영에 바로 적용 가능성이 높다. 단, 오리진 서버가 아니라 CDN의 설정만 보일 수 있다는 한계는 Slack 발췌에서도 암시돼 있어, 결과를 그대로 "온다 서버가 PQC를 쓴다"로 해석하지 않도록 주의가 필요하다.

## 연관 자료

- [[2026-12-04-tailscale-v1106-post-quantum-key-exchange]] — 버전만 올려도 적용되는 PQC 사례, 이 도구가 다루는 "검증이 필요한" 사례와 대조
- [[2026-12-04-cloudflare-post-quantum-transition-2027]] — "지원"과 "실제 적용"의 간극을 지적한 같은 날 다른 노트
- [[2026-12-03-nsa-immediate-pqc-transition-recommendation]] — 전환을 권고하는 측, 이 도구는 그 권고의 실무 검증 수단
- [[2026-12-03-wireguard-v2-post-quantum-design-review]] — 같은 PQC 전환 물결의 또 다른 설계 사례

## 한 달 뒤 회고

2027-01-05 즈음 — 이 도구의 실제 URL을 확인해 onda.me 연동 도메인 몇 곳에 직접 돌려보고, CDN 뒤 오리진 설정을 구분해서 보여주는지, 노란색/초록색 기준이 Slack 발췌와 일치하는지 점검한다.
