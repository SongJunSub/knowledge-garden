---
title: "Pi Roam, 샌드박스 없이 기기 전체 권한으로 돌아가는 Earendil의 멀티플레이어 에이전트 작업공간 (GeekNews 경유, 다수 매체 교차확인)"
source_title: "Pi Roam - AI 에이전트가 직접 기능을 추가하는 셀프호스팅 협업 공간"
source_url: "https://digg.com/tech/bb6o8opq"
source_name: "Earendil 공식 발표 (Digg·runtimewire·tmcnet 등 다수 매체 교차확인)"
referrer_url: "https://news.hada.io/topic?id=39446"
published_at: "2026-12-21"
summarized_at: "2026-12-22"
category: "ai"
tags: ["pi-roam", "earendil", "coding-agent", "self-hosted", "agent-sandbox", "multiplayer-agent"]
---

# Pi Roam, 샌드박스 없이 기기 전체 권한으로 돌아가는 멀티플레이어 에이전트 작업공간

> 출처: [Pi Roam alpha gives AI app-building a co-op mode](https://digg.com/tech/bb6o8opq) 외 다수 매체 · GeekNews 경유(news.hada.io/topic?id=39446) · 정리일 2026-12-22
>
> **출처 한계.** `news.hada.io`는 egress 차단으로 원문 댓글을 못 읽었다. 다만 Pi Roam 자체는 Digg, xerj.org, runtimewire.com, insight.tmcnet.com, explainx.ai 등 ***다수의 독립 매체가 2026-12-21 공개를 공통 보도***해 실존·핵심 내용은 높은 신뢰도로 교차확인됐다. Pi의 공식 보안 문서(pi.dev/docs/latest/security)도 직접 확인해 "샌드박스 없음" 주장을 1차 소스로 뒷받침했다.

## 한 줄 요약

**Pi Roam은 에이전트가 플러그인을 직접 만들어 공유 작업공간을 확장하는 "멀티플레이어 에이전트 OS"지만, 기본값은 샌드박스 없는 기기 전체 권한이다.**

## 핵심 포인트

- Earendil이 기존 CLI 코딩 에이전트 Pi를 셀프호스팅 협업 공간으로 확장한 알파 버전 Pi Roam을 2026-12-21 공개.
- 초대받은 사람은 ***계정 생성이나 설치 없이*** 링크 하나로 세션에 합류해, 실시간으로 같은 작업을 보면서 각자 다른 화면·권한으로 작업.
- 역할은 Viewer-Participant-Editor-Admin 등으로 세분화되지만, 이 역할은 ***Roam 앱 내부 권한일 뿐*** 에이전트가 셸에서 실행하는 명령 권한과는 무관.
- 칸반 보드 같은 기능을 요청하면 에이전트가 ***플러그인을 직접 작성해 작업공간에 추가*** — 빌트인 코딩 앱 자체도 하나의 플러그인.
- **[공식 보안 문서로 확인]** Pi는 기본적으로 내장 샌드박스가 없고, 실행되는 OS 사용자 권한을 그대로 물려받는다. 공식 문서가 직접 "컨테이너·VM·샌드박스 안에서 돌리라"고 권고.
- 대화·문서·인증 정보는 사용자가 직접 운영하는 서버에 저장되며, 원격 연결은 선택적 유료 서비스(Radius, 알파 기간 무료) 또는 자체 터널 사용.

## 인상 깊은 문장

> "Agents run without sandboxing and have full access to the machines they work on." (Pi 공식 보안 문서 및 교차확인 매체 공통 서술)

## 댓글

hada 원문 접속 실패로 댓글 수 확인 불가. 교차확인한 매체들 중 테스터 보고로는 "초대 링크가 같은 네트워크에서만 동작했다"는 불안정성 지적도 있어, 알파 단계의 거친 완성도가 시사된다.

## 내 생각 · 적용점

핵심 전이는 "공유·원격 에이전트 작업공간"이라는 같은 축 위에서 [[2026-12-19-microsoft-ai-agent-platform-sandbox-internals]](통제는 항상 에이전트 바깥에)와 정반대 선택을 했다는 대조다 — Microsoft는 격리를 기본값으로, Pi Roam은 ***속도와 기기 전체 권한을 기본값***으로 택했다. [[2026-12-19-dive-makeup-go-skydive-alternative]]가 강조한 "기본값은 읽기 전용, 제어는 opt-in"이라는 안전 축과도 거울상 관계 — Pi Roam은 반대로 "기본값이 전체 권한, 안전은 opt-in"이다. 같은 날 같은 범주(에이전트 작업공간) 뉴스 안에서 샌드박스 철학이 정반대로 갈리는 사례를 명시적으로 남겨둘 가치가 있다.

## 호스피탈리티 / CRS 적용 포인트

멀다(제한적). 멀티테넌트 환경에서 파트너사 직원에게 에이전트 세션을 공유하는 아이디어 자체는 매력적이지만, "기본값이 기기 전체 권한"인 도구를 PMS·CRS 데이터가 있는 환경에 그대로 들이는 건 리스크가 크다 — 쓴다면 반드시 컨테이너/VM 격리 후 평가.

## 연관 자료

- [[2026-12-19-microsoft-ai-agent-platform-sandbox-internals]] — 통제를 에이전트 바깥에 두는 정반대 설계 철학(대조).
- [[2026-12-19-dive-makeup-go-skydive-alternative]] — "기본값 읽기 전용, 제어는 opt-in" 안전 축과의 거울상 대조.
- [[2026-12-22-google-antigravity-mobile-remote-agent]] — 같은 날 나온 또 다른 원격 에이전트 제어 뉴스.

## 한 달 뒤 회고

- 2027-01-22 즈음: Pi Roam이 알파를 벗어나 기본 샌드박스를 추가했는지, 보안 사고 사례가 보고됐는지 확인.
