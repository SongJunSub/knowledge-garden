---
title: "TinyASR, 30메가 언어팩으로 웹·모바일에서 실시간 받아쓰기를 처리하는 음성 모델(GitHub 직접 확인)"
source_title: "dkaraush/tinyasr"
source_url: "https://github.com/dkaraush/tinyasr"
source_name: "GitHub (dkaraush/tinyasr)"
referrer_url: "https://news.hada.io/topic?id=39826"
published_at: "2026-12-23 (저장소 최신 커밋 기준)"
summarized_at: "2026-12-28"
category: "ai"
tags: ["tinyasr", "on-device", "speech-recognition", "int4", "zipformer", "github-direct-confirmed"]
---

# TinyASR, 30메가 언어팩으로 웹·모바일에서 실시간 받아쓰기를 처리하는 음성 모델

> 출처: [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr) (GitHub, 직접 확인) · GeekNews 경유(news.hada.io/topic?id=39826) · 정리일 2026-12-28

## 한 줄 요약

**TinyASR은 INT4 양자화된 38개 언어팩(팩당 30~38MiB)으로 75개 언어·표기를 지원하는 경량 음성 인식 라이브러리다 — 한국어 팩 36.02MiB 등 Slack 발췌 수치가 저장소 실측과 정확히 일치했고, Chrome에서 실시간 90배 이상 속도로 돌아간다.**

## 핵심 포인트

- GitHub `dkaraush/tinyasr`로 실존하며 Rust로 작성됐다. 아키텍처는 ***Zipformer2(icefall, causal) encoder + stateless RNN-T decoder/joiner***이고, 실시간 스트리밍 경로에는 자체 변형 "Zapformer"(causal + 2-layer causal gated conv)를 쓰고, 완료된 녹음의 2차(전체 문맥) 처리에는 기본 Zipformer2를 쓰는 ***이중 구조***다.
- `models/` 디렉터리에 실제로 ***38개*** `.tzf.gz` 언어 팩이 존재하며, 75개 언어/표기 변형을 커버한다. 한국어 팩(`ko.tzf.gz`) 실제 파일 크기는 37,771,646바이트 ≒ ***36.02 MiB*** — Slack 발췌의 "36MiB"와 정확히 일치했다.
- INT4 양자화로 모델당 gzip 압축 기준 약 30~38 MiB, 로드 시 RAM 약 40~46MB를 쓴다(Slack의 "약 46MB"는 이 범위 상한과 일치). 언어 식별 모델 `tinylid`는 78개 언어, 4-bit Whisper-tiny 인코더, 약 4 MiB로, Silero VAD가 찾은 발화 구간만 분석한다.
- 기능: 말하는 동안 실시간 갱신 + 녹음 종료 후 전체 문맥 반영 재인식, 문장부호·단어 타임스탬프, 300자 초과 시 `tinypar`(700KB)로 자동 문단 분리, 내장 VAD.
- 벤치마크(FLEURS 일부, 저장소 자체 측정): 한국어 WER/CER 5.5 vs MLKit 8.2 vs Apple Speech 5.3(근소하게 더 낮음), 영어 7.8/3.4 vs MLKit 11.6/5.6, 러시아어 5.1/1.4 vs MLKit 11.6/3.4 — ***제3자 재현 검증은 확인되지 않음***.
- 플랫폼별 속도: 웹(WASM SIMD128, Chrome 4스레드 기준 실시간 대비 ***90배 이상***), 모바일(Galaxy Z Fold7 약 48배), 데스크톱(Apple Silicon M5 Pro 4스레드 약 155배).
- 라이선스는 GPL-3.0-or-later이며, 앱과 함께 배포 시 상업·비상업 불문 소스 공개를 요구한다. 학습 데이터는 YODAS v3(CC BY 3.0), VAD는 Silero VAD(MIT).

## 인상 깊은 문장

> "Zipformer2(icefall, causal) encoder, stateless RNN-T decoder and joiner" (src/model.rs 주석, GitHub 직접 확인)

## 댓글

GitHub 클론을 통해 README·Cargo.toml·models/ 디렉터리를 직접 확인해 이례적으로 많은 사실관계를 1차 소스로 검증했다 — 오늘 정리한 글 중 가장 신뢰도가 높다. 다만 `news.hada.io`는 이번에도 접속 차단돼 hada.io 댓글·GeekNews 토론 반응은 확인하지 못했다. 벤치마크 수치는 저장소 제공 표(`benchmark.html`)에만 의존해 제3자 재현 검증은 없다는 점을 밝힌다.

## 내 생각 · 적용점

GPL-3.0 라이선스로 "소스 공개 요구"를 명시한 점이 이 가든에 쌓인 다른 경량 음성 모델들과의 가장 큰 차이다. [[2026-12-22-sherpa-onnx-offline-voice-ai-library]]가 다룬 "인터넷 없이 기기에서 돌아가는 올인원 오프라인 라이브러리"와 설계 목표는 같지만(완전 로컬 처리), TinyASR은 ***라이선스 조건이 더 무겁다*** — 상업적으로 앱에 내장하려면 GPL 전파 조건을 반드시 검토해야 한다. [[2026-12-08-cohere-transcribe-2-nano]]처럼 벤더가 가중치만 공개하는 모델들과 비교하면, TinyASR은 아키텍처(Zipformer2+자체 Zapformer 변형)까지 투명하게 공개했다는 점에서 검증 가능성은 더 높다.

"read 도구가 한 번도 호출되지 않았다"([[2026-12-28-coding-agent-bash-only-file-ops]])는 오늘 다른 노트의 관찰과 비슷하게, 이 모델도 "전용 대형 모델 없이 초경량 전용 아키텍처로 충분하다"는 같은 방향의 증거다 — 범용성보다 좁은 과제에 최적화된 작은 모델이 실사용 기준을 통과하는 사례가 이 가든에 계속 쌓이고 있다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성이 있다(제한적). 온다가 프론트데스크·콜센터 음성 메모를 로컬에서 텍스트로 변환하는 기능을 붙인다면, TinyASR의 "언어팩당 30~40MiB, RAM 46MB 이하"라는 가벼움은 온프레미스·엣지 환경에서도 부담 없이 쓸 수 있다는 참고점이 된다. 다만 GPL-3.0의 소스 공개 조건이 상업 제품 통합에 걸림돌이 될 수 있어, 실제 도입 전 라이선스 검토가 선행돼야 한다.

## 연관 자료

- [[2026-12-22-sherpa-onnx-offline-voice-ai-library]] — 같은 "완전 로컬 오프라인 음성 AI" 목표의 선행 사례, 라이선스 조건이 더 가벼운 대안.
- [[2026-12-08-cohere-transcribe-2-nano]] — 벤더가 가중치만 공개하는 음성 인식 모델, 아키텍처 투명성 면에서 TinyASR과 대조.
- [[2026-12-28-coding-agent-bash-only-file-ops]] — "좁은 과제에 최적화된 작은 도구가 충분하다"는 같은 결의 오늘 다른 사례.

## 한 달 뒤 회고

2027-01-28 즈음: TinyASR의 GitHub stars·실채택 사례가 늘었는지, 벤치마크 수치의 제3자 재현 검증이 나왔는지 확인한다.
