---
title: "Cosmopolitan Libc 5.0 출시, errno가 심볼에서 컴파일 타임 상수로(jart/cosmopolitan, GitHub 공식 릴리스 페이지 확인) — 멀티 OS 단일 바이너리의 대가로 C 확장 문법 하나를 다음 버전에서 없앤다"
source_title: "Release v5.0.0 · jart/cosmopolitan"
source_url: "https://github.com/jart/cosmopolitan/releases"
source_name: "GitHub 공식 릴리스 페이지 (WebFetch 원문 확인)"
referrer_url: "https://news.hada.io/topic?id=38844"
published_at: "2026-12-10 (릴리스 페이지에 '10 Dec'으로만 표기, 연도 비표기)"
summarized_at: "2026-12-13"
category: "engineering"
tags: ["cosmopolitan-libc", "cross-platform", "single-binary", "c", "portability"]
---
# Cosmopolitan Libc 5.0 출시, errno가 심볼에서 컴파일 타임 상수로(jart/cosmopolitan, GitHub 공식 릴리스 페이지 확인)

> 출처: [Release v5.0.0 · jart/cosmopolitan](https://github.com/jart/cosmopolitan/releases) (GitHub, WebFetch 원문 확인) · [GeekNews](https://news.hada.io/topic?id=38844) 경유 · 정리일 2026-12-13

## 한 줄 요약

**C/C++ 프로그램을 한 번 빌드해 Linux·macOS·Windows·BSD에서 같은 실행 파일로 돌릴 수 있게 하는 Cosmopolitan Libc가 5.0을 출시했다 — `EINVAL`·`O_CREAT`·`SIGINT` 같은 상수를 심볼에서 컴파일 타임 상수로 바꾸면서, 그 값을 `case` 문에 쓰기 위해 넣어뒀던 자체 컴파일러 확장을 다음 릴리스에서 제거하기로 했다.**

## 핵심 포인트

- **"멀티 OS 호환"의 대가는 C 표준에서 벗어난 확장** — errno 등을 심볼(런타임에 결정되는 값)로 다뤄오다 보니, 이를 `switch`/`case`에서 쓰려면 C 표준이 요구하는 "컴파일 타임 상수" 제약을 어기는 자체 컴파일러 확장이 필요했다. 5.0에서 상수화하며 그 확장을 다음 릴리스에서 걷어내겠다고 예고했다 — 호환성을 넓히려고 만든 임시방편을, 표준 호환성을 넓히려고 다시 걷어내는 순서다.
- **스레드 확장성 개선** — `malloc()`/`realloc()`에 스레드 확장성을 더하고 재시작 가능 시퀀스(restartable sequences)와 OS별 `cosmo_mremap()` 처리를 활용했다. `open_memstream()`도 새로 쓸 수 있게 됐다.
- **POSIX 적합성·Windows 지원 동시 개선** — `fscanf()`의 POSIX 적합성을 다듬고, Windows 경로 처리를 개선했으며 `vfork()`를 구현했다. SQLite가 요구하는 `fcntl` 파일 잠금도 추가해, Windows에서 SQLite를 쓰는 바이너리의 호환성이 올라간다.
- **빌드 체인 자체도 최신화** — 커밋 기준 GCC 16.2·LLVM 23으로 업그레이드했고, C11 threads API 추가, NetBSD·Windows용 `fexecve` 구현, TLS 처리 방식 변경 등이 포함됐다. (Slack 발췌의 Python 3.14/CUDA 13 관련 내용은 GitHub 릴리스 페이지에서 확인되지 않았다 — 아래 "댓글" 참고.)

## 인상 깊은 문장

> "errno values changed from symbols to constants" — GitHub Release v5.0.0 변경 로그 요지(WebFetch 원문 확인, 한국어 의역)

## 댓글

**GitHub 공식 릴리스 페이지(github.com/jart/cosmopolitan/releases)는 WebFetch로 직접 열람해 확인했다.** 다만 Slack 발췌에 있던 "Python 3.14 공식 지원"·"NVIDIA CUDA 13.0 지원 `tensorflow-cuda13` 패키지" 내용은 이 릴리스 페이지에서 확인되지 않았다 — 같은 배치의 TensorFlow 2.22 기사 내용과 Slack 발췌 단계에서 섞였을 가능성이 있다. 이 노트는 GitHub에서 직접 확인된 내용만 "핵심 포인트"에 남기고, 확인 안 된 부분은 포함하지 않았다. news.hada.io 원문은 이 세션에서 WebFetch ENOTFOUND. hada 댓글 수·HN/Lobsters 큐레이션 여부도 확인 불가.

## 내 생각 · 적용점

### 핵심 전이 — "한 바이너리로 여러 OS를 돈다"는 목표를 푸는 서로 다른 층위

[[2026-09-02-darling-macos-on-linux-revival]]는 Linux 위에서 macOS 바이너리를 그대로 돌리기 위해 **API 호출을 가로채 재구현하는 에뮬레이션 계층**을 택했다. Cosmopolitan Libc는 반대 방향이다 — 실행 파일 하나가 ELF이자 PE이자 Mach-O로도 읽히게 만들어, 애초에 **빌드 시점에 모든 OS를 포괄**하는 "Actually Portable Executable" 전략을 쓴다. 에뮬레이션(사후 호환)과 범용 바이너리(사전 포괄)는 같은 문제의 서로 다른 해법이라는 점에서 나란히 둘 만하다.

## 호스피탈리티 / CRS 적용 포인트

**직접 적용은 멀다** — 온다의 CRS/PMS는 대부분 서버·컨테이너 환경에서 Linux 기준으로 돌아가며, 멀티 OS 단일 바이너리가 필요한 상황(예: 온프레미스 키오스크에 Windows/Linux 양쪽 배포)이 생기면 참고할 수 있는 정도다. 다만 "표준 호환성을 넓히려고 과거의 임시방편을 다음 릴리스에서 과감히 걷어낸다"는 운영 원칙 자체는, 레거시 호환 코드를 오래 끌고 가는 대신 명확한 제거 시점을 미리 공지하는 방식으로 참고할 만하다.

## 연관 자료

- [[2026-09-02-darling-macos-on-linux-revival]] — 대조, 같은 "여러 OS에서 같은 바이너리를 돌린다"는 목표를 에뮬레이션 계층으로 푸는 반대편 접근

## 한 달 뒤 회고

*(2027-01-13 즈음 — errno 상수화에 따른 `case` 확장 제거가 실제로 다음 릴리스에서 이뤄졌는지, 그리고 Slack 발췌의 Python 3.14/CUDA 13 내용이 TensorFlow 2.22 기사와 섞인 것인지 원문 커밋 로그로 재확인.)*
