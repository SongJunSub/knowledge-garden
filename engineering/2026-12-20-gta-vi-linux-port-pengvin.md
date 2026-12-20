---
title: "GTA VI, 이제 Linux에서 30fps로 플레이 가능해져 (GeekNews 경유, PengVIn 실존 확인·34.4fps 등 세부 수치 교차확인 실패)"
source_title: "GTA VI, 이제 Linux에서 30fps로 플레이 가능해져"
source_url: "https://news.hada.io/topic?id=39279"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39279"
published_at: "확인 불가"
summarized_at: "2026-12-20"
category: "engineering"
tags: ["reverse-engineering", "linux-gaming", "proton", "리소스", "출처한계"]
---

# GTA VI, 이제 Linux에서 30fps로 플레이 가능해져

> 출처: [GTA VI, 이제 Linux에서 30fps로 플레이 가능해져](https://news.hada.io/topic?id=39279) (GeekNews 경유) · 정리일 2026-12-20
>
> **출처 한계**: `news.hada.io` 차단으로 원문·댓글은 확인하지 못했다. WebSearch로 유출된 GTA VI의 비공식 PC 이식 프로젝트 "PengVIn"이 실제로 존재하며 Linux 지원 작업이 진행 중이라는 점은 확인했지만, ***"평균 34.4fps", "PortWatch VI 종합 점수 98%로 1위" 같은 구체 수치는 찾지 못했다*** — 검색된 다른 수치들(CNF 빌드 31fps, Vertex V2 등)과 다르다. 가벼운 게임 소식성 리소스 글이라 핵심 전이는 가볍게만 다룬다.

## 한 줄 요약

**유출된 Xbox 버전 GTA VI를 Linux에서 돌아가게 이식한 비공식 프로젝트 PengVIn이 레이 트레이싱을 켠 채로도 플레이 가능한 프레임레이트를 달성했다고 알려졌지만, 구체 수치(34.4fps 등)는 개발자·추적 사이트의 자체 보고일 뿐 독립 검증은 없다.**

## 핵심 포인트

- **PengVIn의 실존 확인**: WebSearch로 확인한 바, PengVIn은 유출된 Xbox Series용 GTA VI를 PC(Windows·Linux)에서 실행 가능하게 만드는 비공식 이식 프로젝트이며, 2026-12-13에도 주요 업데이트가 있었다.
- **구체 수치는 미확인**: Slack 발췌의 "평균 34.4fps", "RTX 4070·Ryzen 7 7700X 기준", "Xbox 대비 그래픽 충실도 99%", "PortWatch VI 종합 점수 98%로 13개 빌드 중 1위" 같은 수치는 WebSearch로 교차확인하지 못했다. 비슷한 추적 사이트(PortWatch, TweakTown 허브)의 존재는 확인되지만, 이 정확한 수치가 거기서 나온 것인지는 특정하지 못했다.
- **비공식 PC 이식의 전반적 상황**: 여러 팀(PengVIn, VODKA, Vertex V2, CNF 등)이 경쟁적으로 GTA VI의 비공식 PC/Linux 이식을 시도하고 있으며, Rockstar의 공식 PC 출시는 2027년 이후로 예상된다. 각 프로젝트 모두 ***개발자 자체 보고 수치에 의존***하고 있어 독립 벤치마크가 부족한 영역이다.

## 인상 깊은 문장

> "Xbox Series X 대비 그래픽 충실도는 99%이며, 비디오 메모리 10GB와 시스템 RAM 10GB를 사용함" (Slack 봇 발췌, 교차확인 실패)

## 댓글

GeekNews 댓글 수는 확인하지 못했다. **출처 한계**: 이런 비공식 게임 이식 소식은 구조적으로 개발자 자체 보고에 의존할 수밖에 없어, 독립 벤치마크가 나오기 전까지는 모든 수치를 참고용으로만 받아들여야 한다.

## 내 생각 · 적용점

가벼운 게임 소식성 리소스 글이라 억지로 핵심 전이를 세우지 않는다. 유출된 바이너리를 리버스 엔지니어링해 호환 레이어(Proton·Wine 등) 위에서 돌리는 접근 방식 자체는 [[2026-09-02-darling-macos-on-linux-revival]](macOS 바이너리를 Linux에서 돌리는 호환 레이어 프로젝트)와 ***기술적으로 같은 계열***이다 — 플랫폼 간 바이너리 호환을 위한 재구현/에뮬레이션 접근이라는 점에서 느슨하게 연결된다.

## 호스피탈리티 / CRS 적용 포인트

**멀다**: 리소스성 게임 소식으로, CRS/호스피탈리티 업무와의 접점은 없다.

## 연관 자료

- [[2026-09-02-darling-macos-on-linux-revival]] — 플랫폼 간 바이너리 호환이라는 같은 기술 계열의 다른 사례

## 한 달 뒤 회고

*(2027-01-20 즈음 — PengVIn 등 비공식 이식 프로젝트의 실제 성능 수치가 독립 벤치마크로 검증됐는지 가볍게 확인.)*
