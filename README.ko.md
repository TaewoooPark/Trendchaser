# Trendchaser

**AI 신호의 흐름을 위한 프리즘 — 잡음을 흩뜨리고, 의미 있는 것만 다시 모은다.**

<p align="center">
  <img src="https://img.shields.io/github/license/TaewoooPark/Trendchaser?style=flat-square&labelColor=000000&color=333333" alt="License">
  <img src="https://img.shields.io/github/stars/TaewoooPark/Trendchaser?style=flat-square&logo=github&logoColor=white&labelColor=000000&color=333333" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/TaewoooPark/Trendchaser?style=flat-square&labelColor=000000&color=333333" alt="Last commit">
  <img src="https://img.shields.io/badge/status-live-000000?style=flat-square&labelColor=000000&color=333333" alt="Status">
  &nbsp;
  <img src="https://img.shields.io/badge/Python_3.11+-000000?style=flat-square&logo=python&logoColor=white&labelColor=000000" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Cloud_scheduled_sessions-000000?style=flat-square&labelColor=000000" alt="Cloud scheduled sessions">
  <img src="https://img.shields.io/badge/feedparser-000000?style=flat-square&labelColor=000000" alt="feedparser">
  <img src="https://img.shields.io/badge/trafilatura-000000?style=flat-square&labelColor=000000" alt="trafilatura">
  <img src="https://img.shields.io/badge/requests-000000?style=flat-square&labelColor=000000" alt="requests">
  <img src="https://img.shields.io/badge/BeautifulSoup-000000?style=flat-square&labelColor=000000" alt="BeautifulSoup">
  <img src="https://img.shields.io/badge/lxml-000000?style=flat-square&labelColor=000000" alt="lxml">
  &nbsp;
  <img src="https://img.shields.io/badge/Telegram_HTML-000000?style=flat-square&logo=telegram&logoColor=white&labelColor=000000" alt="Telegram HTML">
  <img src="https://img.shields.io/badge/KakaoTalk_relay-000000?style=flat-square&logo=kakaotalk&logoColor=FEE500&labelColor=000000" alt="KakaoTalk relay">
  <img src="https://img.shields.io/badge/Obsidian_sync-000000?style=flat-square&logo=obsidian&logoColor=white&labelColor=000000" alt="Obsidian sync">
  <img src="https://img.shields.io/badge/Notion_API-000000?style=flat-square&logo=notion&logoColor=white&labelColor=000000" alt="Notion API">
  &nbsp;
  <img src="https://img.shields.io/badge/RSS_%2F_Atom-000000?style=flat-square&logo=rss&logoColor=white&labelColor=000000" alt="RSS / Atom">
  <img src="https://img.shields.io/badge/GitHub_releases-000000?style=flat-square&logo=github&logoColor=white&labelColor=000000" alt="GitHub releases">
  <img src="https://img.shields.io/badge/PyPI-000000?style=flat-square&logo=pypi&logoColor=white&labelColor=000000" alt="PyPI">
  <img src="https://img.shields.io/badge/npm-000000?style=flat-square&logo=npm&logoColor=white&labelColor=000000" alt="npm">
  <img src="https://img.shields.io/badge/HuggingFace-000000?style=flat-square&logo=huggingface&logoColor=white&labelColor=000000" alt="HuggingFace">
  <img src="https://img.shields.io/badge/arXiv-000000?style=flat-square&logo=arxiv&logoColor=white&labelColor=000000" alt="arXiv">
  <img src="https://img.shields.io/badge/Hacker_News-000000?style=flat-square&logo=ycombinator&logoColor=white&labelColor=000000" alt="Hacker News">
  <img src="https://img.shields.io/badge/YouTube-000000?style=flat-square&logo=youtube&logoColor=white&labelColor=000000" alt="YouTube">
  <img src="https://img.shields.io/badge/Bluesky-000000?style=flat-square&logo=bluesky&logoColor=white&labelColor=000000" alt="Bluesky">
  <img src="https://img.shields.io/badge/X_following-000000?style=flat-square&logo=x&logoColor=white&labelColor=000000" alt="X following">
</p>

> *"다 읽는 건 불가능하고, 다 안 읽으면 진짜로 일어나고 있는 변화를 놓친다."*

