---
title: "신지모루의 AWS Quick 활용 사례, 전산개발팀 업무비서에서 현업이 직접 만드는 AI 업무 도구까지 (AWS 기술블로그, 회사명 자체 교차확인 실패) — MCP로 공식 커넥터 없는 사내 시스템까지 연결 범위를 넓힌다"
source_title: "신지모루의 AWS Quick 활용 사례: 전산개발팀 업무비서에서 현업이 직접 만드는 AI 업무 도구까지"
source_url: "https://aws.amazon.com/ko/blogs/tech/sinjimoru-aws-quick-erp-workflow-automation/"
source_name: "AWS 기술블로그 (Slack #개발-뉴스-dev-news, TechArticles 봇)"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-19"
category: "backend"
tags: ["aws-quick", "erp", "workflow-automation", "mcp", "출처한계"]
---

# 신지모루의 AWS Quick 활용 사례, 전산개발팀 업무비서에서 현업이 직접 만드는 AI 업무 도구까지 (AWS 기술블로그)

> 출처: [신지모루의 AWS Quick 활용 사례: 전산개발팀 업무비서에서 현업이 직접 만드는 AI 업무 도구까지](https://aws.amazon.com/ko/blogs/tech/sinjimoru-aws-quick-erp-workflow-automation/) (AWS 기술블로그) · Slack `#개발-뉴스-dev-news`(TechArticles 봇) 경유 · 정리일 2026-12-19
>
> **출처 한계**: 이 세션은 `aws.amazon.com`에 WebFetch ENOTFOUND로 막혀 원문을 읽지 못했다. WebSearch로 "신지모루"라는 회사명 자체를 전혀 확인하지 못했다 — AWS 공식 Amazon Quick Automate 제품 설명(부서·시스템·서드파티를 가로지르는 멀티에이전트 엔터프라이즈 프로세스 자동화)은 교차확인했지만, 이 특정 회사의 ERP 사례는 TechArticles 봇의 4줄 발췌가 유일한 근거다.

## 한 줄 요약

**신지모루는 AWS Quick을 도입해 전산개발팀의 업무비서 시스템에서 출발했고, 이후 현업 직원이 직접 AI 업무 도구를 만드는 단계로 확산시켰다 — MCP 서버와 API를 활용해 공식 커넥터가 없는 시스템까지 데이터 연결 범위를 넓혀, 수작업 단계를 획기적으로 줄였다고 설명한다.**

## 핵심 포인트

- **도입 배경**: 신지모루가 AWS Quick을 도입해 ERP 데이터 분석과 업무 자동화를 구현.
- **확산 단계**: ***전산개발팀의 업무비서 시스템***에서 시작해, ***현업이 직접 AI 도구를 만드는 단계***로 확산 — 개발팀 전유물이던 자동화 권한이 현업으로 넘어간 변화.
- **연결 범위 확장**: MCP 서버와 API를 활용해 ***공식 커넥터가 없는 시스템까지*** 데이터 연결 범위를 확장.
- **효과(주장)**: 수작업 단계를 획기적으로 줄이고 데이터 기반의 효율적인 업무 환경을 구축했다는 설명(Slack 발췌 절단으로 구체 수치 미확인).

## 인상 깊은 문장

> "MCP 서버와 API를 활용해 공식 커넥터가 없는 시스템까지 데이터 연결 범위를 확장" (Slack 봇 발췌)

## 댓글

이 글은 Slack TechArticles 봇을 통해서만 수집됐고 GeekNews 경유가 아니라 hada 댓글 수 자체가 존재하지 않는다. **출처 한계(중요)**: "신지모루"라는 회사명은 WebSearch로 전혀 확인되지 않았다 — 비상장·소규모 기업이라 검색 노출이 적을 가능성이 있다. 구체 수치("획기적으로 줄였다"가 몇 퍼센트인지)는 전형적인 벤더 사례 홍보 표현이라 원문 없이는 검증 불가.

## 내 생각 · 적용점

### 핵심 전이 1 — 같은 배치의 AWS DB 접근통제 글 2건과 "MCP로 연결 범위 확장"이라는 같은 축

이번 배치에서 함께 정리한 [[2026-12-19-aws-kerberos-ldap-database-access-control]]·[[2026-12-19-aws-active-directory-database-access-control]]은 "누가 어디까지 접근할 수 있는가"를 다뤘다면, 이 글은 "무엇에 연결할 수 있는가"를 다룬다 — ***접근 통제와 연결 범위 확장은 동전의 양면***이라, MCP로 공식 커넥터 없는 시스템까지 연결 범위를 넓힐수록 그만큼 접근 통제 설계도 같이 촘촘해져야 한다는 걸 세 글을 겹쳐 읽으면 알 수 있다.

### 핵심 전이 2 — [[2026-09-22-mcp-was-always-a-bad-idea]]의 절충안이 실제 기업 사례로 등장

[[2026-09-22-mcp-was-always-a-bad-idea]]에서 "접근 통제가 필요한 상황에선 MCP가 여전히 유효하다"는 절충안을 다뤘는데, 이 글은 바로 그 절충안이 ***"공식 커넥터 없는 사내 시스템을 MCP로 연결한다"***는 구체적 기업 사례로 실현된 모습이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음**: "전산개발팀 전유물이던 자동화를 현업이 직접 만드는 단계로 확산"시키는 흐름과, "공식 커넥터가 없는 레거시 시스템도 MCP로 연결 범위를 넓힌다"는 접근은 온다의 PMS 연동 전략에 그대로 참고할 수 있다 — 특히 공식 API가 없는 구형 PMS·OTA 연동을 MCP 서버로 감싸 데이터 흐름을 넓히는 방향은, 현재 사내에서 겪는 "커넥터가 없는 파트너사 시스템" 문제에 직접 적용 가능성이 있다.

## 연관 자료

- [[2026-12-19-aws-kerberos-ldap-database-access-control]] — "연결 범위 확장"의 짝인 "접근 통제" 쪽 사례
- [[2026-12-19-aws-active-directory-database-access-control]] — 같은 접근 통제 축
- [[2026-09-22-mcp-was-always-a-bad-idea]] — "접근 통제 필요 시 MCP가 유효하다"는 절충안의 배경

## 한 달 뒤 회고

*(2027-01-19 즈음 — "신지모루"의 정체가 확인됐는지, 사내에서 MCP로 커넥터 없는 파트너 시스템을 실제로 연결해본 사례가 생겼는지 점검.)*
