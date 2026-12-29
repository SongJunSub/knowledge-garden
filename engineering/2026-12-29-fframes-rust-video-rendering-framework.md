---
title: "fframes, Skia GPU 렌더링으로 FFmpeg 파이프라인보다 29배 빠르다고 주장하는 Rust 영상 제작 프레임워크(GitHub 직접 확인)"
source_title: "dmtrKovalenko/fframes"
source_url: "https://github.com/dmtrKovalenko/fframes"
source_name: "GitHub (dmtrKovalenko/fframes), GeekNews(id=39904) 경유"
referrer_url: "https://news.hada.io/topic?id=39904"
published_at: "확인 불가"
summarized_at: "2026-12-29"
category: "engineering"
tags: ["fframes", "rust", "video-rendering", "skia", "agentic-ai", "motion-graphics", "github-direct-confirmed"]
---

# fframes, Skia GPU 렌더링으로 FFmpeg 파이프라인보다 29배 빠르다고 주장하는 Rust 영상 제작 프레임워크

> 출처: [dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes) (GitHub, 직접 확인) · GeekNews 경유(news.hada.io/topic?id=39904) · 정리일 2026-12-29

## 한 줄 요약

**fframes는 Rust 코드로 SVG 장면과 타임라인을 정의해 애니메이션·영상을 만드는 프레임워크로, Skia GPU 렌더링을 앞세워 "Video vibe coding framework that is actually fast"를 표방하며 ***자체 벤치마크에서 Remotion(FFmpeg 기반) 대비 약 29배 빠른 내보내기 시간***을 보고한다.**

## 핵심 포인트

- 각 프레임은 `svgr!` 매크로로 작성한 SVG 트리이고, `timeline!`으로 시간에 따른 움직임을 정의한다. `cargo run --release -- preview`로 네이티브 플레이어를 띄워 프레임 단위로 탐색·일시정지할 수 있다.
- 미리보기 중 자유 그리기·사각형·텍스트로 주석을 남기면 ***에이전트가 읽을 수 있는 JSON 이벤트***로 출력된다 — AI 코딩 에이전트와 함께 영상을 다듬는 워크플로를 염두에 둔 설계다.
- 성능 주장(자체 벤치마크, 1회 실행): M4 Max에서 10초짜리 4K SVG 애니메이션 내보내기가 fframes(Skia GPU) 약 4.07초, Remotion(FFmpeg 기반) 약 118.68초 — ***약 29배 차이***.
- 기술 스택은 Rust 코어 + Node.js 기반 에디터, 렌더링은 Skia(GPU, Metal/Vulkan) 또는 CPU 전용 tiny-skia 백엔드, 셰이더는 SkSL, 미디어 처리는 FFmpeg의 libav를 정적 링크.
- macOS(정식)·Linux(베타)는 사전 빌드 바이너리를 받고, Windows는 h264/h265만 사전 빌드 FFmpeg 지원(다른 코덱은 직접 빌드 필요, 소스 빌드 자체는 Windows에서 미지원). 그 외 플랫폼은 소스 빌드로 최대 20분 소요.
- GitHub 직접 확인 기준 스타 8.2k, 포크 341, MIT 라이선스.

## 인상 깊은 문장

> "Video vibe coding framework that is actually fast." (GitHub README, 직접 확인)

## 댓글

GitHub README를 직접 열람해 기술 스택·벤치마크 수치·플랫폼 지원·라이선스를 1차 소스로 확인했다. 다만 `news.hada.io`는 egress 차단으로 hada 댓글·HN/Lobsters 반응은 확인 불가. 벤치마크 수치는 ***README에 명시된 대로 "각 파이프라인 한 번씩 실행한 결과"***이지, 반복 측정의 평균이나 분산은 보고되지 않는다 — 29배라는 숫자는 벤치마크 설계(어떤 장면인지, GPU 유무가 얼마나 공정하게 비교됐는지)를 투명하게 공개하지 않은 자체 1회 측정치로 받아들여야 한다.

## 내 생각 · 적용점

"FFmpeg CLI 파이프라인을 GPU 네이티브 렌더링으로 대체해 극적인 속도 차이를 낸다"는 서사는 이 가든에 이미 있는 [[2026-12-27-hyperbox-gpu-email-client-no-browser-engine]]와 같은 패턴이다 — Hyperbox는 브라우저 엔진을 걷어내 메일 렌더링을, fframes는 FFmpeg 셸아웃을 걷어내 영상 렌더링을 GPU 네이티브로 바꿨다. 둘 다 "무거운 범용 파이프라인 대신 특화된 GPU 렌더러"라는 같은 전략을 쓰지만, 공통적으로 ***벤치마크가 1회성 자체 측정***이라는 한계도 똑같이 지닌다. "에이전트가 읽는 JSON 주석 이벤트"는 AI 코딩 에이전트에게 디자인 피드백을 구조화된 형태로 전달하는 괜찮은 패턴으로, 비주얼 작업에 AI를 투입할 때 참고할 만하다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다. CRS/PMS 백오피스에는 영상 렌더링 수요 자체가 적다. 다만 마케팅 팀이 OTA 리스팅이나 SNS용 숏폼 영상을 코드 기반으로 대량 생산할 때, "장면을 코드로 정의하고 타임라인으로 애니메이션만 지정"하는 선언적 접근은 참고할 수 있다 — 다만 이번 벤치마크 수치가 1회성 자체 측정이라는 점을 감안해 도입 전 실측이 필요하다.

## 연관 자료

- [[2026-12-27-hyperbox-gpu-email-client-no-browser-engine]] — 무거운 범용 엔진을 걷어내고 GPU 네이티브 렌더링으로 대체한 같은 전략, 같은 벤치마크 한계(측정 재현성 미공개).

## 한 달 뒤 회고

2027-01-29 즈음: 29배 벤치마크를 둘러싼 제3자 재현 테스트나 반박이 나왔는지, 비-SVG 장면(텍스트 과밀, 긴 영상)에서도 같은 격차가 유지되는지 확인한다.