[English README](./README.md) &nbsp;·&nbsp; [**taewoopark.com** — author site](https://taewoopark.com)

<p align="center">
  <img src="./assets/logo.png" alt="Trendchaser 로고 — 점들이 프리즘의 빛처럼 분산하고 수렴하는 패턴." width="320">
</p>

---

> **본 레포는 Trendchaser의 기술 리포트입니다.**
> 실제 서빙되는 실시간 정보들은 카카오톡 오픈채팅방에서 확인할 수 있습니다 (익명 가입 가능):
> **→ https://open.kakao.com/o/pfQMgHsi**
>
> 구현 소스(PRISMA)는 비공개입니다. 본 레포는 설계·소스·파이프라인을 문서화합니다.

---

## 목차

1. [받는 사람의 입장에서](#받는-사람의-입장에서)
2. [왜 prism인가](#왜-prism인가)
3. [무엇이 "새 소식"인가 — 구간 모델](#무엇이-새-소식인가--구간-모델)
4. [어떻게 도착하는가](#어떻게-도착하는가)
5. [Architecture](#architecture)
6. [파이프라인 단계](#파이프라인-단계)
7. [틀리지 않게 하는 장치](#틀리지-않게-하는-장치)
8. [소스 카탈로그](#소스-카탈로그)
9. [채널이 죽었을 때 — 자가 복구](#채널이-죽었을-때--자가-복구)
10. [점수화 공식](#점수화-공식)
11. [기술 스택](#기술-스택)
12. [장애 모드 & 회복력](#장애-모드--회복력)
13. [출력 포맷](#출력-포맷)
14. [Telemetry & 검증](#telemetry--검증)
15. [설계 원칙](#설계-원칙)
16. [진행 상태](#진행-상태)
17. [릴리즈 노트](#릴리즈-노트)
18. [Author](#author)

---

## 받는 사람의 입장에서

하루 네 번, 짧은 뉴스 브리프가 폰으로 도착한다. 다루는 것은 한 가지다 — **직전 브리프와 지금 브리프 사이에 새로 뜬 AI·개발 소식.** "최근 24시간의 좋은 글"이 아니라 "지난번 이후 달라진 것"이다.

토픽 하나가 메시지 하나다. 헤드라인, 한 문장짜리 `▸` 불릿 3-4개, 링크 두 개.

```
[AI] Anthropic, 에이전트 SDK 정식 공개

▸ 무엇: 도구 호출과 메모리를 한 단계 추상화한 공식 SDK가 나왔다.
▸ 새 점: 기존 API 위에서 장기 실행 작업을 중단·재개할 수 있다.
▸ 쓸모: 직접 짠 에이전트 루프를 걷어낼 수 있다.

🔗 자세히: https://taewoopark.com/trendchaser/...
🔗 원문: https://www.anthropic.com/news/...
```

[웹 archive](https://taewoopark.com/trendchaser)에는 같은 토픽에 3-4문단의 해설과, 그 소식이 언제 떴는지를 적은 출처 줄이 함께 남는다. 섹션은 `[AI]`와 `[Dev]` 둘뿐이다.

신문 읽듯 읽으면 된다. 직접 돌리는 건 아무것도 없다.

---

## 왜 prism인가

프리즘은 백색광 안에 이미 들어 있던 스펙트럼을 **분산**시켜 보여 주고, 두 번째 프리즘이 그중 필요한 파장만 다시 **수렴**시켜 쓸 수 있는 빛으로 만든다.

Trendchaser는 당신의 일일 AI/Dev 피드에 대해 그 두 번째 프리즘 역할을 한다.

매일 도착하는 빔은 이미 너무 넓다. AI 랩의 발표, 개발 도구의 릴리스 노트, 패키지 레지스트리, 논문 목록, Hacker News, 큐레이터의 뉴스레터, 한국·중국 매체, X의 타임라인까지. Trendchaser는 그 전체를 펼친 다음, 지난번 이후 새로 뜬 것만 남겨 하루 네 번의 짧은 브리프로 다시 모은다.

```
   sources ──┐
   sources ──┤        ╱╲          ╲   ╱
   sources ──┼──────▶ ╱  ╲ ──────▶ ╲ ╱ ──▶  brief
   sources ──┤       ╱    ╲        ╳
   sources ──┘      ╱──────╲      ╱ ╲
                분산 + 구간 판정      수렴
```

---

## 무엇이 "새 소식"인가 — 구간 모델

2026-12 개정의 중심이다. 이전에는 슬롯마다 고정된 lookback 창(아침 13시간, 그 외 5시간)과 "발행 24시간 이내" 컷으로 신선도를 판정했다. 지금은 브리프마다 **수집 구간**이 하나 있고, 그 구간 안에 뜬 것만 소식이다.

- **시작점** = 직전에 *발행된* 브리프가 수집을 시작한 시각. 슬롯 시각표가 아니라 실제 기록(`state/last_run.json`)이다. 앞 회차가 실패했으면 구간이 그만큼 길어지고(최대 36시간), 기록이 없으면 슬롯별 기본값(아침 13시간, 그 외 5시간)을 쓴다.
- **통과 조건** = `시작점 < 뜬 시각 ≤ 지금`.
- **뜬 시각**(`surfaced_at`)은 채널의 성격에 따라 다르게 잡는다.

| 채널 | 뜬 시각 |
|---|---|
| 발행 시각을 분 단위로 주는 직접 피드 (블로그·릴리스·뉴스룸) | 발행 시각 |
| 순위·집계·큐레이션 (Hacker News, 트렌딩, 논문 큐레이션) | Trendchaser가 **처음 수집한** 시각 |
| 날짜만 주거나 시각이 없는 목록 (changelog 페이지 등) | 처음 수집한 시각. 단 원문 날짜가 오래됐으면 제외 |
| 발행 시각 없이 "마지막 수정 시각"만 주는 피드 | 처음 수집한 시각. 예전 글을 오늘 고친 것은 소식이 아니다 |
| 여러 글에 똑같은 시각이 찍힌 피드 (피드를 만든 시각, 일괄 수정) | 시각 없음으로 취급. 일괄 수정 묶음은 올리지 않는다 |

처음 수집한 시각은 작은 장부(first-seen ledger)에 남는다. 채널을 처음 붙인 날에는 그 채널의 기존 목록 전체가 "기준선"으로 등록될 뿐 소식으로 올라오지 않는다. 한 번 탈락한 항목은 같은 구간의 재실행에서도 다시 올라오지 않는다.

이 모델이 막는 것은 세 가지다. 2주 묵은 글이 순위 사이트에 다시 올라와 "방금 공개"로 읽히는 일, 오래된 문서의 수정 시각이 새 발행처럼 보이는 일, 그리고 한 회차가 빠졌을 때 그 사이의 소식이 통째로 사라지는 일.

시각은 사람이든 모델이든 손으로 쓰지 않는다. 출처 줄의 시각은 수집 기록에서 도구가 써 넣는다.

---

## 어떻게 도착하는가

하루 네 슬롯 (KST). 슬롯은 분량과 파일 이름을 정할 뿐이고, 무엇이 실리는지는 위의 구간 모델이 정한다.

| 슬롯 | 시각 | 정원 | 보통의 구간 |
|---|---|---|---|
| **morning** | 10:00 | 최대 AI 6 + Dev 4 | 전날 22시 이후 — 미국·유럽의 하루 |
| **afternoon** | 14:00 | 최대 AI 4 + Dev 3 | 10시 이후 |
| **evening** | 18:00 | 최대 AI 4 + Dev 3 | 14시 이후 — 아시아 마감 |
| **night** | 22:00 | 최대 AI 4 + Dev 3 | 18시 이후 — 미국 오전 |

정원은 상한이지 채워야 하는 할당량이 아니다. 구간 안에 쓸 만한 소식이 적으면 적게 보낸다. 다만 최소 3개는 채우려고 순서대로 시도한다 — 점수 기준 완화 → 외부 검색으로 구간 안의 1차 발신 보강 → (그래도 모자라면) 구간 직전 24시간 안의 소식을 모자란 수만큼만. 구간이 정말 조용했다면 3개를 넘겨 채우지 않는다.

발행 순서는 **웹 → 기록 → Telegram → 볼트 → 채널 점검**이다. 웹 반영이 실패하면 구간 시작점을 옮기지 않으므로 다음 회차가 같은 구간을 다시 본다. 14일 누적 dedup으로 한 사건은 한 번만 실린다. 한 채널이 죽어도 나머지는 그대로 송출된다.

---

## Architecture

클라우드의 예약 세션(Claude Code)이 매 슬롯 전체 파이프라인을 서버 사이드에서 실행한다 — 운영자의 컴퓨터는 꺼져 있어도 된다. 결정형 Python이 수집·구간 판정·중복 제거·검증·발행을 맡고, 모델은 그 사이에서 후보를 읽고 고르고 쓰는 일만 한다. 모델이 쓴 문장은 검증 관문 두 개를 통과해야 나간다.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/flow-map.ko-dark.svg">
    <img alt="Trendchaser 신호 흐름 노드 맵. 입력 네 가지(채널 목록 1,488개, 전용 수집기, X 팔로잉 타임라인 164계정, 직전 회차의 상태)가 수집으로 모이고, 구간 판정, 주제 거르기, 중복 제거, 본문 읽기, 후보 추리기를 지난다. 선별·작성 단계가 [AI]/[Dev] 토픽을 쓰면 검증 단계가 출처·시각·링크·근거·수치를 수집 기록과 대조하고, 걸린 토픽은 고치거나 빼고 다시 검증한다. 발행 관문을 통과하면 웹, 기록, Telegram(카카오톡 오픈채팅으로 중계), 볼트, 채널 점검 순서로 발행한다. 새 구간 시작점·이미 본 항목·고쳐진 채널 목록은 다음 회차로 넘어간다." src="./assets/flow-map.ko.svg" width="100%">
  </picture>
</p>

| # | 단계 | 하는 일 |
|--:|---|---|
| 1 | **수집** | 채널 1,488개와 전용 수집기를 병렬로 읽는다(약 2분). 채널별 결과를 `ok / empty / blocked / dead / error`로 기록 |
| 2 | **구간 판정** | 항목마다 뜬 시각을 붙이고 구간 밖은 버린다 |
| 3 | **주제 거르기** | 범위가 넓은 매체의 글은 AI·개발 어휘가 있을 때만 통과 |
| 4 | **중복 제거** | 같은 회차 안, 그리고 최근 14일 브리프와 주소·제목 기준으로 |
| 5 | **본문 읽기** | 상위 60개의 원문을 받아 발췌 |
| 6 | **후보 추리기** | 채널 가중치 × 신호, 관련도, 신선도, 확산 속도로 정원의 3배수 후보를 만든다 |
| 7 | **선별 · 작성** | 세션(모델)이 후보를 읽고 점수를 매기고 `[AI]`/`[Dev]` 토픽을 쓴다 |
| 8 | **검증** | 출처·시각·링크·근거·수치를 수집 기록·원문과 대조. 걸리면 고치거나 빼고 다시 (최대 3회) |
| 9 | **발행 관문** | 네트워크 없이 장부와 브리프를 대조. 하나라도 걸리면 발행하지 않는다 |
| 10–13 | **발행** | 웹(`briefs.json`) → 기록(`main`) → Telegram → KakaoTalk 중계 → Obsidian 볼트 |
| 14 | **채널 점검** | 죽은 채널을 복구 → 교체 → (최후) 끄기. 다음 회차부터 적용 |

Two-branch 게시 전략: 코드·설정·`state/seen.json`·`state/last_run.json`은 `main`에(다음 회차가 최신 dedup 상태와 구간 시작점을 본다), 브리프·수집 기록·검증 장부·Obsidian 노트·graph layer·`briefs.json`은 `claude/brief-stream`에 누적되어 Obsidian과 웹사이트가 그 브랜치를 follow한다.

---

## 파이프라인 단계

### 1. 수집

입력은 세 갈래다.

- **채널 목록** — 한 줄이 한 채널인 설정 파일. 1,488개 채널, 호스트 807곳. 형식이 제각각이라(RSS/Atom, JSON API, Markdown changelog, 날짜가 붙은 HTML 목록, 사이트맵) 수집기 하나가 응답 내용을 보고 형식을 판별한다. GitHub 릴리스는 실행 환경에서 github.com이 막혀 있어 릴리스 미러·PyPI·npm·raw 파일 경로로 읽는다.
- **전용 수집기** — 목록의 한 줄로 표현되지 않는 것들: Hugging Face 논문·모델·포스트, Hacker News(상위·속보·AI 검색), Anthropic 사이트맵, Bluesky·Mastodon 검색.
- **X 팔로잉 타임라인** — 아래 [X](#x--팔로잉-타임라인) 참조.

`ThreadPoolExecutor`로 병렬 수집하고 호스트별로 요청 간격을 둔다. 각 수집기는 raise하지 않는다 — 실패는 `failures[]`와 채널별 건강 기록으로 모인다. 채널별 결과(`ok / empty / blocked / dead / error`)는 회차마다 건강 장부에 쌓여 [자가 복구](#채널이-죽었을-때--자가-복구)의 근거가 된다.

URL은 canonicalize한다(UTM/tracking 파라미터 제거, host 소문자, 끝 슬래시 정규화). Title은 NFKD + 소문자 + 공백 정규화. Item ID = `sha1(canonical_url)[:40]`.

### 2. 구간 판정

항목마다 `surfaced_at`(뜬 시각)과 `time_basis`(`published` 또는 `first_seen`)를 붙이고, `시작점 < surfaced_at ≤ 지금`을 통과한 것만 남긴다. 순위·집계·날짜만 있는 목록은 first-seen 장부를 조회해 "우리가 처음 본 시각"으로 판정한다. 채널을 새로 붙였거나 교체한 회차에는 그 채널의 목록이 기준선으로만 등록된다.

### 3. 주제 거르기

종합 매체·종합 기술지처럼 범위가 넓은 채널(`general` 115개)의 글은 AI·개발 어휘 사전에 걸릴 때만 통과한다. 랩 블로그·릴리스 피드 같은 `core` 채널(1,373개)은 거르지 않는다. 섹션이 정해지지 않은 채널(`auto`)은 이 사전으로 글마다 `[AI]`/`[Dev]`를 판정한다.

### 4. 중복 제거

1. **영구 dedup** — `state/seen.json`이 최근 14일 동안 실린 item ID + `title_norm`을 보유. 둘 중 하나만 매치해도 drop.
2. **회차 내부** — 같은 `id` 또는 `title_norm`이 여러 채널에서 등장하면 가중치가 가장 높은 1개만 유지.
3. **브리프 history** — 최근 14일치 브리프 본문과 URL/제목 overlap(Jaccard ≥ 0.6), 그리고 의미 기반 content-entity match(회사 + 제품 + 버전/사건어)로 대조한다. URL이 달라도 같은 사건이면 drop. 이 비교는 정규식이 아니라 모델이 한다.

X에서는 여러 팔로잉 계정이 리포스트한 글이 원글 한 건으로 묶인다.

### 5. 본문 읽기

Pre-rank 상위 60개의 원문을 `trafilatura`로 받아 발췌한다. 항목별 try/except — 실패하면 `body_excerpt=""`로 두고 계속한다. upstream 요약이 DOM 추출보다 정확한 채널(논문 초록, 모델 카드 등)은 우회한다. 60개는 뒤의 검증에서 토픽이 탈락했을 때 교체 후보에도 본문 context가 있도록 둔 여유분이다.

### 6. 후보 추리기 (shortlist)

결정형 룰로 정원의 **3배수** pool을 만든다: morning AI 18 / Dev 12, 그 외 슬롯 AI 12 / Dev 9.

- **섹션 분류** — 채널 목록이 정한 섹션 → `auto` 채널은 어휘 사전으로 글마다 판정.
- **1차 발신 강제** — AI 쪽 1차 발신 후보 1건, Dev 쪽 1차 발신 후보 1건, 주요(major/minor) 릴리스 1건을 must-keep으로 보호한다. 점수 높은 집계 채널에 밀려나지 않게.
- **X 증폭 강제** — 팔로잉 계정 3곳 이상이 리포스트한 게시물 1건을 후보로 올린다. 리포스트는 "많이 퍼졌다"는 근거이지 사실의 근거가 아니므로, 토픽이 되려면 [작성자 등급 규칙](#x--팔로잉-타임라인)을 그대로 통과해야 한다.
- **구조적 cap** — 집계·레이더 채널, YouTube·Bluesky·팟캐스트, 트렌딩 피드, 같은 채널 반복(≤ 6)을 브리프 작성 전에 코드 단계에서 제한한다.

### 7. 선별 · 작성

세션이 `profile.md`(큐레이션 프로필)를 읽고 후보마다 [6축 점수](#점수화-공식)를 매긴 뒤, 의미적 룰을 위에서 아래로 적용해 정원 안의 최종셋을 고른다.

- Mute·구간 밖·14일 중복 같은 hard cutoff
- 보도(매체) 항목은 같은 사건의 1차 발신이 풀에 있으면 그쪽을 출처로 쓴다 ("context only")
- `[Dev]`는 AI가 아닌 개발 분야의 1차 발신이다 — 언어·런타임 릴리스, devtool·프레임워크, infra·백엔드, 하드웨어, 개발자에게 직접 영향을 주는 빅테크 정책·보안 사고, 반도체. AI 모델·연구 발표는 `[AI]` 몫이다
- 패치 릴리스·pre-release는 보안 수정이거나 breaking change가 아니면 단독 토픽이 아니다
- 생성 7일이 넘은 트렌딩 항목은 더 신선한 1차 발신이 남아 있는 한 자리를 차지하지 못한다
- 순위·집계에서 온 항목은 URL slug와 본문 첫 문단으로 원문 발행 시점을 다시 확인한다. 30일 이상 차이가 나면 "재부각"으로 쓰고, 1년 넘은 글이면 뺀다

토픽은 Telegram card + 웹 상세 구조로 쓴다: `## [AI]` 또는 `## [Dev]` heading, `▸ 라벨: 한 문장` 불릿 3-4개, `<!-- DETAIL -->` 아래 웹 전용 해설 3-4문단, 마지막에 출처 줄 하나.

### 8–9. 검증 · 발행 관문

[틀리지 않게 하는 장치](#틀리지-않게-하는-장치)에서 따로 설명한다.

### 10–13. 발행

1. **웹** — 브리프·수집 기록·검증 장부·다시 만든 `briefs.json`을 `claude/brief-stream` tip 위에 1 commit으로 fast-forward push. 웹사이트가 이 파일을 읽으므로 이 시점에 [taewoopark.com/trendchaser](https://taewoopark.com/trendchaser)에 반영된다. 동시 push로 tip이 움직이면 re-fetch 후 재시도(최대 3회).
2. **기록** — 선정 항목을 `state/seen.json`에, 이번 회차의 수집 시작 시각을 `state/last_run.json`에 써서 `main`에 push. 이것이 다음 브리프의 구간 시작점이 된다. 웹 반영이 실패했으면 이 단계를 건너뛴다 — 발행되지 않은 브리프가 다음 구간의 시작점이 되면 안 된다.
3. **Telegram** — `<!-- TG-SPLIT -->` marker마다 메시지 하나. 토픽 card는 불릿만 남기고 출처 줄을 `자세히`(웹 deep-link) + `원문`(수집된 source URL) 링크 두 개로 바꾼다. `<!-- DETAIL -->` 해설과 diagnostics footer는 웹에만 남는다. KakaoTalk 오픈채팅은 Telegram의 downstream이다.
4. **볼트** — Telegram이 나간 뒤에 Obsidian 노트, typed relation, graph cluster를 다시 만들어 `claude/brief-stream`에 올린다. 볼트 작업이 소식 전달을 늦추지 않게 순서를 뒤로 뺐다. 마지막에 브리프와 Obsidian export가 원격 브랜치에 실제로 도착했는지 확인하고, 누락이면 Telegram으로 알린다.

### 14. 채널 점검

브리프가 다 나간 뒤에 한다. [채널이 죽었을 때 — 자가 복구](#채널이-죽었을-때--자가-복구) 참조.

---

## 틀리지 않게 하는 장치

모델이 쓴 문장을 그대로 내보내지 않는다. 브리프는 두 개의 관문을 지나야 나간다.

**검증 (`verify_brief`)** — 토픽마다 실제로 확인하고 결과를 회차별 검증 장부에 남긴다.

| 확인 | 방법 |
|---|---|
| 출처 | 인용한 주소가 **이번 회차에 수집된 항목**인가. 수집되지 않은 주소는 쓸 수 없다 |
| 시각 | 출처 줄의 시각을 수집 기록의 뜬 시각으로 **도구가 덮어쓴다**. 그 시각이 구간 안인가 |
| 링크 | 주소를 실제로 열어 응답을 확인한다 (죽은 링크는 탈락) |
| 근거 | 원문 또는 수집된 발췌를 실제로 읽었는가 |
| 수치 | 불릿·해설의 숫자가 원문에 있는가. `15억` ↔ `1.5 billion` 같은 표기 차이는 값으로 비교한다 |

코드 대조에 앞서 모델이 먼저 원문을 읽는다. 소속·저자, 약자 풀이, 수치, 모델/repo 식별자, 직접 인용 같은 load-bearing claim을 원문 URL과 대조하고, 실패한 claim은 지우거나 완화한다. 핵심 사실이 무너지면 토픽을 빼고 후보 pool에서 대체 후보를 올린다.

**발행 관문 (`postcheck`)** — 네트워크 없이 장부와 브리프를 대조한다. 문장에서 나이를 읽지 않는다. 하나라도 걸리면 발행하지 않는다.

| 종료 코드 | 뜻 |
|---:|---|
| 0 | 통과 |
| 2 | 구간 밖 항목 |
| 3 | 형식 위반 (출처 줄·불릿) |
| 4 | 검증 장부가 없거나, 검증 후 브리프가 바뀜 |
| 5 | 토픽이 3개 미만 |
| 6 | 수집되지 않은 주소 인용 |
| 7 | 출처 줄 시각이 수집 기록과 다름 |
| 8 | 죽은 링크, 또는 읽은 근거 없음 |
| 9 | 원문에 없는 수치 |
| 10 | `[AI]`·`[Dev]`가 아닌 섹션 |

걸린 토픽은 세션이 고치거나 뺀 뒤 다시 검증한다(최대 3회). 3회 뒤에도 남으면 그 토픽만 제외하고 footer에 사유를 남긴다.

---

## 소스 카탈로그

2026-12 개정으로 소스 정의가 바뀌었다. 이전에는 소스마다 수집 코드와 설정 entry가 있었고(2026-07 기준 실효 184채널), 지금은 **채널 한 줄이 곧 설정**이다. 수집 대상은 1,488개 채널 + 전용 수집기 + X 팔로잉 타임라인 164계정이다.

### 채널 목록

채널 목록 **1,488개** (등록 1,489 · 꺼짐 1) · 호스트 807곳.

| 묶음 | 채널 | 역할 | 기본 섹션 | 가중치 | 예 |
|---|---:|---|---|---:|---|
| AI 랩·모델 | 241 | 발신 | ai | 1.5 | 랩 뉴스룸·엔지니어링 블로그, 모델 changelog·release notes, 상태 페이지 |
| 개발 도구·에이전트·릴리스 | 454 | 발신 | dev | 1.2 | 에디터·코딩 에이전트 changelog, SDK·프레임워크 릴리스, 플랫폼 블로그 |
| 개발 코어(언어·런타임·클라우드·DB) | 138 | 발신 | dev | 1.1 | Rust·Go·TypeScript·Python·Node, React·Next.js, 클라우드·DB |
| 보안 | 40 | 보도·해설 | dev | 1.0 | 보안 전문지, CISA KEV, 벤더 보안 블로그 |
| 매체 | 79 | 보도·해설 | auto | 1.0 | 기술 매체의 AI·개발 섹션 |
| 중국 매체 | 19 | 보도·해설 | ai | 1.0 | 중국 기술 매체, 중국 AI 뉴스레터 |
| 뉴스레터·큐레이터 | 79 | 보도·해설 | auto | 1.1 | 언어·분야별 주간지, AI 뉴스레터 |
| 전문가 블로그 | 66 | 보도·해설 | auto | 1.2 | 연구자·엔지니어 개인 블로그 |
| 평가·정책·안전 | 45 | 보도·해설 | ai | 1.2 | 평가 기관, 벤치마크 changelog, 정책 연구소, alignment 포럼 |
| 연구 | 22 | 레이더 | ai | 1.0 | arXiv 분야 피드, 논문 큐레이션, 연구실 블로그 |
| 레이더(커뮤니티·트렌딩·카탈로그) | 34 | 레이더 | auto | 1.0 | GitHub trending, HN front, Lobsters, HF trending |
| 한국 | 120 | 보도·해설 | auto | 1.0 | 한국 기술 매체, 기업 기술 블로그, 커뮤니티 |
| 로보틱스 | 10 | 발신 | ai | 1.1 | 로봇 기업 뉴스룸, 로보틱스 전문지 |
| YouTube | 83 | 보도·해설 | auto | 0.9 | 랩·플랫폼·컨퍼런스 채널 |
| Bluesky | 46 | 보도·해설 | auto | 0.8 | 연구자·기자·매체 계정 |
| 팟캐스트 | 12 | 보도·해설 | auto | 0.7 | AI·개발 팟캐스트 |

| 경로 종류 | 채널 |
|---|---:|
| 웹 피드·페이지 | 932 |
| PyPI 릴리스 피드 | 131 |
| GitHub 릴리스 | 109 |
| Hugging Face API | 100 |
| YouTube 채널 | 83 |
| npm 레지스트리 | 63 |
| Bluesky 계정 | 46 |
| 상태 페이지 | 15 |
| Open VSX | 8 |
| Go 모듈 프록시 | 1 |

섹션: AI 337 · Dev 648 · 글마다 판정(auto) 503 — 범위: core 1,373 · general 115 — 발행이 드문 채널 40.

표 읽는 법:

- **역할** — *발신*: 당사자가 직접 내는 소식(랩 블로그, 릴리스 노트). *보도·해설*: 매체·뉴스레터·전문가. *레이더*: 순위·집계·카탈로그 — 처음 수집한 시각으로 판정하고, 단독 근거로 쓰지 않는다.
- **기본 섹션** — `auto`는 글마다 AI/Dev를 판정한다.
- **가중치** — 묶음이 정한다. YouTube·Bluesky·팟캐스트는 한 슬롯에 합쳐서 1개까지.
- **범위** — `general` 채널(종합 매체 등)은 AI·개발 어휘가 있는 글만 통과시킨다.

채널별 주소 목록은 비공개 구현 레포에 있다. 본 리포트는 묶음과 개수만 공개한다.

### 전용 수집기

| ID | 가중치 | 역할 |
|---|---:|---|
| `hf_papers` | 1.7 | Hugging Face Daily Papers — 논문 큐레이션. 처음 수집한 시각으로 판정 |
| `anthropic_news` | 1.6 | anthropic.com/news 사이트맵 |
| `hf_models_new` | 1.5 | 주요 랩 org가 새로 올린 모델 (foundation lab whitelist) |
| `hn_breaking` | 1.4 | Hacker News 시간순 firehose — 초기 모멘텀 |
| `hn_ai_filter` | 1.3 | Hacker News AI/dev 키워드 검색 |
| `hn_top` | 1.2 | Hacker News 누적 점수 상위 |
| `hf_posts` | 1.2 | Hugging Face 커뮤니티 포스트 |
| `bluesky_keyword_ai` | 1.1 | Bluesky AI 키워드 검색 |
| `hf_models_trending` | 0.9 | Hugging Face 트렌딩 모델 — 모델 생성일로 신선도 제어 |
| `mastodon_hashtag_*` | 0.7–0.9 | Mastodon 해시태그 (2개 인스턴스) |
| `x_my_following` | 1.5 | X 팔로잉 타임라인 — 아래 |

`hn_top`은 누적 점수(이미 화제), `hn_breaking`은 초기 모멘텀(곧 화제). 두 채널이 시간 축에서 직교한다. 여기에 X의 계정별 예비 경로 5개를 더해 전용 수집기는 17개다.

### X — 팔로잉 타임라인

X는 채널 목록과 별개다. 전용 X 계정의 **팔로잉 타임라인**(현재 164계정)을 별도의 자체 호스팅 relay가 직전 브리프 시각까지 거슬러 읽어 온다. 이전에는 follow-list를 계정별로 fan-out해 하나씩 조회하고, 그 캐시를 미리 데워 두는 warmer가 필요했다. 지금은 타임라인 한 줄기를 읽는다.

- **팔로우 목록이 곧 수집 대상이다.** 채널 회전은 코드 수정 없이 follow만 바꾸면 된다.
- **리포스트는 원글로 귀속된다.** 여러 팔로잉 계정이 리포스트한 글은 원글 한 건으로 묶이고, 누가 퍼뜨렸는지는 증폭 신호로 남는다. 스레드는 한 건으로 합친다.
- **작성자 등급이 출처 자격을 정한다.** 계정마다 등급이 있다 — 공식 계정 76 · 당사자 15 · 기자 13 · 그 밖의 목소리(연구자·해설자) 60.
  - 공식 계정·당사자가 **자기 조직·제품의 일**을 쓴 게시물은 1차 발신이다. X에만 올라온 발표도 정식 토픽이 된다. 불릿에는 게시물에 적힌 사실만 쓴다.
  - 기자·해설자의 주장·전언·루머는 같은 회차 pool에 교차 근거(1차 발신, 또는 독립된 출처 2곳)가 있을 때만 토픽이 되고, 그때 출처는 1차 발신 쪽이다.
  - 게시물이 블로그·논문·repo를 가리키면 그 글이 원문이다. X 게시물은 본문에서 "@handle이 X에서 알렸다"로만 언급한다.
- **커버리지를 숫자로 남긴다.** 브리프 footer의 `x_coverage=61/164 · newest=… · path=timeline`은 이번 회차에 새 글이 확인된 계정 수, 가장 최근 글 시각, relay가 답한 경로다.
- **실패는 숨기지 않는다.** 타임라인 읽기가 실패하면 계정별 예비 경로로 일부만 받고, 브리프에 `⚠ 이번 회차에 받지 못한 경로: X 팔로잉 (일부만 — 타임라인 실패)` 한 줄이 붙어 Telegram으로 함께 간다.

정식 X API는 쓰지 않는다. relay는 raw 텍스트만 돌려주고, 공개 문서에는 토큰·계정 inventory·follow-list 내용을 싣지 않는다.

---

## 채널이 죽었을 때 — 자가 복구

채널은 죽는다. 주소가 바뀌고, 피드가 없어지고, 로그인 벽이 생긴다. 1,488개를 사람이 지켜볼 수는 없으므로 예약 세션이 **브리프를 웹과 Telegram으로 내보낸 뒤에** 채널을 점검한다 — 점검에서 무슨 일이 생겨도 이미 나간 브리프에는 영향이 없다.

1. **판정.** 회차마다 채널별 결과를 건강 장부에 쌓는다. 연속으로 `dead` 3회 · `error` 4회 · `empty` 6회 · `blocked` 6회를 넘긴 채널만 대상이다. 한두 번의 실패는 무시한다.
2. **같은 사이트 안에서 복구** (코드). 주소 변형 → 페이지가 알리는 피드 → 사이트맵·페이지 안의 목록 경로(`/news`, `/blog`, `/changelog` …) → 레지스트리 대체 경로. 확실한 결과만 자동 반영한다.
3. **동등한 채널로 교체** (세션). 같은 발신자의 다른 공식 경로를 찾아, 실행 환경에서 실제로 읽히는지 확인한 뒤 바꾼다. 제3자 요약·미러는 쓰지 않는다.
4. **끄기** (최후). 7일 넘게 죽어 있고 대체 경로도 없을 때만.

바뀐 내용은 사유와 함께 변경 기록에 남고, `main`에 commit되어 다음 회차부터 적용된다. 한 세션에서 바꾸는 채널은 최대 3개다. 교체된 채널은 기준선부터 다시 잡히므로 옛 글이 새 소식으로 올라오지 않는다.

**전용 수집기는 고치지 않고 알린다.** X·Hacker News·Hugging Face·Bluesky 검색·Mastodon은 채널 목록의 한 줄이 아니라 코드이고, X는 계정 세션에 묶여 있어 예약 세션이 바꿀 수 없다. 대신 이런 경로가 실패하면 그 회차에 바로 건강 장부에 남고, 브리프의 수집 줄 아래에 `⚠ 이번 회차에 받지 못한 경로: …` 한 줄이 붙는다.

---

## 점수화 공식

세션이 선별 단계에서 항목별로 계산한다. core score는 **6-axis composite**이다:

```
total = 0.25·signal       (채널 가중치 × normalized source score)
      + 0.25·affinity     (profile.md와의 의미 매치)
      + 0.20·recency      (뜬 시각 기준 step function)
      + 0.20·novelty      (1차 발신 vs 트렌딩 piggyback 구분)
      + 0.05·velocity     (정규화된 HN/HF velocity)
      + 0.05·freshness    (14일 브리프 중첩 페널티)
```

**Recency** — `published_at`이 아니라 `surfaced_at` 기준이다. 순위·집계 채널의 `published_at`은 사이트 재제출 시각이거나 원문 발행일이라 신선도의 근거가 아니다.

```
hours since surfaced   score
        ≤ 1              100
        ≤ 3               90
        ≤ 6               75
        ≤ 12              60
        그 이상 (긴 구간)   45
```

트렌딩 artifact(트렌딩 모델·repo)는 우리가 본 시각이 아니라 **artifact 생성일**로 잰다: ≤24h 100 / ≤3d 75 / ≤7d 55 / ≤14d 35 / ≤30d 20 / >30d 10. 오래된 repo가 오늘 trending됐다는 이유만으로 신작처럼 보이지 않게 한다.

**Novelty** — "이게 진짜 처음 발신되는 신호인가?"

```
source class                          score
1차 발신 (역할 = 발신; 랩·도구·런타임·    100
  로보틱스 채널, 사이트맵, 랩의 새 모델,
  X 공식·당사자의 자기 발표)
큐레이터·전문가, 집계 상위              65
트렌딩 (artifact 재부각)               생성일 의존
  ≤7일                                  80
  ≤30일                                 50
  ≤90일                                 25
  >90일                                  0
그 외                                   60
```

**Source tier** — 채널의 역할과 묶음으로 판정한다.

| Tier | 대상 | 취급 |
|---|---|---|
| S | 발신 채널(AI 랩·모델, 개발 도구, 개발 코어, 로보틱스), X 공식·당사자의 자기 발표 | 1차 발신. 그 자체로 출처 |
| S+ | 전문가 블로그, 뉴스레터, X 기자·해설자 | 큐레이터 합성 신호 |
| A | 논문 큐레이션, 트렌딩 모델, HN 상위, 연구, 평가·정책 | 채택 신호 |
| B | 매체, 중국 매체 | context only — 1차 발신이 있으면 그쪽을 쓴다 |
| C | 한국 | 도메인 매치 필수 |
| D | YouTube, Bluesky, 팟캐스트 | 한 슬롯 최대 1개 |
| 레이더 | 커뮤니티·트렌딩·카탈로그 | 단독 근거로 쓰지 않는다 |

**교차 소스 boost** — 회차의 항목 전체를 entity(회사 × 제품/모델 × 버전 또는 사건어) 단위로 묶는다. 같은 entity가 Tier S/S+/A 채널에서 독립적으로 등장한 횟수가 2면 +25, 3 이상이면 +50. 승격 신호일 뿐 우회권이 아니다: 구간, 원본 URL 무결성, 검증 관문은 그대로 적용된다.

**Rumor penalty** — 제목이 `Sources:`, `Reportedly` 류로 시작하면 총점 ×0.7.

**Hard cutoff** (점수 무관 즉시 제외): `profile.md` `Mute` 매치 · 구간 밖 · 최근 14일 브리프에 동일 URL/제목/entity 등장 · 릴리스 소음(패치·pre-release 단독) · 해소된 단발 장애 · topic relevance gate(일반 정치, 비-IT 산업 단독, 라이프스타일 등. 빅테크 규제·AI 정책·반도체 수출통제처럼 개발 생태계에 직접 영향을 주는 사건은 통과).

**선정 임계값** — AI 60 미만, Dev 50 미만은 기본 drop. 슬롯 전체가 3 토픽 미만일 때만 순서대로 완화한다: AI 55 → 50 → 45, Dev 40 → 외부 검색으로 구간 안의 1차 발신 보강 → 구간 직전 24시간 이내의 1차 발신을 모자란 수만큼만(개수와 나이는 발행 관문이 강제). 그래도 3개가 안 되면 짧게 보내고 diagnostics에 이유를 남긴다.

---

## 기술 스택

| 레이어 | 선택 | 이유 |
|---|---|---|
| Runtime | **Python 3.11+**, 모든 모듈 상단에 `from __future__ import annotations` | type hint·dataclass 기반 |
| Orchestrator | **클라우드 예약 세션 (Claude Code)** | 하루 네 번 fresh repo clone 위에서 루틴 프롬프트를 처음부터 끝까지 수행. 2026-07에 GitHub Actions + Codex auth로 옮겼던 실행을 다시 예약 세션으로 되돌렸다 |
| 병렬성 | **`concurrent.futures.ThreadPoolExecutor`** (수집 24, 본문 8) + 호스트별 pacing | I/O bound — thread로 충분, asyncio 복잡도 회피 |
| 채널 수집 | 형식 자동 판별 수집기 하나 + **`feedparser` ≥ 6.0.10** | RSS/Atom·JSON·Markdown changelog·HTML 목록·사이트맵을 한 경로로 |
| HTML 추출 | **`trafilatura` ≥ 1.12** + `BeautifulSoup4` + `lxml` | 오픈소스 기사 본문 추출에서 정밀도 최상위 |
| HTTP | **`requests` ≥ 2.31** + 20초 default timeout | 호출별 timeout, 구조화된 에러 처리 |
| Time | **`python-dateutil` ≥ 2.8** | ISO-8601 + RFC-822 강건 파싱 |
| Config | **`pyyaml` ≥ 6.0** — 채널 목록, 전용 수집기, X 등급표, 어휘 사전, `profile.md` | 사람이 직접 편집, push-to-deploy |
| X | 자체 호스팅 relay (serverless) → 팔로잉 타임라인 | 정식 API 없이 raw 텍스트만. 토큰은 relay 밖으로 나오지 않는다 |
| Brief 작성 | 예약 세션의 모델 — 점수화 + 선별 + 산문 작성 | LLM이 큐레이션 판단을 담당, 결정론적 Python이 그것을 감싼다 |
| 검증 | `verify_brief` (네트워크 대조) + `postcheck` (오프라인 관문) | 모델 출력과 발행 사이에 코드가 선다 |
| Delivery | **Telegram Bot API** (HTML mode, sendMessage) · 선택적 **Notion API** archive | Telegram = push, Notion = best-effort archive — 둘 다 무료 |
| Storage | Two-branch git: `main`에 설정·`state/seen.json`·`state/last_run.json`, `claude/brief-stream`에 `briefs/`·수집 기록·검증 장부·Obsidian notes·graph·`briefs.json` | race-safe 상태 + 웹/Obsidian-followable archive |
| Graph layer | deterministic Obsidian export + relation/cluster builder (`networkx`) | embedding이나 유료 vector DB 없이 brief artifact에서 graph note 재생성 |
| KakaoTalk relay | Telegram 메시지를 오픈채팅으로 forward | 카카오 오픈채팅 push의 공식 API 부재 |

벡터 DB 없음. 외부 점수화 서비스 없음. 유료 API 없음. 의도적으로 가볍고 작다.

---

## 장애 모드 & 회복력

| 장애 | 동작 |
|---|---|
| 채널 5xx / timeout | 수집기가 `[]` + warning 반환, 건강 장부에 `error` 기록. 다른 채널은 계속. |
| 채널이 며칠째 죽어 있음 | 연속 실패 임계를 넘기면 발행 뒤 자가 복구 — 같은 사이트 안에서 복구 → 동등한 채널로 교체 → (최후) 끄기. |
| 앞 회차가 통째로 실패 | 구간 시작점이 옮겨지지 않았으므로 다음 회차의 구간이 그만큼 길어진다(최대 36시간). 사이의 소식이 사라지지 않는다. |
| 웹 반영(push) 실패 | 재시도 3회 후 Telegram 알림. 구간 시작점을 옮기지 않아 다음 회차가 같은 구간을 다시 본다. |
| 묵은 글이 순위 사이트에 재등장 | first-seen 장부에 이미 있으면 구간 밖. 처음 보는 글이어도 원문 발행 시점을 다시 확인해 "재부각"으로 쓰거나 뺀다. |
| 예전 글의 수정 시각이 갱신됨 | 수정 시각은 뜬 시각이 아니다. 처음 수집한 시각으로 판정. |
| 환각 claim 위험 | 모델이 원문과 대조 → `verify_brief`가 출처·시각·링크·근거·수치를 코드로 대조 → `postcheck`가 발행을 막는다. |
| 죽은 링크 | 링크를 실제로 열어 확인. 죽었으면 수집된 다른 주소로 바꾸거나 토픽을 뺀다. |
| 원문에 없는 수치 | exit 9. 수치를 고치거나 지운다. |
| 조용한 구간 (토픽 3개 미만) | 점수 완화 → 외부 보강 → 직전 24시간 역보충 순서. 그래도 안 되면 짧게 보내고 `floor_unmet`을 남긴다. |
| X 타임라인 읽기 실패 | 계정별 예비 경로로 일부만 받고, 브리프에 "받지 못한 경로" 한 줄을 붙인다. `x_coverage`로 실제 커버리지를 남긴다. |
| X relay 인증 만료 | 예약 세션이 고칠 수 없는 경로 — 받지 못한 경로로 알리고 나머지 채널로 브리프를 낸다. |
| Telegram chunk 송신 실패 | 메시지별 try/except + 1회 retry with backoff. 실패 메시지가 다음 메시지를 막지 않는다. |
| Notion API 5xx | log 후 진행. Telegram은 그대로 송출. Notion archive는 best-effort. |
| 동시 push race | `state/*`는 `main`에 rebase 후 재시도. `claude/brief-stream`은 원격 tip 위에 temp index로 fast-forward push, 동시 update 시 retry. |
| 조용한 branch publish 실패 | 원격 branch에서 브리프와 Obsidian export 존재를 확인. 누락 시 Telegram alert. |
| 본문 추출 단일 URL 실패 | 항목별 try/except, `body_excerpt=""`로 두고 점수화 계속. |
| env 변수 부재 (TELEGRAM_*) | Delivery가 warning + exit 0 (회차를 죽이지 않음). |

---

## 출력 포맷

브리프 markdown 구조 (`briefs/$DATE-$SLOT.md`):

```markdown
# Trendchaser: 12월 13일 10시 기준 최신 AI/Dev 소식!

<!-- TG-SPLIT -->

## [AI] 에이전트 SDK 정식 공개

▸ 무엇: 도구 호출과 메모리를 한 단계 추상화한 공식 SDK가 나왔다.
▸ 새 점: 기존 API 위에서 장기 실행 작업을 중단·재개할 수 있다.
▸ 쓸모: 직접 짠 에이전트 루프를 걷어낼 수 있다.

<!-- DETAIL -->
웹사이트에만 실리는 확장 해설 3-4문단. 배경, 핵심 내용, 작동 방식,
의의와 한계를 Telegram card보다 길게 설명한다.

(출처: anthropic_news — https://www.anthropic.com/news/... — 2026-12-13 09:40 KST, 약 0시간 전)

<!-- TG-SPLIT -->

## [Dev] 런타임 릴리스

▸ 무엇: ...

<!-- TG-SPLIT -->

> 생성 2026-12-13 10:04 KST · 직전 브리프 이후 12시간 · 후보 5,210 → 구간 안 412 → dedup 371 → 선정 8
> ⚠ 이번 회차에 받지 못한 경로: X 팔로잉 (빈 응답)

<!-- TG-SPLIT -->

---
*Failed sources: 없음 · dedup_skipped: 41*
*Diagnostics: top_signal=anthropic_news(2.40), since_basis=last_run, health={ok=1391 empty=58 blocked=21 dead=9 error=9}, crossref=2, hallu_fetched=8, hallu_fetch_failed=0, x_coverage=61/164 · newest=2026-12-13T00:52 · path=timeline*
<!-- TC-SCORES {"1":{"signal":90,"affinity":85,"recency":100,"novelty":100,"velocity":50,"freshness":100}} -->
```

위 숫자는 형식을 보이기 위한 예시다.

- **출처 줄은 형식이 하나다**: `(출처: {source_id} — {수집된 URL} — YYYY-MM-DD HH:MM KST, 약 N시간 전)`. URL은 이번 회차에 수집된 주소 그대로, 시각은 도구가 수집 기록에서 써 넣는다. 순위·집계에서 온 토픽은 본문에서 그 시각이 무엇의 시각인지("커뮤니티에서 지금 회자") 밝힌다.
- **받지 못한 경로** 줄은 실패한 전용 수집기가 있을 때만 붙고, Telegram으로도 간다.
- Telegram은 `<!-- TG-SPLIT -->` 구간마다 메시지를 하나씩 받는다. 토픽 N개면 제목 + 토픽 N + 수집 줄 = N+2 메시지. `<!-- DETAIL -->` 구간, diagnostics footer, `TC-SCORES` 주석은 Telegram에서 제거되고 brief 파일과 웹 archive에만 남는다.

---

## Telemetry & 검증

| 기록 | 내용 |
|---|---|
| 회차 artifact | 수집 원본, dedup, 본문 발췌, shortlist, 검증 장부가 회차마다 `claude/brief-stream`에 남는다 |
| 구간 근거 | footer `since_basis=last_run / capped / fallback` — 구간 시작점을 어디서 얻었는지 |
| 채널 건강 | footer `health={ok= empty= blocked= dead= error=}` + 회차별 건강 장부 |
| X 커버리지 | footer `x_coverage=새 글 확인 계정/팔로잉 수 · newest · path` |
| 검증 기록 | footer `hallu_fetched=N, hallu_fetch_failed=M`, 탈락 토픽은 `postcheck_dropped=N(사유)` |
| 발행 관문 | `postcheck OK: N topics, M inside the interval`이 아니면 발행하지 않는다 |
| Publish check | canonical brief + Obsidian export가 원격 `claude/brief-stream`에 존재하는지 확인 |
| Website bridge | 발행 단계가 `taewoopark.com/trendchaser`용 `briefs.json`을 재생성 |
| 채널 변경 기록 | 복구·교체·끄기는 사유와 함께 한 줄씩 남는다 |

구현 레포의 오프라인 self-test(구간 판정, 채널 판별, 검증 관문, 자가 복구, X 수집, 전송 포맷 등 28개 모듈)와 relay 단위 테스트가 변경마다 돈다. 2026-12-13 개정은 이 테스트 전체 통과 상태에서 `main`에 반영됐다.

---

## 설계 원칙

- **"새로 뜬 것"만.** 기준은 "최근 24시간"이 아니라 "직전 브리프 이후"다. 좋은 글이어도 지난번에 이미 볼 수 있었던 것이면 소식이 아니다.
- **뉴스 브리프 톤, LinkedIn 톤이 아님.** 압축 topic card + 근거 있는 상세 해설. bullet salad·"thought leadership"·"획기적인" 같은 공허한 형용사 없음.
- **모델은 쓰고, 코드가 확인한다.** 출처·시각·링크·수치는 모델의 주의력이 아니라 수집 기록과의 대조로 보장한다. 시각은 손으로 쓰지 않는다.
- **1차 발신 우선.** 같은 사건이면 당사자의 발표가 출처다. 보도·순위·리포스트는 발견과 확산의 신호이지 사실의 근거가 아니다.
- **누적 dedup.** 송출된 모든 브리프에 대한 14일 rolling window. URL이 달라도 같은 사건이면 한 번만.
- **출처 URL 무결성.** 수집기가 실제로 모은 URL만. 합성·단축·검색 결과 대체 금지. 검증 실패 시 토픽 자체 제외.
- **장애 격리와 가시성.** 한 채널의 실패가 다른 채널을 끌고 내려가지 않는다. 받지 못한 경로는 숨기지 않고 브리프에 적는다.
- **스스로 고친다.** 죽은 채널은 다음 회차 전에 복구하거나 교체한다. 사람이 1,488개를 지켜보지 않는다.
- **Push to deploy.** `profile.md`, 채널 목록, 어휘 사전을 편집해 `main`에 push하면 다음 슬롯부터 반영. 재시작·재배포 필요 없음.

---

## 진행 상태

라이브 운영 중. 매일 KST 10:00 / 14:00 / 18:00 / 22:00에 예약 세션이 실행되어 위 KakaoTalk 오픈채팅과 [웹 archive](https://taewoopark.com/trendchaser)로 송출됩니다.

2026-12-13 개정(구간 모델, `[AI]`/`[Dev]` 두 섹션, 채널 1,488개, 검증 관문, 채널 자가 복구, X 팔로잉 타임라인)이 12월 13일 10시 슬롯부터 적용됩니다. X 타임라인 경로는 배포 직후 점검에서 실제 응답과 다음 쪽 넘김까지 확인했고, 정기 회차에서의 안정성은 며칠 더 지켜봅니다 — 그동안 계정별 예비 경로를 남겨 둡니다.

---

## 릴리즈 노트

브리프에 도착하는 내용을 바꾸는 모든 개정의 사용자 관점 변경사항:

| 날짜 | 노트 | 한 줄 요약 |
|---|---|---|
| 2026-12-13 | [`releases/2026-12-13.ko.md`](./releases/2026-12-13.ko.md) · [English](./releases/2026-12-13.md) | 구간 모델 — "직전 브리프 이후 새로 뜬 것"만. `[AI]`/`[Dev]` 두 섹션, 채널 184 → 1,488개, 검증 관문, 채널 자가 복구, X 팔로잉 타임라인 164계정 |
| 2026-07-07 | [`releases/2026-07-07.ko.md`](./releases/2026-07-07.ko.md) · [English](./releases/2026-07-07.md) | PRISMA-Codex 전환 - GitHub Actions + Codex auth, 실효 enabled 채널 184개, 학술/소스 대확장, 교차 소스 확인, 정시 슬롯 guard 반영 |
| 2026-06-12 | [`releases/2026-06-12.ko.md`](./releases/2026-06-12.ko.md) · [English](./releases/2026-06-12.md) | 현재 PRISMA 루프 문서화 - enabled 소스 67개, X follow-list fan-out, topic-card 브리프, 환각 검증, GraphRAG export, ff-only `brief-stream` publish 반영 |
| 2026-05-11 | [`releases/2026-05-11.ko.md`](./releases/2026-05-11.ko.md) · [English](./releases/2026-05-11.md) | 신선도 게이트 정착 — 묵은 글이 "방금 공개"로 오인되던 회귀 종료, 사망한 Meta·Mistral RSS를 라이브 release atom으로 교체, X 채널 신호 복구 |
| 2026-05-04 | [`releases/2026-05-04.ko.md`](./releases/2026-05-04.ko.md) · [English](./releases/2026-05-04.md) | Release firehose 확장 + novelty axis — 1차 발신 신호가 브리프 상단으로 |

---

## Author

**Taewoo Park** — KAIST 물리학·수학과학 복수전공, KAIST Ultrafast Spin Dynamics Lab 연구 인턴. 물리·코드·문화를 정렬해 문명 단위의 솔루션으로 가는 길을 만든다.

<p align="center">
  <a href="https://taewoopark.com"><img src="https://img.shields.io/badge/Website-taewoopark.com-000000?style=flat-square&logo=safari&logoColor=white&labelColor=000000" alt="Website"></a>
  <a href="https://github.com/TaewoooPark"><img src="https://img.shields.io/badge/GitHub-TaewoooPark-000000?style=flat-square&logo=github&logoColor=white&labelColor=000000" alt="GitHub"></a>
  <a href="https://x.com/theoverstrcture"><img src="https://img.shields.io/badge/X-@theoverstrcture-000000?style=flat-square&logo=x&logoColor=white&labelColor=000000" alt="X"></a>
  <a href="https://www.linkedin.com/in/taewoo-park-427a05352"><img src="https://img.shields.io/badge/LinkedIn-Taewoo%20Park-000000?style=flat-square&logo=linkedin&logoColor=white&labelColor=000000" alt="LinkedIn"></a>
  <a href="https://www.instagram.com/t.wo0_x/"><img src="https://img.shields.io/badge/Instagram-@t.wo0__x-000000?style=flat-square&logo=instagram&logoColor=white&labelColor=000000" alt="Instagram"></a>
  <a href="https://www.instagram.com/hustlyarchiv.kr/"><img src="https://img.shields.io/badge/Archive-@hustlyarchiv.kr-000000?style=flat-square&logo=instagram&logoColor=white&labelColor=000000" alt="Instagram archive"></a>
  <a href="mailto:ptw151125@kaist.ac.kr"><img src="https://img.shields.io/badge/Email-ptw151125@kaist.ac.kr-000000?style=flat-square&logo=gmail&logoColor=white&labelColor=000000" alt="Email"></a>
  <a href="https://open.kakao.com/o/pfQMgHsi"><img src="https://img.shields.io/badge/Trendchaser_Open_Chat-000000?style=flat-square&logo=kakaotalk&logoColor=FEE500&labelColor=000000" alt="Trendchaser Open Chat"></a>
</p>

함께 만드는 다른 것들:
[NODEPROMPT](https://github.com/TaewoooPark/NODEPROMPT) &nbsp;·&nbsp; [PAIDEIA](https://github.com/TaewoooPark/PAIDEIA) &nbsp;·&nbsp; [PAIDEIA-codex](https://github.com/TaewoooPark/PAIDEIA-codex) &nbsp;·&nbsp; [taewoopark.com](https://github.com/TaewoooPark/taewoopark.com)

---

<p align="center">
  <sub>Trendchaser — 분산하고, 구간으로 거르고, 수렴한다.</sub>
</p>
