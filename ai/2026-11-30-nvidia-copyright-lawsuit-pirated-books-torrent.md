---
title: "NVIDIA 저작권 소송에 토렌트 배포·Adobe 협력 의혹 추가(GeekNews, Adobe 협력 세부는 미확인) — 섀도 라이브러리 확보 자체는 복수 매체로 확인된다"
source_title: "NVIDIA 저작권 소송에 불법 복제 도서의 토렌트 배포와 Adobe 제공 의혹 추가"
source_url: "https://news.hada.io/topic?id=38077"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38077"
published_at: "2026-11-30"
summarized_at: "2026-11-30"
category: "ai"
tags: ["ai학습데이터", "저작권소송", "섀도라이브러리", "nvidia", "출처한계"]
---

# NVIDIA 저작권 소송에 토렌트 배포·Adobe 협력 의혹 추가

> 출처: [NVIDIA 저작권 소송에 불법 복제 도서의 토렌트 배포와 Adobe 제공 의혹 추가](https://news.hada.io/topic?id=38077) (GeekNews, WebSearch 교차검증) · 정리일 2026-11-30

## 한 줄 요약

**NVIDIA를 상대로 저작권 소송을 낸 작가들이 수정 소장에서 불법 복제 도서를 비트토렌트로 배포했다는 의혹을 추가했다는 소식은 복수의 독립 매체(TorrentFreak, CA Lawyers Association 등)로 확인되지만, "Adobe에 건넸다"는 구체적 협력 의혹은 블로그 헤드라인 수준에서만 언급되어 세부 사실까지는 확인하지 못했다.**

## 핵심 포인트

- NVIDIA를 상대로 저작권 소송을 낸 작가들(Nazemian, Dubus 등)이 2026년 1월 16일 북캘리포니아 연방지법에 제출한 수정 소장(First Consolidated Amended Complaint)에서 ***NVIDIA가 Anna's Archive에 접촉해 수백만 권의 불법 복제 도서 접근권을 확보했다***는 주장을 추가했다 — WebSearch로 TorrentFreak·CA Lawyers Association 기사 교차확인.
- 작가 측은 NVIDIA가 Anna's Archive뿐 아니라 ***LibGen, Sci-Hub, Z-Library, Books3***에서도 저작권 보호 자료를 다운로드했다고 주장한다 — 복수 매체로 확인.
- NVIDIA가 제출한 토렌트 코드를 근거로, ***다운로드 중 업로드와 완료 후 시딩을 완전히 차단하지 않았다***는 배포(distribution) 책임 주장이 이번 수정 소장의 핵심 — 법원이 이 배포 이론 추가를 허용했다는 점까지 확인.
- **Adobe 협력·2억 5,000만 페이지 PDF 추출 프로젝트 의혹은 미확인** — Slack이 전한 "Adobe에 제공"이라는 구체적 주장은 WebSearch에서 블로그 게시물 제목 수준으로만 발견되었고, 소장 원문의 구체 조항(페이지 수, Cohere·Imbue 공유 여부)까지는 확인하지 못했다. 정직하게 미확인으로 남긴다.
- NVIDIA는 이에 대해 포괄적인 기각 신청(motion to dismiss)을 제기했고, 담당 판사(Tigar)는 양측 주장이 충분히 구체적으로 제시되지 않았다며 작가 측에 21일의 보완 기한을 준 것으로 확인된다(날짜·정확한 쟁점 범위는 추가 확인 필요).

## 인상 깊은 문장

> "If NVIDIA didn't get access, it would simply torrent the material, perhaps even from your seeding!" (섀도 라이브러리 운영자의 발언으로 TorrentFreak가 인용, 소송 당사자 주장이 아니라 제3자 인용임에 주의)

## 댓글

`news.hada.io` egress 차단으로 hada 원문·댓글 수는 확인하지 못했다. 대신 TorrentFreak·CA Lawyers Association·mlex.com 등 복수의 독립 법률/기술 매체로 핵심 주장(토렌트 배포, 섀도 라이브러리 접근)을 교차검증했다. 다만 이 사건은 원고(작가) 측 주장 단계이며 법원이 사실로 확정한 것은 아니라는 점, 그리고 Adobe·Cohere·Imbue 관련 구체 의혹은 2차 소스로도 세부를 확인하지 못했다는 점을 분명히 밝힌다.

## 내 생각 · 적용점

### 핵심 전이 1 — "해커뉴스에 알려지면 곤란하다"던 내부 인식이 결국 소송 증거가 됐다

[[2026-09-28-openai-libgen-hacker-news-optics-authors-guild]]에서 OpenAI 내부 메모가 "LibGen 같은 섐도 라이브러리가 해커뉴스에 알려지면 곤란하다"는 인식을 보여줬는데, 이번 NVIDIA 소송은 그 우려가 실제로 외부에 드러나 소송 쟁점이 된 사례다. "알려지면 곤란한 내부 인식"이 봉인 해제되어 법적 책임으로 전환되는 패턴이 반복되고 있다.

### 핵심 전이 2 — "비용 사회화, 이익 사유화"라는 axelk의 비판 구도와 같은 축

[[2026-05-21-axelk-ai-is-plagiarism-at-scale]]가 제기한 "동의·보상 없는 학습 데이터 확보는 비용을 사회에 떠넘기고 이익만 사유화한다"는 구도가, 이번 소송에서는 구체적 법적 쟁점(배포 책임, 시딩 차단 실패)으로 좁혀져 나타난다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 다만 벤더(AI 모델 제공사)의 학습 데이터 출처에 법적 분쟁이 진행 중이라는 사실은, CRS/PMS에 통합하는 외부 AI 모델을 선택할 때 "그 벤더가 데이터 출처 관련 소송 리스크를 안고 있는가"를 계약 전 실사 항목에 넣을 근거가 된다는 정도로만 참고한다.

## 연관 자료

- [[2026-09-28-openai-libgen-hacker-news-optics-authors-guild]] — "알려지면 곤란한 내부 인식"이 외부에 드러나는 같은 패턴의 선행 사례
- [[2026-05-21-axelk-ai-is-plagiarism-at-scale]] — 동의 없는 학습 데이터 확보에 대한 비용-이익 비대칭 비판

## 한 달 뒤 회고

2026-12-30 즈음 — hada 접근이 풀렸다면 Adobe 협력·PDF 추출 프로젝트 의혹의 소장 원문 조항을 확인하고, NVIDIA의 기각 신청 결과(21일 보완 기한 이후 경과)를 추적.
