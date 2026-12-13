---
title: "Portable Markdown(.pmd), 폰트·레이아웃까지 통째로 담는 PDF 대안 포맷 공개(portablemarkdown.com, WebSearch 복수 교차확인) — 재현성의 대가로 파일 용량의 95%를 폰트가 차지한다"
source_title: "Portable Markdown (PMD)"
source_url: "https://portablemarkdown.com/"
source_name: "portablemarkdown.com 공식 사이트 (Linuxiac·news.lavx.hu·TechNewsReel 등 WebSearch 복수 교차확인, 원문 직접 WebFetch는 이 세션에서 실패)"
referrer_url: "https://news.hada.io/topic?id=38842"
published_at: "2026-12-12 (추정, 보도 시점 기준)"
summarized_at: "2026-12-13"
category: "engineering"
tags: ["document-format", "markdown", "pdf-alternative", "open-source", "draft-spec"]
---
# Portable Markdown(.pmd), 폰트·레이아웃까지 통째로 담는 PDF 대안 포맷 공개(portablemarkdown.com, WebSearch 복수 교차확인)

> 출처: [Portable Markdown (PMD)](https://portablemarkdown.com/) (portablemarkdown.com, WebSearch 교차확인) · [GeekNews](https://news.hada.io/topic?id=38842) 경유 · 정리일 2026-12-13

## 한 줄 요약

**Portable Markdown(.pmd)은 Markdown 본문·CSS 서브셋 스타일·base64 인코딩된 폰트와 이미지를 텍스트 파일 하나에 담아, 모든 컴퓨터에서 줄바꿈·페이지 배치가 동일하게 재현되는 PDF 대안 포맷의 초안(draft, MIT 라이선스)이다 — 단, 한 분석에 따르면 샘플 파일 용량의 약 95%를 임베디드 폰트가 차지한다.**

## 핵심 포인트

- **"재현 가능한 레이아웃"의 조건은 폰트까지 파일에 넣는 것** — 모든 컴퓨터에서 같은 폰트가 있어야 고정 레이아웃이 성립하므로, .pmd는 서브셋한 TTF 폰트를 파일 안에 통째로 넣는다. 각 단어·이미지·박스의 위치까지 기록하는 선택적 레이아웃 데이터도 지원해 다단 레이아웃, 머리말·꼬리말, 자동 쪽번호, 내용이 바뀌어도 갱신되는 페이지 참조까지 지원한다.
- **본문 텍스트는 OCR 없이 그대로 읽힌다** — PDF와 달리 본문이 프로그램이 직접 읽을 수 있는 텍스트로 남아 있어 별도 추출·OCR이 필요 없다는 것이 핵심 차별점이다.
- **양식 응답·주석은 별도 레이어** — 양식을 채우거나 주석을 달아도 본문의 줄바꿈·페이지 배치가 바뀌지 않도록 별도 영역에 저장한다.
- **용량의 역설 — 텍스트 대안인데 텍스트가 3.3%뿐** — DEV Community의 분석(dev.to, 이 세션에서 WebFetch는 ENOTFOUND로 실패해 WebSearch 요약으로만 확인)에 따르면 샘플 파일에서 폰트가 ***약 95%***, 텍스트는 ***3.3%***에 불과했다. "텍스트 기반 PDF 대안"이라는 포지셔닝과, 실제로는 폰트가 지배하는 파일 구조 사이에 눈에 띄는 괴리가 있다.
- **아직 1.0 이전 — 참조 구현은 뷰어가 페이지를 이미지로 그린다** — 규격과 참조 구현 모두 MIT 라이선스(샘플 폰트는 SIL OFL)이며, 참조 뷰어는 각 페이지를 이미지로 렌더링하고 텍스트를 그 위에 겹쳐 그리는 웹 컴포넌트다. 태그 있는 PDF로 내보내기(아웃라인·링크·양식 필드 포함)도 지원한다.

## 인상 깊은 문장

> "95% fonts, 3.3% text: Portable Markdown, dissected" — DEV Community, frankchu (WebSearch로 교차확인한 글 제목, 원문 WebFetch는 이 세션에서 실패)

## 댓글

**원문(news.hada.io, portablemarkdown.com, dev.to)은 이 세션에서 모두 WebFetch ENOTFOUND로 직접 열람하지 못했다.** 대신 WebSearch(extended)로 Linuxiac, news.lavx.hu, TechNewsReel, DEV Community, HN Today 등 5개 이상의 독립 매체가 포맷 설명(본문+CSS+폰트+이미지를 하나의 텍스트 파일에, 레이아웃 재현성, MIT/SIL OFL 라이선스)에서 일관됐음을 확인했으나, 모두 공개 당일~익일 기사라 1차 소스 보도에 가깝고 독립적인 장기 평가는 아니다. DEV Community의 "95%/3.3%" 수치는 샘플 파일 1건 기준으로 보이며, 다른 매체에서 같은 수치를 교차확인하지는 못했다. hada 댓글 수·HN/Lobsters 큐레이션 여부도 확인 불가.

## 내 생각 · 적용점

본문 자체는 리소스성 도구 소개에 가까워 억지로 깊은 전이를 만들지는 않는다. 다만 "표준 포맷을 보지 않고도 모든 환경에서 동일하게 재현되길 원한다"는 동기는, Cosmopolitan Libc 5.0([[2026-12-13-cosmopolitan-libc-5-0-release]])이 "어떤 OS에서도 같은 바이너리가 그대로 실행되길 원한다"는 동기와 같은 축 위에 있다 — 대상이 문서 레이아웃이냐 실행 파일이냐의 차이일 뿐, 둘 다 "외부 환경에 대한 의존을 파일 안으로 끌어들인다"는 전략을 쓴다.

## 호스피탈리티 / CRS 적용 포인트

**직접 적용은 멀다** — CRS/PMS에서 생성하는 예약 확인서·인보이스 등은 이미 PDF가 사실상 표준이고, .pmd는 아직 1.0 이전 초안이라 즉시 도입 대상은 아니다. 다만 "본문 텍스트를 OCR 없이 그대로 읽을 수 있게 한다"는 설계 목표 자체는, 종이 영수증·팩스 예약서를 이미지 PDF로만 보관해 재처리가 어려운 레거시 문서 워크플로를 개선할 때 참고할 수 있는 원칙 정도로만 남긴다.

## 연관 자료

- [[2026-12-13-cosmopolitan-libc-5-0-release]] — 계열, "환경 의존성을 파일 안으로 끌어들여 어디서나 동일하게 재현한다"는 같은 동기의 다른 대상(문서 레이아웃 vs 실행 파일)

## 한 달 뒤 회고

*(2027-01-13 즈음 — Portable Markdown이 1.0으로 승격됐는지, 폰트 서브셋팅으로 파일 용량 문제가 개선됐는지, 그리고 뷰어 생태계가 브라우저 네이티브 지원까지 갔는지 확인.)*
