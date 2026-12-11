---
title: "iDroid - Android 폰에서 실제 iOS 27을 앱으로 띄우기(GeekNews 경유, 원문 저장소 미확인) — HackiOS의 '하이퍼바이저로 가상화' 주장이 반년 만에 'CPU 직접 실행' 주장으로 바뀌었다, 둘 다 검증은 미완료"
source_title: "미확인 (GeekNews 발췌 외 1차 저장소·발표 찾지 못함)"
source_url: "https://news.hada.io/topic?id=38727"
source_name: "GeekNews, 원문 미확인"
referrer_url: "https://news.hada.io/topic?id=38727"
published_at: "확인 불가"
summarized_at: "2026-12-11"
category: "engineering"
tags: ["android", "ios", "emulation", "arm64", "reverse-engineering", "출처한계"]
---
# iDroid - Android 폰에서 실제 iOS 27을 앱으로 띄우기(GeekNews 경유, 원문 저장소 미확인) — HackiOS의 '하이퍼바이저로 가상화' 주장이 반년 만에 'CPU 직접 실행' 주장으로 바뀌었다, 둘 다 검증은 미완료

> 출처: [iDroid - Android에서 iOS 27을 앱으로 실행하기](https://news.hada.io/topic?id=38727) (원문 저장소·발표 미확인, GeekNews 경유) · 정리일 2026-12-11

## 한 줄 요약

**iDroid는 Android 앱을 열면 CPU 에뮬레이션·하이퍼바이저 없이 arm64 CPU에서 실제 iOS 27 펌웨어를 직접 구동한다고 주장하는 프로젝트로, 이 세션에서는 GitHub 저장소나 2차 보도를 찾지 못해 Slack 발췌 이상의 검증을 하지 못했다.**

## 핵심 포인트

- **재부팅·루팅 불필요** — Android 앱을 켜는 것만으로 iOS 27 펌웨어의 시스템 서비스와 홈 화면이 뜬다고 주장한다. 기기 재부팅이나 루팅이 필요 없다는 점이 핵심 차별점.
- **"CPU 직접 실행" 주장** — CPU 에뮬레이션도 하이퍼바이저도 안 쓰고, `ikernel`이라는 작은 프로그램이 XNU 커널 대신 시스템 콜·Mach IPC를 처리하며 arm64 CPU에서 펌웨어 코드를 그대로 돌린다고 한다. 검증되면 기술적으로 상당히 급진적인 주장이다.
- **그래픽 경로** — 지원 GPU에서는 Metal을 Vulkan으로 연결해 하드웨어 렌더링하고, 아니면 CPU 렌더링으로 전환한다고 한다.
- **요구 사양** — 메모리 8GB, 저장공간 50GB 이상.

## 인상 깊은 문장

> "CPU 에뮬레이션이나 하이퍼바이저 없이 arm64 CPU에서 펌웨어 코드를 직접 실행함" — Slack 발췌 (GeekNews 요약 봇)

## 댓글

**이 노트는 출처 한계가 크다.** news.hada.io 원문은 ENOTFOUND로 접속 불가했고, WebSearch로 "iDroid", "iOS 27", "ikernel", "arm64" 등을 조합해 찾아봤지만 이 프로젝트의 GitHub 저장소·발표·2차 보도를 하나도 찾지 못했다(검색 결과는 2010년대 구형 iDroid 프로젝트, Project Sandcastle, HackiOS 등 다른 프로젝트만 보여줬다). 즉 **이 글의 핵심 주장(CPU 직접 실행으로 실제 iOS 27 구동) 자체를 1차 자료로 확인하지 못했고, Slack 발췌와 GeekNews 제목 외에는 근거가 없다.** hada 댓글 수·반응도 확인 불가. "PASS"로 보고하지 않고 이 불확실성을 그대로 남긴다 — 레포의 [[2026-10-23-hackios-android-real-ios-16-5]]와 똑같이 "검증 미완료" 꼬리표를 붙여야 하는 글이다.

## 내 생각 · 적용점

### 핵심 전이 1 — HackiOS와 거의 같은 플레이북, 반년 만에 주장이 더 급진적으로 진화

[[2026-10-23-hackios-android-real-ios-16-5]]는 "영상은 있고 공개 코드는 없다"는 꼬리표가 붙은 채, iOS 16.5를 Android에서 "실행"한다고 주장했다(제목 자체가 "검증 미완료"였다). iDroid는 같은 구조의 주장(실제 iOS를 다른 하드웨어에서 구동)을 반년 뒤 더 높은 버전(iOS 27)과 더 급진적인 방법(가상화 자체를 생략한 "직접 실행")으로 반복한다. **두 글 모두 1차 저장소·영상 외 검증이 없다는 공통점이 있고, 이 장르의 GeekNews 글은 "극적인 주장 → 검증 안 됨"의 패턴이 반복된다는 게 더 흥미로운 관찰이다.**

### 핵심 전이 2 — vphone-cli의 반대 방향

[[2026-08-30-vphone-cli-virtual-iphone-boot]]는 Apple Silicon Mac에서 "진짜 iOS"를 가상 iPhone으로 부팅한다(같은 제조사 하드웨어 안에서 가상화). iDroid·HackiOS는 반대로 "진짜 iOS 커널을 전혀 다른 제조사(Android) 하드웨어에 포팅"하려는 시도다. 같은 "진짜 OS를 다른 환경에서 구동" 욕망이 두 방향(자사 하드웨어 가상화 vs 타사 하드웨어 포팅)으로 나뉘는데, 검증 가능성은 전자가 훨씬 높다(vphone-cli는 PCC 연구 VM 인프라를 재활용한 구체적 근거가 있다).

### Claude 활용 관점

이런 "검증 안 된 기술 주장"을 접했을 때, 저장소 링크가 Slack 발췌에 없다면 WebSearch 1~2회로 끝내고 "확인 못함"을 솔직히 기록하는 것이 Claude를 리서치에 쓸 때의 올바른 종료 조건이다 — 없는 근거를 추측으로 메우지 않는 것.

## 호스피탈리티 / CRS 적용 포인트

**멀다** — 모바일 OS 리버스 엔지니어링/에뮬레이션 실험으로, B2B 호스피탈리티·CRS와 접점이 없다.

## 연관 자료

- [[2026-10-23-hackios-android-real-ios-16-5]] — 계열, 같은 "검증 미완료" 장르의 반년 전 선행 사례
- [[2026-08-30-vphone-cli-virtual-iphone-boot]] — 대조, "타사 하드웨어 포팅" 대신 "자사 하드웨어 가상화"로 같은 욕망을 검증 가능하게 푼 반대 사례

## 한 달 뒤 회고

*(2027-01-11 즈음 — iDroid 저장소·영상·2차 보도가 나타났는지 다시 검색해, 이 글이 실존 프로젝트였는지 과장/허위였는지 확인.)*
