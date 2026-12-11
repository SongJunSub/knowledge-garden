---
title: ".NET Framework NemesIIS(CVE-2026-142748), 인증 없이 ASP.NET 런타임 컴파일로 원격 코드 실행(GeekNews 경유, Rapid7·Picus Security·MSRC 패치 교차확인) — 보도 시점엔 이미 패치가 나와 있었다"
source_title: "NemesIIS (CVE-2026-142748): Critical ASP.NET Unauthenticated RCE Explained"
source_url: "https://www.picussecurity.com/resource/blog/cve-2026-142748-nemesiis-asp-net-unauthenticated-rce-explained"
source_name: "Picus Security"
referrer_url: "https://news.hada.io/topic?id=38721"
published_at: "2026-12-09"
summarized_at: "2026-12-11"
category: "backend"
tags: ["dotnet", "aspnet", "rce", "cve", "legacy-system", "security"]
---
# .NET Framework NemesIIS(CVE-2026-142748), 인증 없이 ASP.NET 런타임 컴파일로 원격 코드 실행

> 출처: [NemesIIS (CVE-2026-142748): Critical ASP.NET Unauthenticated RCE Explained](https://www.picussecurity.com/resource/blog/cve-2026-142748-nemesiis-asp-net-unauthenticated-rce-explained) (Picus Security, WebSearch로 Rapid7·Cloudflare Radar와 교차확인) · 정리일 2026-12-11

## 한 줄 요약

**"NemesIIS"라 불리는 CVE-2026-142748은 .NET Framework의 ASP.NET 런타임(동적) 컴파일 파이프라인에 있는 CWE-94 코드 주입 취약점으로, 조작된 요청 경로 하나만으로 인증 없이 웹 애플리케이션 권한의 코드를 실행할 수 있으며, Microsoft는 Slack 발췌가 다루지 않은 사실 — 2026년 12월 8일자 보안 업데이트로 이미 패치를 배포했다.**

## 핵심 포인트

- **공격 경로** — 공격자는 ASP.NET 동적 컴파일 과정에서 생성되는 소스 코드의 컴파일러 지시문을 특수 문자로 이스케이프시켜, 요청 하나로 코드를 주입한다. 사용자 상호작용도, 인증도 필요 없다.
- **조건부 노출** — 영향을 받으려면 애플리케이션이 ***런타임 컴파일을 허용***해야 한다. ASP.NET Core와 .NET 5 이상은 이 파이프라인을 쓰지 않아 영향 밖이다 — 레거시 ASP.NET(.NET Framework 3.5, 4.6.2~4.8.1) 전용 취약점.
- **CVSS 9.8, 그러나 이미 패치됨** — Slack 발췌에는 "우회책 없음"만 언급됐지만, 교차확인 결과 Microsoft는 2026-12-08 보안 업데이트(Windows Server 2025용 KB5137282, Windows Server 2022·.NET Framework 3.5/4.8.1용 KB5137284)로 패치를 이미 공개했다. GeekNews 보도(12월 9~11일경)는 패치 공개 다음 날이거나 이후였던 셈.
- **WAF 규칙은 보완책일 뿐** — Cloudflare가 이 CVE용 규칙을 냈지만, 이는 ***패치의 대체물이 아니라 임시 완화책***이다. 패치 적용이 우선이다.
- **영향 범위 불일치** — 소스마다 영향받는 .NET Framework 버전 표기가 조금씩 다르다(3.5, 4.6.2~4.7.2, 4.8, 4.8.1 등). 패치 전이라면 Microsoft Security Update Guide의 CVE-2026-142748 항목을 1차 소스로 확인해야 한다.

## 인상 깊은 문장

> "The application must use ASP.NET runtime compilation for an affected version to be remotely reachable." — Rapid7 분석, WebSearch 교차확인

## 댓글

**원문(GeekNews 토픽)은 이 세션에서 ENOTFOUND로 접속 불가.** Slack 발췌는 CVE 번호·영향 범위·심각도만 다뤘고 패치 여부는 언급하지 않았다. WebSearch로 Picus Security·Rapid7·Cloudflare Radar·TheHackerNews 등을 교차확인한 결과, Microsoft가 보도 시점 이전(12/8)에 이미 패치를 배포했다는 사실을 추가로 확인했다 — Slack 발췌만 보면 "아직도 뚫려 있다"는 인상을 줄 수 있어, 이 점을 바로잡는 것이 이 노트의 핵심 기여다. hada 댓글 수·반응은 원문 접속 실패로 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — "40년 기술부채" 두 자매품과 같은 패턴: 레거시 파이프라인을 끄지 않은 대가

[[2026-11-05-php2shell-40-years-technical-debt-ai]]와 [[2026-12-11-vulnerability-flood-40-years-tech-debt]]은 모두 "오래 방치된 코드·관행이 AI 시대에 감사받고 있다"는 주장을 편다. NemesIIS도 같은 계열이다 — ASP.NET 런타임 컴파일은 2000년대 초 설계된 기능인데, 그걸 켜둔 레거시 앱이 2026년에도 인증 없는 RCE로 뚫릴 수 있다는 사실 자체가 "기능을 끄지 않은 기술부채"의 실물 사례다.

### 핵심 전이 2 — 재작성 거절 논쟁과 거울상: 이번엔 "꺼두기"조차 안 한 쪽이 틀렸다

[[2026-12-09-economics-doesnt-matter-rewrite]]는 "재작성 거절이 경영진 단기지표 탓이거나, 거절 자체가 옳은 것 둘 중 하나"라는 이분법을 세운다. NemesIIS 케이스는 셋째 선택지를 보여준다 — 재작성까지도 필요 없이, 쓰지 않는 레거시 기능(런타임 컴파일)을 그냥 끄기만 해도 공격면이 줄었을 사례. "재작성 vs 유지"라는 이분법보다 "불필요한 기능 끄기"가 먼저라는 반례로 쓸 만하다.

### Claude 활용 관점

이런 CVE 공개 직후 "우리 코드베이스가 영향받는지" 확인하는 작업(web.config의 `compilation debug=` 설정, .csproj의 타겟 프레임워크 버전, IIS 호스팅 여부를 그렙)은 Claude Code로 몇 분 안에 끝낼 수 있는 전형적인 작업이다 — CVE 번호만 주고 "이 저장소가 영향받는 조건에 해당하는지 찾아봐"라고 시키는 루틴을 패치 공지 수신 시 자동화해둘 만하다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — 온프레미스 PMS·CRS 중 상당수가 구형 Windows Server + .NET Framework 기반으로 운영되는 경우가 실제로 있다. 이런 레거시 자산이 있다면 (1) ASP.NET 런타임 컴파일 사용 여부, (2) .NET Framework 패치 레벨(12/8 업데이트 적용 여부)을 즉시 점검할 가치가 있다. 다만 온다의 현재 스택이 레거시 .NET Framework 기반인지는 확인되지 않았으므로, 일반 원칙("패치 공지 즉시 영향 범위부터 자동 스캔")만 가져간다.

## 연관 자료

- [[2026-11-05-php2shell-40-years-technical-debt-ai]] — 계열, "AI가 40년 기술부채를 감사한다"는 같은 주장의 PHP 사례
- [[2026-12-11-vulnerability-flood-40-years-tech-debt]] — 계열, 같은 주의 "탐지에서 검증·패치 역량으로 병목 이동" 테제
- [[2026-12-09-economics-doesnt-matter-rewrite]] — 대조, "재작성 vs 유지" 이분법에 "불필요 기능 끄기"라는 제3의 선택지를 더하는 반례

## 한 달 뒤 회고

*(2027-01-11 즈음 — 실제 익스플로잇 공개·악용 사례가 나왔는지, 패치 적용률(특히 온프레미스 IIS 서버) 통계가 공개됐는지 확인.)*
