---
title: "OpenMono (Anomaly) — OpenCode를 위해 만든 오픈소스 고정폭 글꼴, Iosevka 기반에 90개 스타일"
source_title: "OpenMono: 오픈 소스 고정폭 글꼴"
source_url: "https://news.hada.io/topic?id=38249"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38249"
published_at: "2026-12-03 (Slack 공유일 기준 추정)"
summarized_at: "2026-12-03"
category: "engineering"
tags: ["font", "monospace", "coding-font", "open-source", "iosevka", "출처한계"]
---
# OpenMono (Anomaly) — OpenCode를 위해 만든 오픈소스 고정폭 글꼴, Iosevka 기반에 90개 스타일
> 출처: [OpenMono: 오픈 소스 고정폭 글꼴](https://news.hada.io/topic?id=38249) (GeekNews 경유) · 정리일 2026-12-03

## 한 줄 요약

**Anomaly가 자신의 코딩 에이전트 도구 OpenCode를 위해 만든 무료 고정폭 글꼴 OpenMono는, Iosevka를 베이스로 점이 있는 `0`과 `i`/`l` 세리프 같은 가독성 디테일을 다듬고, 9가지 굵기 × 5가지 너비로 총 90개 스타일을 TTF/WOFF2로 배포한다.**

## 핵심 포인트

- **OpenMono**는 터미널·편집기부터 앱·웹·그래픽까지 쓸 수 있는 무료 고정폭 글꼴로, Anomaly가 **OpenCode**(자신이 만든 코딩 에이전트/코드 편집 도구로 추정 — 발췌만으론 확인 불가)를 위해 제작했다.
- **Iosevka를 바탕으로** 점이 있는 숫자 `0`, 세리프가 있는 `i`와 `l` 등 글자 모양을 골랐으며, 기본 글자 폭을 Iosevka보다 넓게 잡았다.
- **9가지 굵기와 5가지 너비**, 정자체와 이탤릭체로 총 90개 스타일을 제공하며, 각 스타일을 개별 TTF와 WOFF2 파일로 배포한다.
- 입력 문자의 셀 수를 유지하는 **코드 합자 55개**와 선택형 대체 글자 4개를 지원하며, 6개 문자 범주와 기호를 포함한다(정확한 총 문자 수는 발췌 중간에 끊겨 미확인).

## 인상 깊은 문장

원문 미확보로 생략한다. Slack 발췌는 스펙 나열 형태라 직접 인용할 문장이 없다.

## 댓글

hada.io 원문 접속이 차단되어 댓글 수·HN/Lobsters 큐레이션 여부를 확인하지 못했다. **출처 한계**: `news.hada.io` WebFetch가 ENOTFOUND로 막혀 원문·실제 글꼴 샘플 이미지·라이선스(OFL 여부)를 확인하지 못했다. Slack 발췌도 "3,52…"에서 끊겨, 총 문자 범위·기호 수 등 뒷부분 수치는 확인하지 못했다.

## 내 생각 · 적용점

- **전이 — 코딩 폰트는 "범용 글꼴을 베이스로 가독성 디테일만 다시 깎는" 장르가 됐다**: [[2026-10-21-nordwand-mono-coding-font]](Univers 타이포그래피를 고정폭에 접목), [[2026-11-27-intel-one-mono-font]](저시력 개발자 피드백 반영), [[2026-10-07-d2coding-1-4-0-release]](리거처·0 모양 재정리), [[2026-07-06-jetendard-font-korean-devfont]](JetBrains Mono + Pretendard 조합)까지, 전부 "완전히 새로 그리기"보다 기존 글꼴(Iosevka·JetBrains Mono 등)을 베이스로 특정 불편함 한두 가지만 고치는 방식이다. OpenMono도 같은 계열 — Iosevka의 `0`/`i`/`l` 모양과 좁은 폭이라는 구체적 불편함을 겨냥했다.
- OpenCode라는 자기 도구를 위해 자기 폰트까지 만드는 패턴은 앞서 본 Tecolot(SwiftTerm 만든 사람이 자기 터미널도 만듦, [[2026-12-03-tecolot-macos-native-terminal]])과 같은 결 — 개발자 도구 제작자들이 점점 스택 전체(엔진·UI·폰트)를 자급자족하는 경향이 보인다.
- 억지로 더 끌어오진 않는다. 가독성 개선 그 자체는 가벼운 리소스성 소식이라, 과도한 의미 부여는 지양한다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다. 코딩 폰트 선택이 CRS 운영에 영향을 주는 접점은 없다. 다만 "저시력 사용자 피드백을 설계 단계에 반영"([[2026-11-27-intel-one-mono-font]])이라는 원칙은, CRS 콜센터·프런트 데스크 단말 UI의 접근성 설계에 참고할 원칙 수준으로만 전이 가능하다.

## 연관 자료

- [[2026-10-21-nordwand-mono-coding-font]] — 같은 "범용 폰트 베이스 + 가독성 디테일 교정" 장르.
- [[2026-11-27-intel-one-mono-font]] — 접근성 중심 설계라는 비슷한 동기.
- [[2026-10-07-d2coding-1-4-0-release]] — 0/리거처 가독성 교정이라는 같은 구체적 작업.
- [[2026-12-03-tecolot-macos-native-terminal]] — 같은 날 올라온, 도구 제작자의 자급자족형 스택 구축 사례.

## 한 달 뒤 회고

2027-01-03 즈음, OpenCode·OpenMono가 실제로 널리 쓰이는지, Iosevka 커뮤니티에서 어떻게 받아들여졌는지 원문으로 재확인한다.
