---
title: "Claude Desktop이 개인 대화 제목을 외부 사기 탐지 업체 Sift Science에 전송한 기록 발견 - CNAME 우회로 Anthropic 서브도메인을 경유"
source_title: "확인 불가 (macOS 사용자의 로컬 캐시 분석 제보, 원본 파일 공개)"
source_url: "확인 불가"
source_name: "GeekNews(id=40071) 경유"
referrer_url: "https://news.hada.io/topic?id=40071"
published_at: "확인 불가"
summarized_at: "2027-01-01"
category: "ai"
tags: ["anthropic", "claude-desktop", "privacy", "sift-science", "cname-cloaking", "third-party-data-sharing"]
---

# Claude Desktop이 개인 대화 제목을 외부 사기 탐지 업체 Sift Science에 전송한 기록 발견

> 출처: 원문 미확인(macOS 사용자 제보, GeekNews 경유 news.hada.io/topic?id=40071) · 정리일 2027-01-01
>
> **출처 한계**: `news.hada.io`가 이 세션 egress 정책상 접속 불가해 제보자의 원본 공개 파일과 Anthropic의 공식 대응(있다면)을 확인하지 못했다. 제보자 신원·검증 방법론(네트워크 캡처인지 로컬 캐시 파일 직접 열람인지)의 세부는 Slack 봇 요약 이상으로 확인하지 못했다. **이것은 n=1 제보**이며, 모든 Claude Desktop 사용자·모든 플랫폼에 동일하게 적용되는지는 확인되지 않았다(제보는 macOS 기준).

## 한 줄 요약

**한 macOS 사용자가 Claude Desktop의 로컬 캐시에서 개인 대화 제목이 외부 사기 탐지 업체 Sift Science로 전송된 기록을 발견했다 — 건강 관련 질문이 드러나는 대화 제목, 계정 UUID, 대화 URL, 기기·브라우저 지문 등 약 75개 항목이 암호화 없이 하나의 요청에 담겼고, Anthropic 자체 서브도메인으로 DNS CNAME 우회까지 동원됐다.**

## 핵심 포인트

- 제보자가 Claude Desktop의 로컬 캐시에서 ***개인 대화 제목이 외부 사기 탐지 업체 Sift Science로 전송된 기록***을 발견하고 원본 파일을 공개했다.
- 건강 관련 질문이 드러나는 대화 제목과 Claude 계정 UUID, 대화 URL, 기기·브라우저 지문 등 ***약 75개 항목***이 하나의 요청에 포함됐으며, 메시지 본문 자체는 포함되지 않았다.
- 대화 제목은 HTTPS 요청의 ***URL 매개변수에 별도 암호화 없이*** 포함돼, 수신 업체가 내용을 그대로 읽을 수 있는 형태였다.
- Sift 스크립트는 ***DNS CNAME을 이용해 Anthropic 자체 하위 도메인*** (`s-cdn.anthropic.…`로 추정, 발췌 절단)을 경유했다 — 이는 광고·추적 차단 도구가 제3자 도메인을 식별해 차단하는 것을 우회하는 전형적인 "CNAME 클로킹(cloaking)" 기법이다.

## 인상 깊은 문장

> "Sift 스크립트는 DNS의 CNAME을 이용해 Anthropic 자체 하위 도메인인 `s-cdn.anthropic.…" (Slack GN⁺ 발췌, 문장 절단)

## 댓글

`news.hada.io` 전면 차단으로 hada 댓글 수·반응 확인 불가. **정직하게 밝혀야 할 한계**: Anthropic의 공식 해명이나 대응(중단 여부, 수집 목적 설명)이 있었는지를 이번 배치 발췌만으로는 확인하지 못했다. 다만 이 사건은 [[2026-12-29-anthropic-claude-desktop-device-telemetry-halt]]가 다룬 "Windows Claude Desktop 기기정보 수집 테스트"와 ***별개의 사건***으로 보인다 — 전자는 기기 식별자·네트워크 설정 등 디바이스 핑거프린팅이 목적(계정 재판매자 탐지)이었고, 이번 건은 대화 제목이라는 ***콘텐츠에 가까운 데이터***가 암호화 없이 제3자 사기탐지 업체로 직접 전송됐다는 점에서 성격이 더 무겁다. 두 사건을 같은 것으로 혼동하지 않도록 구분해 적는다.

## 내 생각 · 적용점

이 가든의 Anthropic 백래시 계열과 바로 연결된다. [[2026-12-29-anthropic-claude-desktop-device-telemetry-halt]]가 "기기 정보 153회 조회"라는 과도한 수집 범위를 문제 삼았다면, 이 글은 ***그보다 한 단계 더 나아가 콘텐츠성 데이터(대화 제목)가 암호화도 없이 제3자에게 넘어갔다***는 점에서 심각도가 다르다. 또한 [[2026-12-31-gary-marcus-anthropic-lost-its-way]]가 인용했던 텔레메트리 사건이 "완전히 날조된 공격은 아니다"라는 판단 근거가 됐던 것처럼, 이번 건 역시 Anthropic을 둘러싼 프라이버시 논란이 산발적 음모론이 아니라 ***반복적으로 실제 근거를 가진 사건으로 쌓이고 있다***는 패턴을 강화한다. CNAME 클로킹이라는 기법 자체도 흥미로운 전이점이다 — 사용자의 추적 차단 도구를 우회하려는 의도가 설계에 반영됐다는 것은, "수집 범위"뿐 아니라 "수집 사실을 사용자가 알아채기 어렵게 만들려는 의도"까지 함께 봐야 한다는 뜻이다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). CRS/PMS가 AI 어시스턴트나 사기 탐지 솔루션을 도입할 때, (1) 제3자 사기탐지 업체와 데이터를 공유한다면 전송 구간 암호화와 최소 수집 원칙을 반드시 지키고, (2) 추적 차단을 우회하기 위한 CNAME 클로킹 같은 기법은 투명성 원칙에 정면으로 반하므로 쓰지 않아야 한다는 반면교사로 참고. 고객 예약·문의 데이터에 민감정보(건강·결제 관련)가 섞일 수 있는 호스피탈리티 도메인 특성상, 벤더가 "대화 제목만 보낸다"는 식의 최소화 주장도 검증 없이 신뢰하면 안 된다는 경계로 남긴다.

## 연관 자료

- [[2026-12-29-anthropic-claude-desktop-device-telemetry-halt]] — 같은 제품(Claude Desktop)의 선행 프라이버시 사건, 성격은 다름(기기 핑거프린팅 vs 대화 제목 전송).
- [[2026-12-31-gary-marcus-anthropic-lost-its-way]] — Anthropic 백래시 계열의 전날 노트, 텔레메트리 사건을 인용.

## 한 달 뒤 회고

2027-01-31 즈음: Anthropic의 공식 해명·중단 발표가 나왔는지, 이 건이 macOS 외 플랫폼에서도 재현되는지, Sift Science 쪽 입장이 공개됐는지 확인한다.
