---
title: "Olo - BeOS의 정신을 이어받은 Linux 데스크톱 환경(GitHub, benmyles) — 여러 에이전트를 관리하는 도구는 쌓이는데, ***샌드박싱은 여전히 호스트 계정 몫***이다"
source_title: "benmyles/olo"
source_url: "https://github.com/benmyles/olo"
source_name: "GitHub"
referrer_url: "https://news.hada.io/topic?id=38700"
published_at: "2026-12-10"
summarized_at: "2026-12-10"
category: "ai"
tags: ["linux-desktop", "beos", "agent-harness", "claude-code", "multi-agent", "wayland"]
---
# Olo - BeOS의 정신을 이어받은 Linux 데스크톱 환경(GitHub, benmyles) — 여러 에이전트를 관리하는 도구는 쌓이는데, ***샌드박싱은 여전히 호스트 계정 몫***이다

> 출처: [benmyles/olo](https://github.com/benmyles/olo) (GitHub) · 정리일 2026-12-10

## 한 줄 요약

**Olo는 BeOS 스타일(노란 창 탭, Deskbar, 공간적 Tracker)을 되살린 Rust 기반 Wayland 데스크톱이면서, 동시에 Claude Code·Codex·Antigravity·Pi 에이전트 세션들을 함대처럼 관리하는 "Agent Armada"를 내장한다 — 다만 README는 Armada가 에이전트를 샌드박싱하지 않는다고 명시한다.**

## 핵심 포인트

- **BeOS 복각이 본체, 에이전트 관리는 그 위의 레이어** — Wayland 컴포지터부터 25개 네이티브 앱까지 하나의 네이티브 툴킷으로 통일했고, 노란 창 탭·Deskbar·공간적 Tracker 같은 BeOS 고유 UX를 그대로 가져왔다. 7가지 타일링 레이아웃과 워크스페이스별 설정도 지원한다.
- **Agent Armada — 에이전트 세션을 영속 트리로 관리** — 세션·워크트리·인박스를 로컬 DB에 저장해 재시작 후에도 이어갈 수 있고, 포크된 세션은 명시적으로 "adopt"하기 전까지 읽기 전용으로 열린다. 승인·질문 요청, 잠금과 리소스 슬롯을 쓰는 작업(job) 개념도 있다.
- **"Fleet" 뷰 — 에이전트를 배로 그린 지도** — 리스트·보드·잡 뷰에 더해, 각 에이전트를 함선으로 표시하는 Fleet 지도 뷰를 제공한다. 로컬뿐 아니라 원격 Linux 호스트에서도 함대를 운영할 수 있고, 전용 호스트 계정과 암호화 연결을 쓴다.
- **Token Pool — 구독을 여러 에이전트가 나눠 쓴다** — Claude·ChatGPT 구독을 Claude Code와 Codex 에이전트들이 공유하는 풀로 관리한다. 구독형 요금제 하나로 다수 에이전트 세션을 돌릴 때 생기는 "누가 얼마나 썼는지" 문제를 토큰 풀로 흡수하려는 시도다.
- **"샌드박싱하지 않는다"는 명시적 경고** — README는 Armada가 에이전트를 샌드박싱하지 않으며, 에이전트는 호스트 계정이 할 수 있는 모든 것을 할 수 있다고 밝힌다. Agent Screens(헤드리스 데스크톱)와 공유 vault(비공개 키 바이트를 노출하지 않고 SSH 키·비밀번호 공유)로 위험을 줄이지만, 격리 자체를 보장하지는 않는다.
- **베타, 사양 제약** — Fedora Workstation 44 이상·x86_64·3D GPU가 필요한 베타 소프트웨어이며, MIT 라이선스다.

## 인상 깊은 문장

> "Armada does not sandbox agents — an agent can do whatever the host account can." — [benmyles/olo README](https://github.com/benmyles/olo)

## 댓글

**GitHub README를 직접 확인했다(news.hada.io 토픽 페이지는 이 세션에서 ENOTFOUND로 접속 불가, 레포 README로 직접 교차확인).** hada 댓글 반응이나 추천수는 이번엔 확인하지 못했다 — 원문 토픽 페이지 접속 실패로 커뮤니티 반응 데이터는 공백이다. GitHub 자체의 스타 수·최근 커밋 활동은 이번 조사에서 별도로 확인하지 않았다(README 내용 위주로 정리).

## 내 생각 · 적용점

### 핵심 전이 1 — 멀티 에이전트 관리 도구 계보의 다섯 번째 진입자

이 가든은 이미 비슷한 "여러 코딩 에이전트를 한 화면에서 관리한다" 장르를 여러 번 다뤘다 — [[2026-10-26-corgi-terminal-multi-agent-manager]](터미널 멀티플렉서형), [[2026-10-06-openrig-multi-agent-orchestrator]](하네스를 감싸는 하네스), [[2026-09-18-jcode-parallel-terminal-coding-agent]](경량 병렬 세션), [[2026-09-10-proliferate-parallel-coding-agents-ide]](VC 자금을 받은 IDE형 경쟁자). Olo Agent Armada는 이 장르의 다섯 번째 진입자지만, 접근이 다르다 — 터미널이나 IDE가 아니라 **데스크톱 환경 자체**에 에이전트 관리를 녹였다. "에이전트를 어디서 보여줄까"의 답이 터미널 탭에서 창 관리자 수준으로 올라간 셈이다.

### 핵심 전이 2 — "샌드박싱하지 않는다"는 솔직한 경고가 오히려 신뢰 신호

[[2026-12-06-coding-agent-security-guide-for-enterprises]]나 [[2026-12-09-aws-continuum-ai-agent-penetration-testing]]이 강조하는 건 "에이전트 권한을 호스트 전체로 열어두면 위험하다"는 원칙이다. Olo README가 이 위험을 숨기지 않고 1급 경고로 명시한 건 역설적으로 좋은 신호다 — 적어도 사용자가 "격리됐다고 착각한 채" 민감한 호스트 계정에서 함대를 돌릴 위험은 줄어든다.

### 핵심 전이 3 — Token Pool은 "구독 좌석 관리"의 축소판

[[2026-08-16-maximizing-claude-code-sessions]]이 다룬 캐시·세션 비용 구조 문제와 다른 축에서, Token Pool은 "구독 하나를 여러 에이전트 세션이 나눠 쓸 때 누가 얼마를 썼는지"를 추적하는 거버넌스 문제를 건드린다. 팀 단위로 Claude Code 좌석을 관리하는 조직이라면 같은 질문(세션별 사용량 가시성)을 이미 겪고 있을 것이다.

## 호스피탈리티 / CRS 적용 포인트

**직접 적용은 멀다** — Olo는 개인 개발 환경용 데스크톱이라 CRS/PMS 운영과 접점이 없다. 다만 두 원칙은 참고할 만하다: ① 에이전트 함대를 PMS·결제 시스템에 접근 가능한 호스트 계정에서 돌릴 때는 "샌드박싱하지 않는다"는 전제를 명시적으로 깔고 권한을 좁혀야 한다는 점, ② 다수의 에이전트/자동화가 하나의 구독·API 키를 공유할 때 사용량을 세션 단위로 추적하는 거버넌스(Token Pool류)가 비용 통제에 필요하다는 점.

## 연관 자료

- [[2026-10-26-corgi-terminal-multi-agent-manager]] — 같은 장르, 터미널 멀티플렉서형 접근
- [[2026-10-06-openrig-multi-agent-orchestrator]] — 같은 장르, "하네스를 감싸는 하네스" 오케스트레이터
- [[2026-09-18-jcode-parallel-terminal-coding-agent]] — 같은 장르, 경량 병렬 세션 경쟁자
- [[2026-09-10-proliferate-parallel-coding-agents-ide]] — 같은 장르, VC 자금을 받은 IDE형 경쟁자
- [[2026-12-06-coding-agent-security-guide-for-enterprises]] — 반증/대조, "권한을 좁혀야 한다"는 전제와 Armada의 "안 좁힌다"는 정직한 고백 대비
- [[2026-08-16-maximizing-claude-code-sessions]] — 계열, 멀티 세션 환경에서의 비용·구독 관리 문제

## 한 달 뒤 회고

*(2027-01-10 즈음 — Olo Agent Armada가 베타를 벗어났는지, 샌드박싱 옵션이 추가됐는지, 그리고 비슷한 장르의 Corgi·OpenRig·Proliferate 중 어느 쪽이 실사용자를 더 모았는지 비교.)*
