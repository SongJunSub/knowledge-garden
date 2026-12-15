---
title: "호스팅 업체를 옮길 때는 SPF 레코드를 꼭 정리하세요 (GeekNews 경유, 원문 미확인) — 지운 적 없는 include 하나가 사칭 메일을 통과시킨다"
source_title: "미확인 (GeekNews 발췌 + WebSearch 교차확인으로 재구성, 원문 매체·저자 특정 실패)"
source_url: "https://news.hada.io/topic?id=38987"
source_name: "GeekNews 경유, 원문 미확인"
referrer_url: "https://news.hada.io/topic?id=38987&utm_source=slack&utm_medium=bot&utm_campaign=T02M82VMZ"
published_at: "확인 불가"
summarized_at: "2026-12-15"
category: "backend"
tags: ["spf", "email-authentication", "phishing", "dns", "출처한계"]
---
# 호스팅 업체를 옮길 때는 SPF 레코드를 꼭 정리하세요 (GeekNews 경유, 원문 미확인) — 지운 적 없는 include 하나가 사칭 메일을 통과시킨다

> 출처: [호스팅 업체를 옮길 때는 SPF 레코드를 꼭 정리하세요](https://news.hada.io/topic?id=38987) (원문 매체·저자 미확인, GeekNews 경유) · 정리일 2026-12-15

## 한 줄 요약

**호스팅 업체를 이전하면서 지우지 않은 SPF `include` 항목이 남아, 공격자가 그 옛 발송 서버를 통해 조직을 사칭한 이메일을 SPF 검사까지 통과시켜 보낸 실제 사고 사례.**

## 핵심 포인트

- **SPF란** — 도메인을 대신해 메일을 발송할 수 있는 서버를 DNS에 지정하는 방식(`v=spf1 include:_spf.example.com ...`). 지정된 서버가 아니면 그 도메인 이름으로 보낸 메일이 스팸·사칭으로 걸러져야 정상이다.
- **마이그레이션 잔재가 구멍이 됨** — 해당 조직은 기존 호스팅 업체의 메일 발송 기능을 쓰려고 그 업체를 `include`로 등록했다가, 다른 업체로 옮긴 뒤에도 옛 `include` 항목을 그대로 남겨뒀다.
- **공격자가 그 틈을 찾아냄** — 이미 SPF에 등록돼 있지만 더 이상 조직이 실제로 쓰지 않는 발신 경로를 공격자가 발견해, 그 경로로 조직 이름을 사칭한 피싱 메일을 보냈고 SPF 검사를 그대로 통과시킴.
- **WebSearch 교차확인**: 같은 패턴(이전 호스팅 업체의 SPF `include`를 지우지 않아 생기는 위험)은 업계에서 반복적으로 지적되는 문제다. USENIX Security 논문은 "서비스 마이그레이션 후 오래된 SPF 항목을 지우지 않는 관리자"를 주요 오설정 원인으로 꼽고, M3AAWG의 "Managing SPF Records" 가이드도 잘못된 SPF 레코드가 도메인을 메일 사칭에 노출시킨다고 경고한다. 다만 이 Slack 발췌가 가리키는 **원문 글 자체**(저자·매체·발생 조직)는 특정하지 못했다.

## 인상 깊은 문장

> "공격자는 이 설정을 발견하고 기존 호스팅 업체의 발신 경로를 통해 메일을 보냈다" — Slack 발췌 인용(원문 표현은 다를 수 있음)

## 댓글

**원문을 특정하지 못했다.** news.hada.io는 이번 세션 네트워크 허용목록 제한으로 WebFetch ENOTFOUND. WebSearch로 "SPF record cleanup hosting migration phishing"류 키워드를 조합했지만, 이 사고를 보고한 특정 블로그 글이 아니라 AutoSPF·Oracle Cloud·M3AAWG·dmarcian 등 SPF 유지보수 일반론 자료들만 교차확인됐다. hada 댓글 수, HN/Lobsters 큐레이션 여부, 사고를 겪은 조직명은 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이메일 인증 3종 세트의 반복되는 빈틈

이 가든에는 이메일 인증 관련 노트가 여러 개 쌓여 있다. [[2026-06-08-future-of-email-authentication]]이 SPF/DKIM/DMARC 체계 전반을 다뤘고, [[2026-11-09-outlook-dmarc-email-rejection]]은 DMARC 미설정으로 메일이 거부된 반대 방향 실패 사례다. 이 글은 그 중간 지점 — **설정은 했지만 마이그레이션 뒤 정리를 안 해서** 생기는 세 번째 실패 패턴을 보여준다. SPF는 "설정하고 끝"이 아니라 인프라가 바뀔 때마다 재검토해야 하는 **살아있는 레코드**라는 게 세 노트를 관통하는 교훈.

### 핵심 전이 2 — 사칭·피싱 계열과의 연결

[[2026-09-11-slack-phishing-korea-japan-warning]]이 다룬 사칭 피싱과 공격 표면이 다를 뿐 본질은 같다 — **신뢰 체계(여기선 SPF, 거기선 메신저 신뢰)의 설정 잔재나 빈틈**을 공격자가 찾아낸다는 패턴.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음.** 호텔/CRS는 예약 확인·결제 안내 메일을 대량 발송하는데, PMS·CRS·마케팅 자동화 등 여러 벤더가 같은 도메인으로 메일을 보내도록 SPF에 복수 `include`가 쌓이기 쉽고, 벤더 교체 후에도 옛 항목이 남기 쉬운 구조다. 옛 벤더의 SPF 경로가 살아있으면 "예약 확인 메일"을 사칭한 피싱(가짜 결제 요청 등)이 실제 발신 도메인의 SPF 검사를 통과할 위험이 생긴다. 벤더 교체·해지 체크리스트에 **SPF/DKIM include 제거**를 명시적 항목으로 넣을 가치가 있다.

## 연관 자료

- [[2026-06-08-future-of-email-authentication]] — 연쇄, SPF/DKIM/DMARC 체계 전반
- [[2026-11-09-outlook-dmarc-email-rejection]] — 반증/대구, DMARC 미설정으로 메일이 거부된 반대 방향 실패
- [[2026-09-11-slack-phishing-korea-japan-warning]] — 계열, 신뢰 체계의 설정 잔재를 노리는 사칭 패턴

## 한 달 뒤 회고

*(2027-01-15 즈음 — 원문 매체·저자를 특정하고, 벤더 교체 체크리스트에 SPF 정리 항목을 실제로 추가했는지 점검.)*
