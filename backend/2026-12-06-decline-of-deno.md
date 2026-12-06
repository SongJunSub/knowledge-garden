---
title: "Deno의 몰락 (Kitson Kelly, 전 Deno 3번째 직원 추정) — Node 호환성이라는 중력이, 이번엔 전직 내부자의 입으로 다시 확인된다"
source_title: "Deno의 몰락"
source_url: "https://news.hada.io/topic?id=38418"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38418"
published_at: "2026-12-06 (Slack 공유일 기준 추정)"
summarized_at: "2026-12-06"
category: "backend"
tags: ["deno", "cloudflare", "javascript-runtime", "node-compat", "fresh", "출처한계"]
---
# Deno의 몰락 (Kitson Kelly, 전 Deno 3번째 직원 추정)
> 출처: [Deno의 몰락](https://news.hada.io/topic?id=38418) (GeekNews 경유) · 정리일 2026-12-06

## 한 줄 요약

**Deno의 초기 기여자이자 3번째 직원으로 알려진 Kitson Kelly가, 팀 전체의 Cloudflare 합류(2026-10-09)를 계기로 "Deno가 왜 독립 런타임으로 자리 잡지 못했는가"를 돌아본다 — 이 레포가 이미 추적해온 "원칙 포기 → 팀 흡수 → 유산 평가 → 커뮤니티 반란"의 4부작에, 이번엔 내부자 시점의 5번째 장이 더해진다.**

## 핵심 포인트

- **Kitson Kelly**는 Deno의 초기 기여자·3번째 직원으로 소개되며(러시아어 매체 tproger.ru가 그렇게 표현했다고 WebSearch로 확인), 2026-10-09 Deno 팀 전체의 Cloudflare 합류 발표를 계기로 "독립 런타임으로서 Deno가 왜 자리 잡기 어려웠는가"를 회고함
- **Node.js 호환성의 딜레마** — 기존 npm 패키지 생태계와 함께 쓰이려면 Node 호환성이 필요했지만, 호환성을 높이는 데 쓸 인력·시간이 늘수록 Deno만의 기능을 발전시키기 어려워지는 구조적 함정이 있었다고 짚음
- **런타임 내장 언어 서버·문서화 도구**는 AI 코딩 에이전트에도 유용했지만, 이 글에 따르면 대규모 인력 이탈 이후 **Fresh 2(Deno 공식 웹 프레임워크) 개발 정체** 같은 생태계 어려움이 드러났다고 함(발췌 이후 끊김)

## 인상 깊은 문장

> "Node.js 호환성은 기존 패키지 생태계와 함께 쓰이려면 필요했지만, 호환성을 높이는 데 쓸 인력과 시간이 늘수록 Deno만의 기능을 발전시키기 어려워지는 딜레마가 있었음" (Slack 발췌 요약)

## 댓글

hada.io 원문 댓글 수 미확인(원문 접속 차단). **출처 한계**: `news.hada.io`가 이 세션에서 WebFetch로 접근 불가해 Slack 발췌 4개 불릿만으로 작성했고, 발췌가 중간에 끊겨 Fresh 2 정체의 구체적 내용·글의 결론은 확인하지 못했다. WebSearch로 Kitson Kelly 본인의 블로그(`kitsonkelly.com`)가 실재하고 Deno 관련 글("fresh-2-deploy-ea", "leaving-deno-land")을 여럿 썼다는 것까지는 확인했지만, `kitsonkelly.com` 자체도 이 세션에서 WebFetch가 막혀(ENOTFOUND) **이 글이 정확히 그의 어느 포스트인지, 제목·정확한 발행일은 1차 확인하지 못했다**. 다만 "Fresh 2 개발이 Node/npm 호환성 관련 하부 기술 문제로 지연됐다"는 핵심 주장은 Deno 공식 블로그의 별도 포스트("an update on fresh")가 같은 취지로 짚고 있어 — 저자 신원 특정은 불확실하지만 **핵심 사실관계는 독립적으로 교차확인됐다.**

## 내 생각 · 적용점

- **전이 1 — 이 레포의 Deno 연대기에 "내부자의 사후 평가"라는 5번째 장이 붙는다**: [[2026-10-06-deno-friendship-over-node-best-friend]](원칙 포기 비판) → [[2026-10-10-deno-team-joins-cloudflare]](팀 전체 흡수, Dahl 본인의 "Node 호환 중력" 자인) → [[2026-10-18-thank-you-deno-javascript-ecosystem-competition]](패자에게 공을 돌리는 경쟁 예찬) → [[2026-10-21-ende-deno-community-fork-drops-node-compat]](원칙을 되찾으려는 커뮤니티 포크)로 이어진 흐름에, 이번 글은 ***"내부에서 그 과정을 직접 겪은 사람의 회고"***를 더한다. 앞의 네 노트가 전부 외부 관찰자(경쟁사 CEO, 2차 보도)의 해석이었다면, 이 글은(신원이 100% 확정되진 않았지만) 당사자에 가장 가까운 시점이라는 점에서 다른 무게를 가진다.
- **전이 2 — "Node 호환 중력"이라는 같은 진단이 세 번째로 독립 반복된다**: [[2026-10-10-deno-team-joins-cloudflare]]가 인용한 Dahl 본인의 "Node 호환성이라는 중력에 빨려 들어갔다"는 자기비판, [[2026-10-21-ende-deno-community-fork-drops-node-compat]]가 그 자인을 근거로 포크를 정당화한 것에 이어, 이 글의 "호환성에 쓸 인력이 늘수록 차별화할 여력이 줄었다"는 서술이 세 번째 독립 소스에서 같은 패턴을 반복한다. **한 사람의 주장이 아니라 여러 입에서 같은 구조적 진단이 나온다는 점에서, 신뢰도가 높은 패턴으로 봐도 될 것 같다.**

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다 — CRS 백엔드 런타임 선택 자체에 이 글이 당장 영향을 주지 않는다. 다만 전이 가능한 원칙 하나: ***"생태계 호환성 확보"와 "차별화 기능 개발"은 같은 인력 풀을 두고 경쟁하는 자원 경쟁 관계***라는 진단은, CRS가 레거시 PMS·OTA 연동 호환성을 넓히는 작업과 자체 차별화 기능 개발 사이에서 팀 역량을 배분할 때도 그대로 적용된다 — "호환성 넓히기"가 무한정 늘어나면 정작 차별화할 자원이 바닥난다는 경고로 참고할 만하다.

## 연관 자료

- [[2026-10-06-deno-friendship-over-node-best-friend]] — Deno가 원칙을 하나씩 포기하며 정체성을 잃었다는 선행 비판
- [[2026-10-10-deno-team-joins-cloudflare]] — Dahl 본인의 "Node 호환 중력" 자인과 팀 전원의 Cloudflare 합류
- [[2026-10-18-thank-you-deno-javascript-ecosystem-competition]] — 같은 사건을 "제품은 졌지만 압력은 남았다"로 평가한 경쟁사 CEO의 글
- [[2026-10-21-ende-deno-community-fork-drops-node-compat]] — 원칙을 되찾으려는 커뮤니티 포크, 이 글이 짚는 "중력"을 실제로 벗어나려는 시도

## 한 달 뒤 회고

2027-01-06 즈음 — `kitsonkelly.com` 접속이 가능해져 이 글의 정확한 출처·제목·발행일을 1차 확인했는지, Fresh 2 개발 정체가 실제로 해소됐는지, Ende 등 커뮤니티 포크가 이 "호환성 중력" 진단에 대한 실질적 대안이 됐는지 확인한다.
