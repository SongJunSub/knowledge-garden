---
title: "Anarlog, 회의 봇 없이 녹음부터 요약까지 내 컴퓨터에서 처리하는 오픈소스 AI 노트(GitHub 직접 확인, 이전 이름 Hyprnote)"
source_title: "fastrepl/anarlog"
source_url: "https://github.com/fastrepl/anarlog"
source_name: "GitHub (fastrepl/anarlog)"
referrer_url: "https://news.hada.io/topic?id=39823"
published_at: "확인 불가"
summarized_at: "2026-12-28"
category: "ai"
tags: ["anarlog", "meeting-notes", "rust", "gpui", "on-device-stt", "github-direct-confirmed"]
---

# Anarlog, 회의 봇 없이 녹음부터 요약까지 내 컴퓨터에서 처리하는 오픈소스 AI 노트

> 출처: [fastrepl/anarlog](https://github.com/fastrepl/anarlog) (GitHub, 직접 확인) · GeekNews 경유(news.hada.io/topic?id=39823) · 정리일 2026-12-28

## 한 줄 요약

**Anarlog(이전 이름 Hyprnote)는 화상 회의에 봇을 초대할 필요 없이 컴퓨터에서 직접 오디오를 캡처해 회의를 기록하는 Granola의 오픈소스 대안이다 — STT와 LLM 요약 단계를 분리해, 전사·요약 모델을 각각 로컬/구독/자체 API 중 자유롭게 고를 수 있다.**

## 핵심 포인트

- GitHub `fastrepl/anarlog`로 실존하며, Rust + GPUI 기반 네이티브 앱이다. 이전 이름은 ***Hyprnote***였고, 그 전엔 "char"로 불렸다(char는 같은 팀 Fastrepl이 만드는 별도의 AI 할 일 메모 앱).
- 아키텍처는 STT(전사)와 LLM(요약/채팅) 단계가 ***분리***돼 있다. 로컬/직접연결 옵션으로는 Soniqo·Apple Speech(실시간)·Whisper(배치) 전사 + 직접 설정 API·구독·Ollama 등 OpenAI 호환 서버 요약을 쓸 수 있고, 관리형 클라우드(선택, 미국 리전)는 전사에 Soniox/Deepgram Nova 3, 요약에 Claude Sonnet 계열(OpenRouter 경유)을 쓴다.
- 지원 플랫폼: macOS 15+(정식, Apple Silicon/Intel), Windows 10/11 x64(베타), Linux(베타, APT/PKGBUILD/Homebrew/AppImage), CLI와 MCP 서버도 동일 실행 파일로 제공한다. iOS·Android·watchOS 클라이언트 소스도 저장소에 포함돼 있다.
- 라이선스는 커뮤니티 앱이 MIT이고, `enterprise/` 폴더 구성요소만 별도 상업용 라이선스가 적용된다.
- GitHub stars는 조회마다 다르게 집계됐다 — 저장소 직접 조회로는 약 15k 스타·1.1k 포크였지만, 제3자 디렉토리(openalternative.co)는 9,100~10,800개로 집계해 모순이 있다(GitHub API 직접 접근이 이 세션에서 차단돼 재검증은 못했다).
- Slack 발췌의 "한국어 UI, Apple Speech로 한국어 실시간 받아쓰기" 주장은 README에서 직접 재확인하지 못했다 — README는 "Apple Silicon Mac에서 Apple Speech 실시간 온디바이스 전사 가능"이라고만 명시한다.

## 인상 깊은 문장

> "STT와 LLM 단계가 분리된 구조로, 전사와 요약 각각을 로컬 또는 외부 API로 독립적으로 선택할 수 있다" (GitHub README 종합 확인)

## 댓글

GitHub README를 직접 확인해 아키텍처·라이선스·플랫폼 지원 등 핵심 사실관계는 1차 소스로 검증됐다. 다만 `news.hada.io`는 이번에도 접속 차단돼 hada.io 댓글·HN/Lobsters 토론 반응은 미확인이다. 한국어 UI·한국어 실시간 받아쓰기 디테일은 Slack 발췌에만 있고 README에서 직접 재확인하지 못했다는 점을 분명히 밝힌다 — UI 현지화가 앱 내부에만 있어 README에 언급이 없을 가능성이 있다.

## 내 생각 · 적용점

"STT와 LLM을 분리해 각각 독립적으로 벤더를 고른다"는 설계가 핵심이다. 이는 [[2026-11-30-samsung-sotc7-ax-meeting-notes]]가 던진 "AI가 정리한 회의록, 어디까지 믿을 수 있는가"라는 질문에 구조적으로 답하는 방식이다 — 전사(사실 기록)와 요약(해석)을 분리해두면, 요약이 의심스러울 때 전사(원본에 더 가까운 기록)로 거슬러 검증할 수 있다. 하나의 모델이 녹음부터 요약까지 뭉뚱그려 처리하는 설계보다 신뢰 검증 경로가 명확하다.

Rust+GPUI 네이티브 앱이라는 점에서는 [[2026-11-16-dbdelve-rust-gpui-database-client]], [[2026-12-19-quiet-md-rust-gpui-whiteboard-notes]]와 같은 계열이다 — 이 가든에 "Electron/브라우저 엔진 대신 Rust+GPUI로 가벼운 데스크톱 앱을 만든다"는 흐름이 계속 쌓이고 있다는 뜻이다. "봇 없이 로컬에서 캡처"라는 설계는 Zoom/Meet API 권한이나 봇 초대 승인 없이도 회의를 기록할 수 있다는 실용적 이점이 있지만, 동시에 회의 참석자 전원의 동의 없이 녹음이 시작될 위험도 내포한다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성이 있다(제한적). 온다의 영업·CS 미팅 기록을 자동화할 때, STT/LLM을 분리해 민감한 고객 데이터(호텔 계약 조건 등)는 로컬 모델로 전사하고 요약만 선택적으로 외부 API를 쓰는 식의 하이브리드 설계를 참고할 수 있다. 다만 회의 참석자(특히 고객사 담당자)의 녹음 동의 절차는 봇 초대 방식보다 오히려 더 명확히 챙겨야 한다 — "봇이 없다"는 게 "동의가 필요 없다"는 뜻은 아니다.

## 연관 자료

- [[2026-11-30-samsung-sotc7-ax-meeting-notes]] — "AI 회의록을 얼마나 믿을 수 있는가"라는 질문, Anarlog의 STT/LLM 분리 설계가 구조적으로 제시하는 답.
- [[2026-11-16-dbdelve-rust-gpui-database-client]] — 같은 Rust+GPUI 네이티브 데스크톱 앱 계열.
- [[2026-12-19-quiet-md-rust-gpui-whiteboard-notes]] — 같은 계열의 또 다른 경량 데스크톱 앱 사례.

## 한 달 뒤 회고

2027-01-28 즈음: GitHub stars 집계 모순(15k vs 9~10k)이 해소됐는지, 한국어 UI·실시간 받아쓰기 지원이 공식 문서에 반영됐는지 확인한다.
