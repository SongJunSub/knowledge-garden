---
title: "Kyber — PostgreSQL SELECT를 사이드카 없이 Firebase 스타일 실시간 구독으로 바꾸는 확장, WAL 디코딩으로 폴링을 완전히 대체한다"
source_title: "reylosql/kyber"
source_url: "https://github.com/reylosql/kyber"
source_name: "GitHub (원문 README 직접 확인)"
referrer_url: "https://news.hada.io/topic?id=39651"
published_at: "2026-12-17"
summarized_at: "2026-12-25"
category: "backend"
tags: ["postgresql", "realtime", "wal", "live-query", "firebase", "database-extension", "event-driven"]
---

# Kyber — PostgreSQL SELECT를 Firebase 스타일 실시간 구독으로

> 출처: [reylosql/kyber](https://github.com/reylosql/kyber) (GitHub README) · GeekNews 경유(news.hada.io/topic?id=39651) · 정리일 2026-12-25
>
> **출처 한계.** `news.hada.io`는 이 세션에서 접근이 막혔지만, GitHub 저장소(github.com/reylosql/kyber)는 직접 WebFetch로 확인했다. Slack 발췌에 있던 "Zod 개발자 Colin McDonnell이 만들었다"는 제작자 정보는 ***README 어디에도 없어 교차확인에 실패했다*** — 저장소는 `reylosql` 조직 계정 소유이고 개별 제작자 이름이 명시돼 있지 않다. 이 귀속은 확인되지 않은 채로 남긴다(Slack 요약 봇의 오귀속 가능성을 배제할 수 없음).

## 한 줄 요약

**Kyber는 Postgres 내부에서 WAL을 직접 디코딩해 거의 모든 SELECT(조인·집계·CTE·윈도우 함수 포함)를 Firebase 스타일의 추가/변경/삭제 diff 스트림으로 바꿔주는 MIT 라이선스 확장으로, 별도 동기화 서버·폴링·LISTEN/NOTIFY 없이 커밋 시점에 변경분만 구독자에게 밀어준다.**

## 핵심 포인트

- **폴링이 아니라 WAL 디코딩** — 백그라운드 워커가 Postgres WAL을 직접 디코딩해 커밋된 변경을 각 쿼리의 ***읽기 집합(read set)과 대조***하고, 관련 없는 쓰기는 건너뛴 채 변경된 행만 구독자에게 전송한다.
- **최초 구독 시 전체 결과, 이후엔 diff만** — `added`/`changed`/`removed` 세 종류 이벤트만 수신하므로, 상위 N개 순위표 같은 쿼리에서 ***순위가 바뀐 행만*** 전달된다.
- **집계도 증분 갱신** — SUM·COUNT 같은 집계는 Postgres의 전이/역함수로 증분 계산하고, 전체 재실행으로 델타 상태를 검증해 불일치를 자동 복구하는 안전장치가 있다.
- **행 수준 보안 적용** — 변경 스트림은 ***구독자의 role과 RLS 정책을 그대로 통과***해서 전송되므로, 권한 없는 행 변경은 애초에 보이지 않는다.
- **설치·상태** — Postgres 14~19 프리뷰 지원, Docker 이미지·`.deb`·PGXN·소스 빌드 제공, 14~18은 `wal_level = logical` 설정과 재시작이 필요하고 19는 첫 라이브 쿼리 시 자동 활성화된다. 최신 릴리스는 v0.3.0.
- **추적 불가 항목은 명시적으로 거부** — `now()` 같은 비결정적 함수, 카탈로그, 외부/임시 테이블을 쓰는 쿼리는 구독이 거부되며 그 이유도 함께 알려준다 — ***조용히 틀린 결과를 주는 대신 실패를 명확히 알리는*** 설계.

## 인상 깊은 문장

> (README 요약, 직접 인용 아님) "Kyber turns any Postgres SELECT into a live query — without leaving the database." README가 내세우는 핵심 가치제안.

## 댓글

hada 원문 접속 실패로 댓글 수 확인 불가. Hacker News에서도 별도 스레드로 논의된 흔적이 있으나(WebSearch 결과에서 확인), 이 세션에서 그 스레드 내용을 직접 읽지는 못했다.

## 내 생각 · 적용점

**핵심 전이 1 — "사이드카 없이 DB 안에서 끝낸다"는 아키텍처 선택지.** [[2026-10-02-cloudflare-k2-serverless-event-streams]]와 [[2026-12-24-daangn-event-bus-16b-events-a-day]]는 모두 "이벤트를 발생시키는 쪽과 소비하는 쪽을 분리하는 별도 이벤트 버스/스트리밍 레이어"를 다뤘다. Kyber는 정반대 방향의 선택지 — ***이벤트 버스를 아예 만들지 않고 DB 자체가 변경 전파자 역할***을 한다. 두 접근의 트레이드오프(외부 버스는 멀티 컨슈머·팀 간 디커플링에 유리, DB 내장형은 운영 단순성과 지연시간에 유리)를 비교해볼 만하다 — 규모가 작거나 Postgres 하나로 충분한 시스템엔 Kyber류가, 팀이 여럿이고 소비자가 다양하면 이벤트 버스류가 맞을 가능성.
**핵심 전이 2 — RLS 통과 스트림은 "권한 모델을 두 번 구현하지 않는다"는 원칙의 구체 사례.** 실시간 기능을 붙일 때 흔한 실수가 "실시간 채널엔 별도 권한 체크를 깜빡하는 것"인데, Kyber는 설계 자체로 이 실수를 구조적으로 막는다 — 권한은 한 곳(DB의 RLS)에만 정의하고 모든 접근 경로(쿼리·구독)가 그걸 통과하게 만드는 게 안전하다는 일반 원칙.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음.** CRS에서 객실 재고·요금이 변경될 때 OTA 연동 화면이나 프런트데스크 대시보드가 ***폴링 없이 즉시 갱신***되길 원하는 상황(초과예약 방지, 실시간 요금 경쟁 대응)에 구조적으로 들어맞는다. "상위 N개 순위표 쿼리에서 순위 바뀐 행만 전달"이라는 예시는 CRS의 "특정 날짜 범위의 잔여 재고 상위/하위 객실 타입" 같은 쿼리와 거의 동일한 패턴이다. 다만 Postgres 전용이라 현재 DB 스택이 Postgres인지 먼저 확인해야 하고, 아직 프리뷰 단계(v0.3.0)라 프로덕션 도입 전 충분한 검증이 필요하다는 점은 유의. PoC로 요금/재고 실시간 대시보드 한 화면에 먼저 적용해볼 가치가 있다.

## 연관 자료

- [[2026-10-02-cloudflare-k2-serverless-event-streams]] — 외부 이벤트 스트리밍 레이어 접근과의 대조(사이드카 있음 vs 없음).
- [[2026-12-24-daangn-event-bus-16b-events-a-day]] — 대규모 이벤트 버스 설계와의 대조, 규모에 따른 선택 기준 비교.

## 한 달 뒤 회고

- 2027-01-25 즈음: Kyber가 정식(비프리뷰) 버전으로 나왔는지, 실제 프로덕션 도입 사례나 성능 한계(초당 처리량, 구독자 수 제한)에 대한 후속 보도가 있는지 확인. CRS 실시간 대시보드 PoC 검토 여부도 기록.
