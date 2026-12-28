---
title: "Asahi Linux, M3 맥 가상화 지원 확장 및 M5 맥 초기 부팅 성공(원문 접속 전면 차단, Phoronix 등 2차 보도 종합)"
source_title: "확인 불가 (Asahi Linux 공식 연말 진행 보고 원문 접속 실패, Phoronix EOY2026 보도 추정)"
source_url: "확인 불가"
source_name: "Asahi Linux 프로젝트 연말 진행 보고 추정, 원문 접속 전면 차단·Phoronix·Linuxiac 등 2차 보도 종합"
referrer_url: "https://news.hada.io/topic?id=39795"
published_at: "2026-12-27 (추정)"
summarized_at: "2026-12-28"
category: "engineering"
tags: ["asahi-linux", "apple-silicon", "kvm", "linux-kernel", "m3", "m5", "출처한계"]
---

# Asahi Linux, M3 맥 가상화 지원 확장 및 M5 맥 초기 부팅 성공

> 출처: 확인 불가 (Asahi Linux 연말 진행 보고 추정, 원문 접속 전면 차단·2차 보도 종합) · GeekNews 경유(news.hada.io/topic?id=39795) · 정리일 2026-12-28

## 한 줄 요약

**Asahi Linux가 M1/M2 전용이던 KVM 하드웨어 가속 가상화를 M3 계열 전체로 확장했고, M5 맥에서는 "펭귄 로고가 뜨는" 수준의 초기 부팅에 성공했다 — 둘 다 완성이 아니라 다음 단계로 가는 중간 지점이다.**

## 핵심 포인트

- ***M3 KVM 가상화***: 기존 M1/M2에만 있던 KVM 하드웨어 가속 VM 우회(workaround)를 M3 계열 전체로 확장했다. 패치는 업스트림에 제출됐고 Asahi 자체 커널에는 이미 반영됐다.
- ***M5 초기 부팅***: 커널 메인라인 Linux 7.5 사이클을 위해 M4 Pro/Max, M5 기기용 초기 Device Tree가 제출됐다(Sven Peter, 2026-12-10). 대상은 MacBook Pro 14"(apple,j704), MacBook Air 13"(apple,j813)·15"(apple,j815)다. j704 기종에서 macOS 26.6 펌웨어 + 최신 m1n1 부트로더로 테스트됐고, "펭귄 로고가 프레임버퍼에 뜨는 수준의 기본 부팅"이다 — 그 이상(디스플레이 구동, 입력장치 등)은 아직 미지원이다.
- ***트랙패드 손바닥 오입력 개선***: 커뮤니티 기여자가 리버스 엔지니어링으로 손바닥 접촉(palm contact)을 libinput에 보고하고 의도치 않은 클릭을 걸러내는 기능을 구현했다. Force Touch(새 Taptic Engine용 HID 드라이버)도 추가됐지만 완전한 지원은 libinput 쪽 작업이 더 필요하다.
- ***동영상 재생 전력 절감***: 크기 조절·색상 변환을 GPU 대신 전용 하드웨어가 처리하도록 개선해, 하드웨어 디코딩만으로는 상쇄되지 않던 전력 소모를 실제로 줄였다(업스트림 반영·사용자 도달 여부는 미확인).
- Slack 발췌 말미의 "일부 M1 맥북에서 96…"은 끝내 특정하지 못했다 — macOS 27 SMC 펌웨어의 배터리 관리 인터페이스 변경(BCF0 키) 이슈, M1 스피커 크래시 수정 등 후보는 있었지만 "96"과의 직접적 연결 고리는 찾지 못해 확인 불가로 남긴다.

## 인상 깊은 문장

(Asahi 공식 블로그 원문 직접 인용 불가 — 2차 보도 요약으로 대체)

> "penguin이 프레임버퍼에 뜨는 수준의 기본 부팅" (Linuxiac 보도 표현, 2차 인용)

## 댓글

이 세션에서 `asahilinux.org`를 포함해 `phoronix.com`, `lwn.net` 등 거의 모든 외부 도메인이 WebFetch로 접속 차단(ENOTFOUND)됐다 — GitHub만 예외적으로 접근 가능했을 정도로 허용 목록이 좁았다. 따라서 위 내용은 전부 WebSearch 2차 보도 스니펫(Phoronix "Asahi Linux Ending Out 2026" 추정 기사 등)에 의존했고, Asahi 공식 블로그 원문의 정확한 제목·날짜·인용문은 검증하지 못했다. "96…"으로 잘린 부분은 추측하지 않고 확인 불가로 남긴다.

## 내 생각 · 적용점

이 글은 [[2026-10-04-forgetful-cpu-linux-on-m4]]가 다뤘던 "Apple Silicon에서 Linux를 돌리는 일은 매 세대 새 하드웨어 버그와의 숨바꼭질"이라는 패턴의 연속이다 — M4에서는 WFI 명령이 레지스터를 지우는 버그를 기기 단위로 판별해 우회했는데, 이번엔 M3 KVM 확장과 M5 초기 부팅이라는 ***다음 세대 버전***의 같은 싸움이다. Apple Silicon을 비공식으로 지원하는 리버스 엔지니어링 프로젝트는 항상 애플의 신제품 출시 속도를 한 세대 뒤에서 쫓아간다는 구조적 특징이 재확인된다.

"펭귄 로고만 뜨는 수준"이라는 표현이 중요하다 — 이건 "거의 다 됐다"가 아니라 "이제 막 시작이다"라는 뜻이다. [[2026-10-20-linux-7-3-release-scheduling-file-isolation]] 같은 메인라인 커널 릴리스 노트들과 이어 보면, Asahi의 작업 상당수가 결국 업스트림 커널로 흘러들어가는 긴 파이프라인(개별 리버스 엔지니어링 → Asahi 자체 커널 → 메인라인 제출 → 머지)이라는 걸 다시 확인할 수 있다.

## 호스피탈리티 / CRS 적용 포인트

멀다. Apple Silicon에서 Linux를 돌리는 하드웨어 지원 작업은 B2B CRS/호스피탈리티 도메인과 접점이 없다. 굳이 전이 가능한 원칙만 남기면 "완성되지 않은 지원을 '부팅 성공'으로 과장하지 않고 정확히 어디까지 되는지(펭귄 로고만 vs 실사용 가능) 명시하는 정직함"인데, 이는 이 가든이 이미 지향하는 "정직성" 원칙의 다른 사례일 뿐이다.

## 연관 자료

- [[2026-10-04-forgetful-cpu-linux-on-m4]] — Apple Silicon 새 세대마다 반복되는 "하드웨어 버그와의 숨바꼭질" 패턴의 선행 사례(M4).
- [[2026-10-20-linux-7-3-release-scheduling-file-isolation]] — Asahi의 작업이 최종적으로 흘러드는 메인라인 커널 릴리스 노트.

## 한 달 뒤 회고

2027-01-28 즈음: `asahilinux.org` 접속이 풀렸다면 공식 연말 보고 원문으로 M3 KVM·M5 부팅 진행 상황을 1차 소스로 재확인하고, "일부 M1 맥북에서 96…" 부분이 무엇이었는지도 다시 확인한다.
