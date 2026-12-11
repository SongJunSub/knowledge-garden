---
title: ".NET Framework 취약점으로 ASP.NET에서 인증 없이 원격 코드 실행 가능 (NemesIIS, CVE-2026-142748·Microsoft 외 교차확인, GeekNews 경유) — 패치와 '실제 공격 여부'가 소스마다 엇갈린다"
source_title: "NemesIIS: Critical Unauthenticated Remote Code Execution In Microsoft .NET Framework"
source_url: "https://www.vulncheck.com/blog/cve-2026-142748-nemesiis"
source_name: "VulnCheck 외 (WebSearch 교차확인)"
referrer_url: "https://news.hada.io/topic?id=38721"
published_at: "2026-12-08"
summarized_at: "2026-12-11"
category: "backend"
tags: ["cve-2026-142748", "aspnet", "dotnet-framework", "rce", "nemesiis", "security-patch"]
---
# .NET Framework 취약점으로 ASP.NET에서 인증 없이 원격 코드 실행 가능 (NemesIIS)

> 출처: [NemesIIS: Critical Unauthenticated RCE In Microsoft .NET Framework](https://www.vulncheck.com/blog/cve-2026-142748-nemesiis) (VulnCheck 외, WebSearch 교차확인) · 정리일 2026-12-11

## 한 줄 요약

**CVE-2026-142748("NemesIIS")은 .NET Framework의 ASP.NET 런타임 컴파일 파이프라인에 있는 코드 주입 취약점으로, 런타임 컴파일을 쓰는 ASP.NET 애플리케이션이면 인증 없이 조작된 요청 하나로 웹 애플리케이션 권한의 코드가 실행될 수 있다. Microsoft가 2026년 12월 8일 패치(KB5137282/KB5137284)를 냈지만, 실제 악용 여부는 매체마다 엇갈린다.**

## 핵심 포인트

- **공격 범위의 정확한 조건** — 영향 범위는 .NET Framework 3.5, 4.6.2~4.7.2, 4.8, 4.8.1(.NET 5 이상·.NET Core는 무관)이지만, Rapid7은 "해당 버전을 쓴다는 사실만으로 원격 공격이 가능한 게 아니라 ***ASP.NET 런타임 컴파일을 실제로 사용하는 애플리케이션***이어야 한다"고 조건을 좁힌다 — 영향 범위 표만 보고 과잉 대응하거나, 반대로 조건을 간과해 과소 대응하기 쉬운 지점.
- **패치와 완화책이 이미 나와 있음** — Microsoft가 2026-12-08 Windows Server 2025/2022, .NET Framework 3.5·4.8.1용 보안 업데이트를 공개했고, Cloudflare는 WAF 차단 룰을, Microsoft는 Azure WAF 가이드를 별도로 냈다. 다만 Cloudflare 스스로 이 룰이 "보완 통제일 뿐, 취약한 .NET Framework 자체를 고치는 건 아니"라고 명시한다.
- **실제 공격 여부, 소스 간 불일치** — 영국 NCSC는 "활성 악용이 확인됐다"며 즉각 조치를 촉구하지만, The Hacker News는 "이 취약점을 쓴 공격이 보고되지 않았다"고 반대로 서술한다. 이번 WebSearch로는 이 불일치를 해소하지 못했다 — Microsoft 공식 권고 원문의 최신 악용 상태를 직접 확인해야 한다.
- **"NemesIIS"라는 브랜드 네이밍** — PHP2Shell, Java4Shell처럼 취약점에 "브랜드명"을 붙이는 보안 업계 관행이 이번에도 반복됐다(IIS 위에서 실행된다는 점과 그리스 신화의 네메시스를 결합).

## 인상 깊은 문장

> "an affected .NET Framework version alone does not establish remote reachability; the application must use ASP.NET runtime compilation" — Rapid7 ETR 요약(WebSearch 교차확인)

## 댓글

**원문(`news.hada.io`)은 WebFetch ENOTFOUND로 직접 열람 불가**했다. 위 내용은 VulnCheck, Rapid7, 영국 NCSC, The Hacker News, Picus Security 등 다수 매체의 WebSearch 스니펫을 교차확인했으나, **악용 여부(활성 공격 있음 vs 없음)가 소스 간 정면으로 엇갈린다**는 점을 그대로 남겨둔다 — 이 노트 작성 시점(정리일) 기준으로 어느 쪽이 맞는지 확정하지 못했다. hada 댓글 수·반응도 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 — "브랜드명 붙은 레거시 RCE" 계열의 반복, 그리고 이번 글이 말하는 바로 그 패턴

같은 2026-12-11 배치로 정리한 [[2026-12-11-vulnerability-flood-40-years-tech-debt]]는 "개선 여부는 과거 코드 패치 건수가 아니라 새 코드 품질로 판단해야 한다"고 했다. 이 .NET 취약점은 그 반례에 가깝다 — ***레거시 ASP.NET 런타임 컴파일 파이프라인 자체***가 문제이고, "새로 짜는 코드"로는 해결되지 않는다. [[2026-11-05-php2shell-40-years-technical-debt-ai]]의 PHP2Shell, [[2026-11-18-java4shell-openjdk-base64-decoder-cve]]의 Java4Shell과 함께 "오래된 런타임 파이프라인에 숨어 있던 인증 없는 RCE"라는 같은 계열의 세 번째 사례로 쌓인다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — 국내 호스피탈리티 업계에는 레거시 ASP.NET(특히 WebForms)으로 만들어진 PMS·예약 시스템이 여전히 많다. (1) 런타임 컴파일을 실제로 쓰는지 점검, (2) 해당되면 즉시 KB5137282/KB5137284 패치 적용, (3) 패치 전까지 WAF 보완 룰 적용이라는 3단계 체크리스트로 바로 쓸 수 있다.

## 연관 자료

- [[2026-12-11-vulnerability-flood-40-years-tech-debt]] — 대조, "새 코드 품질로 판단하라"는 원칙이 레거시 파이프라인 자체 결함 앞에서는 통하지 않는 사례
- [[2026-11-05-php2shell-40-years-technical-debt-ai]] — 계열, 브랜드명 붙은 레거시 RCE 계열
- [[2026-11-18-java4shell-openjdk-base64-decoder-cve]] — 계열, 같은 네이밍 패턴·같은 "오래된 런타임" 구조의 RCE

## 한 달 뒤 회고

*(2027-01-11 즈음 — Microsoft 공식 권고 원문에서 실제 악용 여부를 확정하고, 패치 적용률·추가 공격 사례가 보고됐는지 점검.)*
