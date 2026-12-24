---
title: "HatchZip — 압축을 풀면서 원본 공간을 재사용해 디스크 여유 공간을 반으로 줄이는 도구"
source_title: "hatchzip"
source_url: "https://github.com/xevrion/hatchzip"
source_name: "GitHub (xevrion/hatchzip)"
referrer_url: "https://news.hada.io/topic?id=39590"
published_at: "미확인"
summarized_at: "2026-12-24"
category: "engineering"
tags: ["cli-tool", "disk-space", "archive", "rust", "developer-tools"]
---

# HatchZip

> 출처: [hatchzip](https://github.com/xevrion/hatchzip) (GitHub, xevrion) · GeekNews 경유 · 정리일 2026-12-24
>
> **출처 한계.** news.hada.io 차단. GitHub README는 직접 확인(149,485자 중 앞부분)했고, Slack 발췌의 수치(180GB→200GB, 필요 공간 380GB→200GB 남짓)와 README 설명이 일치해 신뢰도는 높다.

## 한 줄 요약

**압축 파일을 끝에서부터 풀면서 다 푼 만큼 원본을 잘라내는 방식으로, 압축본과 결과물을 동시에 보관할 디스크 여유 공간이 없어도 압축을 풀 수 있게 해주는 Rust CLI 도구 — "풀면서 원본이 줄어든다(the archive shrinks as your files hatch)"는 게 핵심 트릭이자 되돌릴 수 없는 전제다.**

## 핵심 포인트

- 180GB 압축·200GB 해제 기준, 기존 도구(WinRAR·7-Zip·unzip)는 압축본+결과물 동시 보관을 위해 ***약 380GB***가 필요하지만 HatchZip은 ***200GB를 조금 넘는 수준***이면 된다.
- ZIP·7z·tar 계열(`.tar.gz/bz2/xz/zst`)·단일 압축 파일·RAR 볼륨·ISO/UDF 이미지 등 폭넓은 포맷을 지원하며, RAR은 별도 빌드 옵션이 필요하다.
- `hatchzip check`로 아무것도 바꾸지 않고 필요 공간을 미리 계산할 수 있고, 기본 2GB 예약 공간을 남겨 디스크가 완전히 꽉 차지 않게 한다.
- 중단·크래시에도 `.hatchzip`/`.hatchzip-tail` 진행 파일 덕에 ***이어서 재개***할 수 있고, `hatchzip restore`로 남은 조각을 정상 아카이브로 되돌릴 수 있다.
- ***돌이킬 수 없다는 경고가 명확하다*** — 원본 압축 파일은 작업 중 실제로 줄어들어 없어지므로, 보존하려면 `--keep-archive`를 쓰거나 미리 별도 사본을 만들어야 한다.
- README 자체 벤치마크에서 `bsdtar`·`7zz` 같은 최速 도구보다 대부분 포맷에서 느리다고 인정한다 — "공간을 아끼는 대신 속도를 내준다"는 트레이드오프가 투명하게 공개돼 있다.

## 인상 깊은 문장

> "the archive shrinks as your files hatch" (README)

## 댓글

hada 댓글 수 확인 불가(원문 차단).

## 내 생각 · 적용점

이 글은 가벼운 리소스형 도구라 억지로 핵심 전이를 만들지 않는다. 굳이 결을 찾자면 [[2026-11-29-npkill-node-modules-cleaner]]와 "디스크 공간이라는 눈에 안 보이는 제약을 전용 도구로 되찾는다"는 같은 종류의 실용적 유틸리티라는 정도다 — 둘 다 화려한 기술보다 ***"항상 있던 귀찮음을 정확히 겨냥한 좁은 도구"***라는 점이 닮았다.

## 호스피탈리티 / CRS 적용 포인트

접점 없음. CRS 운영과는 무관한 개발자 로컬 환경용 유틸리티다.

## 연관 자료

- [[2026-11-29-npkill-node-modules-cleaner]] — 디스크 공간 문제를 겨냥한 같은 결의 실용 도구.

## 한 달 뒤 회고 (2027-01-24)

NTFS/APFS 구멍 뚫기(hole punching) 호환성 검증이나 Windows 코드 서명이 진행됐는지 정도만 가볍게 확인(선택).
