---
title: "Shellvetica — 폰트 파일 하나로 배포되는, 글자 모양 변화로 명령을 실행하는 유닉스 계열 OS"
source_title: "Shellvetica is an operating system running inside a font"
source_url: "https://boingboing.net/2026/12/23/shellvetica-is-an-operating-system-running-inside-a-font.html"
source_name: "Boing Boing (WebFetch 차단, WebSearch 요약 의존)"
referrer_url: "https://news.hada.io/topic?id=39574"
published_at: "2026-12-23"
summarized_at: "2026-12-24"
category: "engineering"
tags: ["shellvetica", "truetype", "font", "unix", "novelty-engineering", "creative-constraint"]
---

# Shellvetica — 폰트 파일 하나로 배포되는, 글자 모양 변화로 명령을 실행하는 유닉스 계열 OS

> 출처: [GeekNews 토픽](https://news.hada.io/topic?id=39574) · [Boing Boing](https://boingboing.net/2026/12/23/shellvetica-is-an-operating-system-running-inside-a-font.html)(직접 접근 실패) · 제작자 Nolen Royalty · 정리일 2026-12-24
>
> **출처 한계**: `news.hada.io`와 Boing Boing 모두 이 세션에서 WebFetch 차단(ENOTFOUND). WebSearch로 다수 2차 보도(daily.dev, globaleye24, technewsreel 등)를 교차확인해 제작자명(Nolen Royalty)과 핵심 메커니즘은 확인했으나, 공식 저장소·데모 페이지는 직접 열어보지 못했다.

## 한 줄 요약

**Shellvetica는 TrueType 폰트가 입력한 문자 조합에 따라 글자 모양을 바꾸는 셰이핑(shaping) 기능을 이용해 구현한 유닉스 계열 운영체제로, 폰트 파일 하나로 배포되며 텍스트 편집기에서 이 폰트를 선택하기만 하면 `cut`·`grep`·`ed` 같은 명령을 실행할 수 있다.**

## 핵심 포인트

- **배포 단위가 폰트 파일 하나** — 설치 후 텍스트 편집기에서 Shellvetica를 글꼴로 선택하면 바로 사용 가능하며, ***폰트 파일 자체가 OS 전체***다.
- **명령어 입력 방식** — 명령어 앞에 `$`를 붙이고, Enter 키 대신 ***공백과 역슬래시를 입력해 실행***한다.
- **기본 유닉스 도구 지원** — `cut`, `grep`으로 데이터를 처리하고 `ed`로 텍스트를 편집할 수 있으며, 파일·디렉터리 권한도 유닉스 관례를 따른다.
- **자바스크립트 없는 웹 데모** — ***자바스크립트를 전혀 사용하지 않은*** 웹 데모에서 직접 실행해 볼 수 있으며, Apple Pages에서도 동작을 확인했다는 보도가 있다.
- **알려진 한계(2차 보도 기준)** — 세션이 20줄을 넘어가면 사용 중인 편집기에 따라 메모리 부족이 날 수 있고, 일부 기능은 Windows에서 동작하지 않을 수 있다고 전해진다(원문 미확인).

## 인상 깊은 문장

> "폰트가 운영체제 전체의 배포 단위가 된다." (2차 보도 요약 재구성, 원문 직접 인용 아님)

## 댓글

**확인 불가.** hada 댓글 수를 대조하지 못했다. 2차 보도에 따르면 반응은 대체로 "기발하다(delightful)"는 쪽이었지만, 일부는 보안 우려를 제기했다고 전해진다(구체 내용 미확인).

## 내 생각 · 적용점

가든에 Shellvetica와 직접 같은 축의 노트는 찾지 못했다 — 억지로 연결하지 않는다. 다만 "제약된 매체(폰트 셰이핑 엔진) 안에 범용 계산을 욱여넣는다"는 발상 자체는, 엔지니어링을 실용이 아니라 **"이 매체로 어디까지 할 수 있나"**라는 질문으로 다루는 novelty engineering 계열로 분류할 만하다. 이런 글은 가든의 원칙("리소스·유머 글은 가볍게, 진짜 연결되는 축만")대로 가볍게 다루는 게 맞다 — 실무 전이보다는 "제약이 창의성을 끌어낸다"는 태도 자체가 기록할 가치다.

## 호스피탈리티 / CRS 적용 포인트

접점 없음. CRS와 직접 연결되는 지점이 없다는 걸 정직하게 밝힌다 — 억지로 끼워 맞추지 않는다.

## 연관 자료

- (직접 연결되는 가든 내 노트 없음 — 향후 "제약 속 창의성" 계열 글이 추가되면 연결 예정)

## 한 달 뒤 회고 (2027-01-24)

- 공식 저장소/데모를 직접 열어볼 수 있는지, 보안 우려의 구체 내용을 확인.
