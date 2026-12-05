---
title: "libkrun — 프로그램에 microVM 기반 프로세스 격리를 추가하는 라이브러리 (GitHub 경유) — Podman이 crun과 krunkit, 두 경로로 다르게 쓴다"
source_title: "libkrun"
source_url: "https://github.com/containers/libkrun"
source_name: "GitHub (containers/libkrun)"
referrer_url: "https://news.hada.io/topic?id=38395"
published_at: "확인 불가"
summarized_at: "2026-12-05"
category: "engineering"
tags: ["microvm", "process-isolation", "kvm", "hypervisor-framework", "podman", "virtio"]
---
# libkrun — 프로그램에 microVM 기반 프로세스 격리를 추가하는 라이브러리 (GitHub 경유) — Podman이 crun과 krunkit, 두 경로로 다르게 쓴다
> 출처: [libkrun](https://github.com/containers/libkrun) (GitHub, containers/libkrun) · GeekNews 경유 · 정리일 2026-12-05

## 한 줄 요약

**libkrun은 KVM(Linux)·Hypervisor.framework(Apple Silicon)로 가벼운 microVM을 띄워 프로세스를 별도 커널에서 실행하게 하는 동적 라이브러리다 — Podman은 이걸 Linux에서는 crun을 통한 개별 컨테이너 격리로, macOS에서는 krunkit을 통한 GPU 가속 VM으로, 서로 다르게 활용한다.**

## 핵심 포인트

- 애플리케이션에서 **가벼운 가상 머신(microVM)을 띄워 프로세스를 별도 커널에서 실행**할 수 있게 하는 동적 라이브러리. VMM(가상 머신 모니터)에 필요한 최소한의 에뮬레이션 장치만 포함하며, **Rust와 C API**를 모두 제공함
- 일반용 `libkrun` 외에 AMD SEV용 `libkrun-sev`, Intel TDX용 `libkrun-tdx` 변형이 있어, 기밀 컴퓨팅(confidential computing) 환경까지 같은 설계로 확장함
- 콘솔, 블록, **virtio-fs(파일시스템)**, GPU, 네트워크, vsock, 메모리 balloon 등 virtio 장치를 지원하고, 네트워킹은 **TSI(소켓 시스콜을 vsock으로 전달)**와 **virtio-net(passt·gvproxy 프록시)** 두 방식을 제공함
- **Linux에서는 KVM, Apple Silicon Mac에서는 Hypervisor.framework**로 하드웨어 가상화를 사용하며, Windows 지원은 개발 중임
- **Podman은 두 곳에서 활용**함. Linux에서는 `crun`을 통해 개별 컨테이너에 VM 격리를 적용(`--runtime=krun` 또는 OCI 어노테이션)하고, macOS에서는 `krunkit`을 통해 GPU 가속 VM을 실행함
- VM 경계가 장치를 통해 노출된 **호스트 자원까지 자동으로 제한하지는 않는다**는 보안 주의사항이 README에 명시돼 있어, VMM의 호스트 권한·노출 경로를 별도로 제한해야 함

## 인상 깊은 문장

> "VM 경계가 장치를 통해 노출된 호스트 자원까지 제한하지는 않으므로, VMM의 호스트 권한과 노출 경로를 직접 제한해야 한다" (GitHub README 요약)

## 댓글

hada.io 원문 댓글 수·HN/Lobsters 큐레이션 여부는 확인하지 못했다(`news.hada.io` WebFetch 접근 차단, `getaddrinfo ENOTFOUND`). 다만 이 노트는 Slack 발췌가 아니라 **GitHub 저장소(containers/libkrun)의 README를 WebFetch로 직접 읽어 작성**했다 — 이번 다이제스트 9건 중 원문을 가장 직접적으로 확인한 사례다. 한 가지 한계: README의 main 브랜치는 1.x와 호환되지 않는 **2.0(개발 중)**이라고 명시돼 있어, 프로덕션에서 쓰는 `stable-*` 브랜치와 세부 사양(장치 목록 등)이 다를 수 있다. macOS 빌드 절차나 krunkit 자체의 상세 구현은 별도 문서로 안내돼 있어 이 README만으로는 확인하지 못했다.

## 내 생각 · 적용점

- **전이 1 — "범용 VM만으로는 부족하다"는 문제에 Podman이 실제로 답한 두 가지 방식이다**: [[2026-08-28-general-vm-not-enough-agent-isolation]]이 범용 VM 격리만으로는 에이전트 격리가 충분하지 않다고 경고했는데, libkrun은 그 반대 방향 — **범용 VM보다 훨씬 가벼운 microVM을 컨테이너 인터페이스 뒤에 숨기는** 절충안이다. crun 경로(Linux)와 krunkit 경로(macOS)가 서로 다른 활용이라는 점도 중요하다 — 같은 라이브러리가 "컨테이너처럼 쓰고 VM처럼 격리"(Linux)와 "GPU 가속 개발 VM"(macOS)이라는 다른 문제를 동시에 푼다.
- **전이 2 — [[architecture/2026-11-18-naver-container-vm-isolation-part1-kata-containers]]가 다룬 Kata Containers와 같은 층위의 다른 구현이다**: 네이버 글이 Kata Containers로 "컨테이너 인터페이스를 유지하며 VM 수준 격리 경계를 얻는다"고 했는데, libkrun은 그 설계 패턴을 Rust/C 라이브러리 형태로 더 가볍게 구현한 버전으로 볼 수 있다. Kata가 쿠버네티스 Pod 단위라면, libkrun은 애플리케이션이 직접 링크해 쓰는 더 작은 단위다.
- **전이 3 — [[2026-12-04-agent-harness-needs-ebpf]]가 말한 "하네스가 메커니즘을 소유한다"는 원칙의 또 다른 메커니즘 후보**: eBPF가 커널 안에서 검증된 정책만 실행하게 하는 것처럼, libkrun은 에이전트가 실행하는 코드 자체를 별도 커널(microVM)로 밀어내 "바깥 경계" 격리를 제공한다 — 두 글 모두 "신뢰할 수 없는 코드의 실행 표면을 어떻게 좁히는가"라는 같은 질문에 다른 층위(정책 검증 vs 커널 분리)에서 답한다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). 온다가 AI 에이전트에게 CRS·PMS 연동 코드를 생성·실행시키는 파이프라인을 구축한다면, 컨테이너보다 한 단계 더 강한 격리(microVM)가 필요한 구간에서 libkrun 같은 라이브러리가 "컨테이너 수준의 가벼움 + VM 수준의 격리"를 함께 줄 수 있다. 단, README가 명시하듯 VM 경계가 노출된 장치(네트워크 프록시 등)까지 자동으로 막아주지는 않으므로, 실제 적용 시 네트워크 egress 제한을 별도로 설계해야 한다는 점은 분명히 해둔다.

## 연관 자료

- [[2026-08-28-general-vm-not-enough-agent-isolation]] — 범용 VM 격리의 한계, libkrun은 더 가벼운 microVM으로 그 틈을 메우는 절충안
- [[architecture/2026-11-18-naver-container-vm-isolation-part1-kata-containers]] — "컨테이너처럼 쓰고 VM처럼 격리"하는 같은 설계 패턴의 Kubernetes/Kata 구현
- [[2026-12-04-agent-harness-needs-ebpf]] — "신뢰 경계를 어디서 긋는가"라는 같은 질문의 다른 층위(정책 검증 vs 커널 분리) 접근

## 한 달 뒤 회고

2027-01-05 즈음 — libkrun의 2.0 stable 릴리스 상황, Podman이 `--runtime=krun`을 기본값으로 밀기 시작했는지, Windows 지원이 진행됐는지 GitHub 저장소를 다시 확인한다.
