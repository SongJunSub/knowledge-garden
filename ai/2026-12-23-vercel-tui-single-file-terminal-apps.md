---
title: "Vercel tui — Node.js 없이 뜨는 TypeScript 터미널 앱, 1.7ms 주장은 3자 벤치마크로 근사 확인"
source_title: "tui"
source_url: "https://github.com/vercel-labs/tui"
source_name: "GitHub (Vercel Labs)"
referrer_url: "https://news.hada.io/topic?id=39534"
published_at: "확인 불가"
summarized_at: "2026-12-23"
category: "ai"
tags: ["vercel", "tui", "typescript", "terminal", "developer-tools"]
---

# Vercel tui

> 출처: [tui](https://github.com/vercel-labs/tui) (GitHub, Vercel Labs) · GeekNews 경유 · 정리일 2026-12-23
>
> **출처 한계.** `news.hada.io`는 차단됐지만, 프로젝트 자체(Vercel Labs 실험 프로젝트, "실험"이라는 라벨)는 WebSearch로 확인됐다. Slack이 전한 벤치마크(네이티브 1.7ms/3.6MB vs Node.js 24 94ms/101MB)는 **부분 교차확인**만 됐다 — Codrops의 3자 리뷰는 "네이티브 시작 시간 약 2ms"라고 적어 1.7ms와 근사하지만 정확히 일치하지 않고, 메모리 수치(3.6MB/101MB)는 어느 2차 소스에서도 재확인하지 못했다. 네이티브 빌드에 쓰는 컴파일러 `scriptc` 자체의 독립 리뷰도 찾지 못했다 — 성능 주장은 사실상 프로젝트 자체 README에 가장 크게 의존한다.

## 한 줄 요약

**개발 중엔 Node.js로, 배포 시엔 네이티브 단일 실행파일로 컴파일되는 TypeScript TUI 라이브러리로, 빠른 시작 시간 주장은 대체로 맞는 방향이지만 정확한 수치는 독립 검증되지 않았다.**

## 핵심 포인트

- `view` 함수가 매번 전체 화면을 상태로부터 다시 그리되, 이전 프레임과 비교해 ***바뀐 부분만 터미널로 전송***하는 구조 — React 가상 DOM을 터미널 안에 재구현하는 Ink류 라이브러리와는 접근이 다르다.
- Node.js 24 이상을 요구하며, 네이티브 빌드에는 별도 컴파일러 `scriptc`가 필요하다.
- 키보드·마우스·붙여넣기·유니코드 문자 너비 처리와 표·트리·대화상자 등 기본 위젯을 제공한다.
- 비슷한 목표(JS/TS를 단일 네이티브 실행파일로)를 가진 대안으로 Bun의 `--compile`, Node.js SEA(Single Executable Applications) 경로가 있어, tui만의 고유 강점은 "터미널 UI 전용"이라는 좁은 과녁에 있다.

## 인상 깊은 문장

> "Vercel Labs experiment for fast terminal apps that compile to native code" (프로젝트 자체 설명)

## 댓글

hada.io 댓글 수 확인 불가. 아직 "실험(experiment)" 라벨이 붙은 초기 프로젝트라 HN/Lobsters의 독립 스레드도 찾지 못했다 — 커뮤니티 검증보다 벤더 발표가 앞서 있는 단계.

## 내 생각 · 적용점

가장 직접적인 전이는 ***[[2026-11-11-vercel-agent-desktop-cli]]와의 같은 벤더 라인***이다 — Vercel이 에이전트 데스크톱 CLI에 이어 터미널 UI 라이브러리까지 내놓는 것을 보면, "에이전트·CLI 도구를 자사 생태계로 끌어들이려는" 일관된 제품 전략으로 읽힌다. [[2026-10-23-worldtui-terminal-world-model]]과 이름은 비슷하지만 성격은 전혀 다르다(worldtui는 터미널에서 돌아가는 월드 모델 데모, Vercel tui는 범용 TUI 프레임워크) — 억지로 엮지 않고 이름 유사성만 기록해 둔다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 내부 CLI 운영 도구(배치 작업 모니터링 대시보드 등)를 만들 때 참고할 만한 프레임워크 정도이지, CRS 도메인 자체와 직접 연결되는 지점은 없다.

## 연관 자료

- [[2026-11-11-vercel-agent-desktop-cli]] — 같은 벤더(Vercel)의 에이전트 CLI 도구, 제품 전략 연속선.
- [[2026-10-23-worldtui-terminal-world-model]] — 이름만 유사한 별개 프로젝트(터미널 월드 모델).

## 한 달 뒤 회고

- 2027-01-23 즈음: tui의 "실험" 라벨이 풀렸는지(정식 버전 승격), 메모리 사용량 수치가 독립 벤치마크로 재확인됐는지 확인.
