---
title: "HDLab Lightning — RTX 3060에서 30B 모델을 초당 91.5토큰으로 돌리는 추론 엔진 (1차 소스 미확보, Slack 발췌 전적 의존)"
source_title: "HDLab Lightning - RTX 3060에서 30B 모델을 초당 90토큰으로 돌리는 추론 엔진"
source_url: "https://news.hada.io/topic?id=39759"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39759"
published_at: "확인 불가"
summarized_at: "2026-12-27"
category: "ai"
tags: ["inference-engine", "rust", "cuda", "quantization", "local-llm", "consumer-gpu", "muse-glimmer"]
---

# HDLab Lightning — RTX 3060에서 30B 모델을 초당 91.5토큰으로 돌리는 추론 엔진

> 출처: [HDLab Lightning - RTX 3060에서 30B 모델을 초당 90토큰으로 돌리는 추론 엔진](https://news.hada.io/topic?id=39759) (GeekNews 토픽, Slack `#개발-뉴스-dev-news` 발췌 경유) · 정리일 2026-12-27
> **출처 확보 실패**: `news.hada.io`는 이 세션에서 `ENOTFOUND`로 차단되어 열지 못했다(최근 계속된 차단과 동일 양상). "HDLab Lightning", "GitHub lightning inference engine Rust CUDA", "19MiB 54.8MiB" 등 여러 조합으로 WebSearch를 시도했으나 **해당 이름의 GitHub 저장소나 발표 글을 전혀 찾지 못했다** — 저장소가 비공개이거나, 검색엔진에 아직 색인되지 않았거나, 실제 명칭이 다를 가능성이 있다. 그 결과 이 노트는 **Slack 발췌 한 문단에 전적으로 의존**한다. Basalt([[2026-12-26-basalt-blackwell-inference-engine-moe-offload]])·Strata([[2026-10-05-strata-qwen38-flash-next-local-inference]]) 노트는 최소한 GitHub README를 1차 소스로 직접 확인했는데, 이번 건은 그 단계조차 밟지 못했다는 점에서 이 가든의 추론 엔진 계열 노트 중 **출처 신뢰도가 가장 낮다.**

## 한 줄 요약
**Rust와 CUDA로 cuBLAS·cuDNN·PyTorch·Triton 없이 GPU 커널을 직접 짠 추론 엔진이, 300억 파라미터 Muse-Glimmer 1.5를 3비트급 양자화로 RTX 3060 12GB(Linux)에서 초당 91.5토큰, RTX 5080 16GB(Windows 11)에서 초당 226.4토큰으로 돌렸다고 자체 벤치마크로 주장한다 — 단, 이 수치를 포함해 노트 전체가 2차 발췌에서 나온 것이라 독립 검증은커녕 1차 소스 확인조차 못한 상태다.**

## 핵심 포인트
- **의존성 제로를 표방** — Slack 발췌에 따르면 Python, PyTorch, Triton은 물론 NVIDIA의 cuBLAS·cuDNN에도 기대지 않고 GPU 연산 커널을 전부 직접 구현했다고 한다. 사실이라면 Strata·Basalt가 ggml/llama.cpp 커널을 재사용하는 것과 달리 ***바닥부터*** 다시 짠 드문 사례다.
- **바이너리 크기가 핵심 셀링포인트** — 모델 가중치를 제외한 실행 파일·라이브러리가 Windows 19MiB, Linux 54.8MiB로, 일반적인 PyTorch/vLLM 설치 환경(6~8GB) 대비 ***약 99% 작다***고 주장한다. 설치 복잡도를 줄이는 방향이라는 점에서 Strata의 "원클릭 설치"와 같은 문제의식의 극단적 버전으로 읽힌다.
- **벤치마크 모델은 Muse-Glimmer 1.5(30B)** — [[2026-08-11-meta-muse-glimmer-30b-local-agentic]]에서 다룬 바로 그 Meta 30B 에이전트 모델이다. 당시 노트는 "K-Quant-17GB 변형, 20GB 미만 4비트"를 다뤘는데, 이번 Slack 발췌는 "3비트급 양자화"라 더 공격적인 압축을 쓴 것으로 보인다 — 다만 정확한 양자화 포맷·KLD/perplexity 손실 수치는 발췌에 없다.
- **RTX 3060 12GB에서 91.5토큰/초, RTX 5080 16GB에서 226.4토큰/초** — 둘 다 ***자체 벤치마크***(제작사 저장소 추정)이고, Slack 발췌 자체가 "(이하 생략)"으로 끊겨 있어 측정 조건(배치 크기, 컨텍스트 길이, 출력 길이, 반복 횟수)을 전혀 알 수 없다.
- **OS 간 비교의 교란 변수** — Linux(3060)와 Windows 11(5080)을 각각 다른 GPU에 묶어 비교해, "GPU 성능 차이"와 "OS/드라이버 차이"가 섞여 있다. 동일 GPU에서 OS별 차이, 또는 동일 OS에서 GPU별 차이를 분리한 수치가 없어 **속도 차이의 몇 퍼센트가 하드웨어 때문이고 몇 퍼센트가 플랫폼 때문인지 이 발췌만으로는 알 수 없다.**

## 인상 깊은 문장
> "Rust와 CUDA로 구현한 오픈소스 LLM 추론 엔진으로, Python, PyTorch, Triton은 물론 NVIDIA의 cuBLAS, cuDNN에도 의존하지 않고 GPU 연산 커널을 직접 구현"
> — Slack 발췌 원문. **이 문장 자체가 검증 대상이지 사실로 확정된 설명이 아니라는 점을 분명히 해 둔다.**

## 댓글
**hada 댓글 수·HN/Lobsters 큐레이션 여부를 이 노트 시점에 전혀 확인할 수 없다.** `news.hada.io`가 세션 내내 `ENOTFOUND`로 막혀 있었고, GitHub 저장소도 특정하지 못했으므로 원문 어디에도 접근하지 못했다. "PASS만 보고하지 않는다"는 이 가든의 원칙을 지키기 위해 명시한다 — **이 노트의 모든 벤치마크 수치·구현 주장은 제3자 Slack 발췌 한 단락에서 나온 것이며, 원저자가 실제로 그렇게 주장했는지조차 1차 소스로 재확인하지 못했다.** 저장소 이름·존재 자체도 검증 불가 상태로 남겨둔다.

## 내 생각 · 적용점
**핵심 전이 1 — "의존성 제로"와 "바이너리 극소형"은 이 가든의 추론 엔진 계열 노트들이 공유하는 한 축의 극단값이다.** [[2026-12-26-basalt-blackwell-inference-engine-moe-offload]]는 거꾸로 "경쟁 엔진의 커널을 적극 재사용"하는 쪽(Strata·llama.cpp/ggml 등 전부 가져다 씀)이었고, HDLab Lightning이 발췌대로 사실이라면 정반대편 — ***아무것도 재사용하지 않고 커널까지 직접 쓰는 쪽***에 선다. 같은 "소비자 GPU로 큰 모델 돌리기" 목표를 완전히 다른 두 전략(재사용 극대화 vs 재사용 제로)으로 공략하는 중이라는 게, 1차 소스를 못 본 채로도 세울 수 있는 유일하게 안전한 전이다.

**핵심 전이 2 — 벤치마크 대상 모델이 겹친다.** [[2026-08-11-meta-muse-glimmer-30b-local-agentic]]이 다루는 Muse-Glimmer 계열을 이번에도 벤치마크 대상으로 삼았는데, "3비트급 양자화로 RTX 3060 12GB에서 91.5토큰/초"가 사실이면 8월 노트가 다룬 "K-Quant-17GB, 20GB 미만" 세팅보다 더 밀어붙인 압축이다. 다만 **이 전이도 정확히는 "Muse-Glimmer가 여러 엔진의 벤치마크 대상으로 반복 등장한다"는 관찰일 뿐**, 수치 자체의 신뢰도를 보증하진 않는다.

**핵심 전이 3 — 정직하게: 이 노트는 전이보다 "검증 실패 사례"로서 가치가 더 크다.** 벤치마크 수치(91.5/226.4 토큰/초, 19MiB/54.8MiB)를 지어내지 않고 Slack 발췌 그대로 인용은 하되, 그 수치들이 **1차 소스 미확보 상태에서는 "주장"이지 "사실"이 아니라는 걸 반복해서 못 박는 것**이 이 노트가 할 수 있는 가장 정직한 기여다.

## 호스피탈리티 / CRS 적용 포인트
온다(B2B 호스피탈리티/CRS) 관점에서 "저가 GPU 한 장으로 온프레미스 로컬 추론 비용을 낮춘다"는 방향 자체는 [[2026-08-11-meta-muse-glimmer-30b-local-agentic]]에서 이미 짚은 것과 동일한 잠재 가치다. 다만 이번 건은 **원칙 적용을 논하기 이전 단계**다 — 저장소 존재도, 벤치마크 재현 조건도, 라이선스도 확인 못 한 엔진을 망분리 환경 도입 후보로 올리는 건 시기상조다. CRS 적용 판단은 **보류**하며, 다음 점검 시 1차 소스를 확보하면 그때 Strata·Basalt와 같은 기준(골든셋 재현, VRAM/RAM 실측)으로 재평가한다.

## 연관 자료
- [[2026-08-11-meta-muse-glimmer-30b-local-agentic]] — 벤치마크 대상 모델(Muse-Glimmer)의 1차 발표 노트. 20GB 미만 4비트 vs 이번 건의 3비트급 양자화 비교점.
- [[2026-12-26-basalt-blackwell-inference-engine-moe-offload]] — 같은 "소비자 GPU로 대형 모델" 목표를 정반대 전략(커널 재사용 극대화)으로 푸는 최근 추론 엔진 노트. 둘 다 자체 벤치마크 미검증이라는 한계도 공유.
- [[2026-10-05-strata-qwen38-flash-next-local-inference]] — 원클릭 설치·계층별 오프로딩으로 같은 문제를 푸는 선행 사례. GitHub README를 1차 소스로 확보한 대조군.

## 한 달 뒤 회고
2027-01-27 즈음: ①`news.hada.io` 접근이 복구되면 이 토픽의 실제 댓글·여론 확인 ②"HDLab Lightning" GitHub 저장소를 실제로 찾아 README의 벤치마크 수치(91.5/226.4 토큰/초, 19MiB/54.8MiB)가 발췌와 일치하는지 대조 ③의존성 제로 주장(cuBLAS/cuDNN 미사용 커널 직접 구현)이 코드 수준에서 사실인지 확인 ④사실로 확인되면 Strata·Basalt와 동일한 재현성 기준으로 재평가해 CRS 적용 가능성 판단을 보류에서 확정으로 전환.
