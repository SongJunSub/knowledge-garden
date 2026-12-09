---
title: "한 몸에서 이웃으로: Cilium 포크에서 독립한 eBPF n3r Egress Gateway(네이버 D2) — tcx multi-prog로 ***유지보수 효율***을 되찾았다"
source_title: "한 몸에서 이웃으로: Cilium에서 분리해 eBPF 다시 만든 n3r Egress Gateway"
source_url: "https://d2.naver.com/helloworld/1793962"
source_name: "네이버 D2 (d2.naver.com)"
referrer_url: "https://d2.naver.com/helloworld/1793962"
published_at: "2026-12-09"
summarized_at: "2026-12-09"
category: "architecture"
tags: ["ebpf", "cilium", "egress-gateway", "tcx", "kubernetes-networking", "naver-d2"]
---
# 한 몸에서 이웃으로: Cilium 포크에서 독립한 eBPF n3r Egress Gateway(네이버 D2) — tcx multi-prog로 ***유지보수 효율***을 되찾았다

> 출처: [한 몸에서 이웃으로: Cilium에서 분리해 eBPF 다시 만든 n3r Egress Gateway](https://d2.naver.com/helloworld/1793962) (네이버 D2) · 정리일 2026-12-09

## 한 줄 요약

**네이버는 Cilium을 포크해 운영하던 방식의 복잡성과 기능 확장 한계를 넘기 위해, Cilium과 분리된 독립 eBPF 데이터 패스로 n3r Egress Gateway를 새로 만들었다. tcx multi-prog를 활용해 "한 몸(포크)"이 아니라 "이웃(독립 프로그램)"으로 공존하게 만든 것이 핵심 설계 전환이다.**

## 핵심 포인트

- **포크 운영의 한계** — Cilium을 포크해 쓰면 상류(upstream) 변경을 계속 병합해야 하고, 네이버가 필요한 기능을 자유롭게 확장하기 어렵다. 이 복잡성이 독립 구축의 출발점이다.
- **tcx multi-prog로 "이웃"이 됨** — tcx의 멀티 프로그램 지원을 활용해, Cilium의 eBPF 데이터 패스를 건드리지 않고도 ***같은 네트워크 인터페이스에 별도의 Egress Gateway 프로그램***을 붙일 수 있게 설계했다. 유지보수를 Cilium 업그레이드 주기와 분리한 것이 핵심 이득이다.
- **NAT 엔트리 관리와 포트 할당** — 고성능 네트워크 처리를 위해 NAT 엔트리 관리와 포트 할당 알고리즘 같은 핵심 설계를 직접 구현했다.
- **커널 벤치마크 기여** — 이벤트 전달 효율을 극대화하는 과정에서 커널 벤치마크에도 기여했다.

## 인상 깊은 문장

> "한 몸에서 이웃으로: Cilium에서 분리해 eBPF 다시 만든 n3r Egress Gateway" — 네이버 D2 글 제목

## 댓글

**원문 접속 실패.** d2.naver.com은 이 세션에서 WebFetch 자체가 지원되지 않는다는 오류("Claude Code is unable to fetch from d2.naver.com")를 반환했고, WebSearch로도 n3r·tcx multi-prog의 네이버 구현 세부사항을 찾지 못했다(검색 결과는 Cilium 공식 문서·Isovalent 블로그 등 Egress Gateway 일반 개념뿐이었다). 이 노트는 Slack TechArticles 봇 발췌 4줄(마지막 줄 "…"으로 잘림)에 전적으로 근거하며, 실제 성능 개선 수치, NAT 엔트리 관리의 구체적 알고리즘은 전부 미확인이다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든에 이미 쌓인 Cilium eBPF 내부 구조 노트와의 직접 연결

[[2026-08-26-cilium-ebpf-under-the-hood]], [[2026-09-25-cilium-ebpf-under-the-hood-part2]]에서 이미 Cilium의 eBPF 데이터 패스 내부를 다뤘다. 이 글은 그 데이터 패스를 "포크해서 고치는 것"과 "독립 프로그램으로 옆에 붙이는 것" 사이의 실제 트레이드오프를 보여주는 사례다 — **업스트림 프로젝트를 깊이 고치고 싶을 때, 포크보다 플러그인 지점(tcx 같은)을 찾는 쪽이 장기 유지보수 비용을 낮춘다.**

### 핵심 전이 2 — 당근마켓 kube-proxy→nftables 전환과 같은 "네트워크 계층 자체 구현" 계열

[[2026-11-24-daangn-kube-proxy-nftables-migration]]도 표준 컴포넌트(kube-proxy)의 한계를 넘기 위해 네트워크 계층을 직접 다시 짠 사례다. 두 글 모두 "표준/업스트림 컴포넌트가 제공하는 확장 지점이 부족하면, 결국 더 낮은 레이어(eBPF, nftables)에서 직접 구현하게 된다"는 같은 패턴을 보여준다.

## 호스피탈리티 / CRS 적용 포인트

멀다 — eBPF·커널 레벨 네트워킹은 온다 CRS의 운영 스케일에서 직접 다룰 영역이 아니다. 다만 "표준 컴포넌트를 포크해서 쓰는 비용이 쌓이면, 분리 가능한 확장 지점을 찾아 독립시키는 쪽이 장기적으로 싸다"는 설계 원칙만 참고할 만하다.

## 연관 자료

- [[2026-08-26-cilium-ebpf-under-the-hood]] — Cilium eBPF 데이터 패스 내부 구조
- [[2026-09-25-cilium-ebpf-under-the-hood-part2]] — 같은 시리즈 2부
- [[2026-11-24-daangn-kube-proxy-nftables-migration]] — 표준 네트워크 컴포넌트를 직접 다시 짠 같은 계열 사례

## 한 달 뒤 회고

*(2027-01-09 즈음 — d2.naver.com 접속이 가능해지면 n3r의 실제 성능 수치와 tcx multi-prog 구현을 재확인.)*
