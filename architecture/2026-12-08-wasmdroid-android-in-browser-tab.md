---
title: "wasmdroid - unkernel로 브라우저 탭에서 Android 17 실행 (출처 미특정) — '설치 없이 브라우저에서 돈다'는 서사가 이번엔 Linux를 넘어 안드로이드까지 번졌다"
source_title: "확인 불가 (wasmdroid 프로젝트명으로 WebSearch 특정 실패)"
source_url: "https://news.hada.io/topic?id=38548"
source_name: "GeekNews, 원문 미확인"
referrer_url: "https://news.hada.io/topic?id=38548&utm_source=slack&utm_medium=bot&utm_campaign=T02M82VMZ"
published_at: "확인 불가"
summarized_at: "2026-12-08"
category: "architecture"
tags: ["webassembly", "unkernel", "android", "emulation", "browser-runtime", "출처한계"]
---

# wasmdroid - unkernel로 브라우저 탭에서 Android 17 실행 (출처 미특정)

> 출처: GeekNews [id=38548](https://news.hada.io/topic?id=38548) 경유, 원문 매체·저자 미특정 · 정리일 2026-12-08
>
> **출처 한계**: `news.hada.io` egress 차단으로 원문 미열람. WebSearch로 "wasmdroid"라는 정확한 프로젝트명·저장소·저자를 특정하지 못했다. 대신 기반 기술로 보이는 "unkernel"(Linux를 WebAssembly로 컴파일/에뮬레이션)은 이 가든이 지난달 이미 다룬 프로젝트로 확인된다.

## 한 줄 요약

**Android 17 기반 LineageOS 24를 설치 없이 브라우저 탭에서 실행한다는 wasmdroid가 소개됐다고 전해지는데, 이는 지난달 정리한 [[2026-11-29-unkernel-linux-kernel-to-webassembly]]의 "커널을 WebAssembly로 컴파일"하는 unkernel 기술을 안드로이드로 확장한 시도로 보이며, 그 글에서 이미 제기된 "컴파일이냐 에뮬레이션이냐" 논쟁이 여기서도 똑같이 적용될 가능성이 크다.**

## 핵심 포인트

- *Android 17 기반 LineageOS 24*를 별도 설치 없이 내 기기의 브라우저 탭에서 실행. *APK 파일을 페이지에 끌어다 놓으면* 앱을 설치해 실행할 수 있음
- Linux 커널을 *WebAssembly로 실행하는 unkernel*을 기반으로, Android의 ARM64 코드를 실행 중 WebAssembly로 변환하고 화면은 WebGL2로 그림
- 데모는 *부팅이 끝난 스냅샷*을 불러와 시작함. 첫 방문에는 약 *620MB*를 내려받고, 이후에는 브라우저에 저장된 파일을 재사용
- 데스크톱 Chrome/Edge와 Android용 Chrome에서 실행 가능. *ARM64 앱만 지원*하며, 이후 세부는 Slack 발췌가 여기서 끊겨 확인하지 못함
- (WebSearch) "wasmdroid"라는 정확한 프로젝트명·저자·저장소는 특정하지 못했다. Slack 발췌의 "ARM64 코드를 실행 중 WebAssembly로 변환"이라는 서술은 정적 컴파일이 아니라 ***동적 변환(JIT)***을 뜻해, 지난 노트가 지적한 "컴파일이냐 JIT 에뮬레이션이냐" 논쟁과 같은 구조로 보인다

## 인상 깊은 문장

(원문 미확보, 1차 인용 없음. Slack 발췌 핵심 구절만 위 핵심 포인트에 보존)

## 댓글

hada 댓글 수·HN/Lobsters 큐레이션 여부 확인 불가(원문 접속 차단). "wasmdroid"라는 이름 자체도 WebSearch로 교차확인하지 못해, 프로젝트의 실체(1인 프로젝트인지 회사 프로젝트인지)를 판단할 근거가 없다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-11-29-unkernel-linux-kernel-to-webassembly]]의 "컴파일 vs 에뮬레이션" 논쟁이 안드로이드 버전에도 그대로 적용된다

지난 노트는 Unkernel이 "커널을 컴파일한 것"이라는 주장과 "바이브 코딩한 RISC-V 에뮬레이터일 뿐"이라는 반박이 공존한다고 지적했다. 이번 글의 "ARM64 코드를 실행 중 WebAssembly로 변환"이라는 표현은 전형적인 ***동적 바이너리 변환(JIT)*** 방식이라, 엄밀히는 "Android를 WebAssembly로 컴파일"이 아니라 "Android를 WebAssembly 기반 에뮬레이터 위에서 돌린다"는 쪽에 더 가까워 보인다. 같은 "브라우저에서 OS가 돈다"는 매력적인 서사가 또 한 번 반복되지만, 구현 방식의 정확한 정체성 확인은 여전히 뒤처진다.

### 핵심 전이 2 — [[2026-11-29-tabernetes-browser-tab-kubernetes]]와 함께 보면 "브라우저 탭 = 범용 실행 환경"이라는 흐름이 뚜렷해진다

지난달 "브라우저 탭을 Kubernetes 노드로 쓴다"는 tabernetes와 "브라우저 탭에서 Linux 커널을 돌린다"는 unkernel, 이번 "브라우저 탭에서 Android를 돌린다"는 wasmdroid까지 — 세 글이 모두 같은 분기(2026년 11월 말~12월 초)에 몰려있다. 브라우저 탭을 "완전한 OS/클러스터 노드"로 보는 실험이 작은 트렌드로 자리잡고 있다는 뜻이다.

## 호스피탈리티 / CRS 적용 포인트

멀다. CRS는 안정적 가동이 생명인 B2B 시스템이라 "브라우저 탭에서 전체 OS를 임시로 돌린다"는 발상과는 거리가 멀다. 다만 "설치 없이 브라우저만으로 데모를 재현한다"는 원칙은 CRS 영업 데모·교육용 샌드박스를 가볍게 배포하는 아이디어로 간접 참고할 수 있다(지난 unkernel 노트와 동일한 유보).

## 연관 자료

- [[2026-11-29-unkernel-linux-kernel-to-webassembly]] — 기반 기술로 추정되는 직접 선행 사례, "컴파일 vs 에뮬레이션" 논쟁이 그대로 적용됨
- [[2026-11-29-tabernetes-browser-tab-kubernetes]] — 같은 시기 "브라우저 탭 = 범용 실행 환경" 흐름의 다른 사례
- [[2026-11-25-trynix-browser-nix-webassembly]] — 같은 "리눅스를 WASM으로 브라우저에서" 계열의 또 다른 선행 사례

## 한 달 뒤 회고

2027-01-08 즈음 — wasmdroid의 정확한 프로젝트명·저장소·저자를 찾아, 정적 컴파일인지 동적 에뮬레이션인지 명확히 확인한다.
