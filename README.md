# Trendchaser

**A prism for the AI signal stream — disperses noise, converges what matters.**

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

> *"Reading all of it is impossible. Reading none of it means missing the actual shifts."*

[한국어 README](./README.ko.md) &nbsp;·&nbsp; [**taewoopark.com** — author site](https://taewoopark.com)

<p align="center">
  <img src="./assets/logo.png" alt="Trendchaser logo — concentric points dispersing and converging like light through a prism." width="320">
</p>

---

> **This repository is a technical report for Trendchaser.**
> The actual live briefs are delivered to a public KakaoTalk open chat (anonymous join allowed):
> **→ https://open.kakao.com/o/pfQMgHsi**
>
> The implementation source (PRISMA) is private. This repo documents the design, sources, and pipeline.

---

## Table of contents

1. [What you receive](#what-you-receive)
2. [Why a prism?](#why-a-prism)
3. [What counts as "new" — the interval model](#what-counts-as-new--the-interval-model)
4. [How it arrives](#how-it-arrives)
5. [Architecture](#architecture)
6. [Pipeline stages](#pipeline-stages)
7. [What keeps it from being wrong](#what-keeps-it-from-being-wrong)
8. [Source catalog](#source-catalog)
9. [When a channel dies — self-repair](#when-a-channel-dies--self-repair)
10. [Scoring formula](#scoring-formula)
11. [Tech stack](#tech-stack)
12. [Failure modes & resilience](#failure-modes--resilience)
13. [Output format](#output-format)
14. [Telemetry & validation](#telemetry--validation)
15. [Design principles](#design-principles)
16. [Project status](#project-status)
17. [Releases](#releases)
18. [Author](#author)

---

## What you receive

Four times a day, a short news brief lands on your phone. It covers exactly one thing — **the AI and developer news that surfaced between the previous brief and this one.** Not "good posts from the last 24 hours", but "what changed since last time".

One topic is one message: a headline, three or four one-sentence `▸` bullets, and two links. Briefs are written in Korean.

```
[AI] Anthropic, 에이전트 SDK 정식 공개

▸ 무엇: 도구 호출과 메모리를 한 단계 추상화한 공식 SDK가 나왔다.
▸ 새 점: 기존 API 위에서 장기 실행 작업을 중단·재개할 수 있다.
▸ 쓸모: 직접 짠 에이전트 루프를 걷어낼 수 있다.

🔗 자세히: https://taewoopark.com/trendchaser/...
🔗 원문: https://www.anthropic.com/news/...
```

The [web archive](https://taewoopark.com/trendchaser) keeps the same topic with three or four paragraphs of commentary and a source line stating when the item surfaced. There are only two sections: `[AI]` and `[Dev]`.

You read it like a newspaper. You don't run anything.

---

## Why a prism?

A prism takes a single beam of white light, **disperses** it into the spectrum that was already inside, and a second prism **converges** the parts you actually need back into a usable beam.

Trendchaser is that second prism for your daily AI/dev feed.

The beam that arrives every day is already too wide: lab announcements, developer-tool release notes, package registries, paper lists, Hacker News, curator newsletters, Korean and Chinese outlets, the X timeline. Trendchaser spreads all of it out, keeps only what surfaced since last time, and converges that into four short briefs a day.

```
   sources ──┐
   sources ──┤        ╱╲          ╲   ╱
   sources ──┼──────▶ ╱  ╲ ──────▶ ╲ ╱ ──▶  brief
   sources ──┤       ╱    ╲        ╳
   sources ──┘      ╱──────╲      ╱ ╲
              disperse + interval    converge
```

---

## What counts as "new" — the interval model

This is the center of the 2026-12 revision. Freshness used to be judged with a fixed lookback window per slot (13 hours in the morning, 5 hours otherwise) plus a "published within 24 hours" cutoff. Now every brief has one **collection interval**, and only what surfaced inside it is news.

- **Start** = the moment the previously *published* brief began collecting. This is a real record (`state/last_run.json`), not the slot timetable. If the previous run failed, the interval grows by that much (capped at 36 hours); with no record, a per-slot default applies (13 hours for the morning, 5 hours otherwise).
- **Pass condition** = `start < surfaced_at ≤ now`.
- **`surfaced_at`** is determined differently depending on what kind of channel it is.

| Channel | Surfaced at |
|---|---|
| Direct feeds with minute-level publish times (blogs, releases, newsrooms) | publish time |
| Rankings, aggregators, curation (Hacker News, trending lists, paper curation) | the time Trendchaser **first collected** it |
| Lists with a date only, or no time at all (changelog pages, etc.) | first-collected time; excluded if the stated date is old |
| Feeds that expose only a "last modified" time | first-collected time. Editing an old post today is not news |
| Feeds where many entries share one timestamp (feed build time, bulk edits) | treated as having no time. Bulk-edit batches are not surfaced |

First-collected times live in a small first-seen ledger. On the day a channel is attached, its whole existing list is registered as a baseline and nothing is surfaced as news. An item rejected once does not come back on a rerun of the same interval.

The model closes three holes: a two-week-old post reappearing on a ranking site and being read as "just published"; an old document's modification time looking like a new publication; and a skipped run silently swallowing everything that happened in between.

Nobody writes times by hand — neither a person nor the model. The time in each source line is written by a tool from the collection record.

---

## How it arrives

Four slots a day (KST). A slot only decides volume and the file name; what gets in is decided by the interval model above.

| Slot | Time | Quota | Typical interval |
|---|---|---|---|
| **morning** | 10:00 | up to AI 6 + Dev 4 | since 22:00 the previous day — the US/Europe day |
| **afternoon** | 14:00 | up to AI 4 + Dev 3 | since 10:00 |
| **evening** | 18:00 | up to AI 4 + Dev 3 | since 14:00 — the Asian close |
| **night** | 22:00 | up to AI 4 + Dev 3 | since 18:00 — the US morning |

Quotas are ceilings, not targets. If little worth reporting surfaced inside the interval, the brief is shorter. It does try to reach a minimum of three topics, in this order: relax score thresholds → look for primary sources inside the interval via external search → (only if still short) take items from the 24 hours just before the interval, and only as many as are missing. If the interval really was quiet, it does not pad beyond three.

Publishing order is **web → state → Telegram → vault → channel check**. If the web publish fails the interval start does not move, so the next run looks at the same interval again. A 14-day cumulative dedup keeps one event to one appearance. One dead channel never takes the others down.

---

## Architecture

A cloud scheduled session (Claude Code) runs the whole pipeline server-side every slot — the operator's computer can stay off. Deterministic Python handles collection, interval judgment, dedup, verification and publishing; the model only reads the candidates, picks, and writes. What the model writes has to pass two gates before it ships.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/flow-map-dark.svg">
    <img alt="Trendchaser signal-flow node map. Four inputs (the channel list of 1,488 channels, dedicated collectors, the X following timeline of 164 accounts, and state carried from the previous run) converge on Collect, then pass the interval gate, topic filter, dedupe, source reading and shortlist. Curate and write produces [AI]/[Dev] topics; Verify checks source, time, link, evidence and numbers against what the run collected, and failing topics are fixed or dropped and re-verified. After the publish gate, publishing runs in order: web, state, Telegram (relayed to a KakaoTalk open chat), vault, channel check. The new interval start, seen items and the repaired channel list are carried into the next run." src="./assets/flow-map.svg" width="100%">
  </picture>
</p>

| # | Stage | What it does |
|--:|---|---|
| 1 | **Collect** | Reads 1,488 channels and the dedicated collectors in parallel (about 2 minutes). Records each channel's outcome as `ok / empty / blocked / dead / error` |
| 2 | **Interval gate** | Stamps every item with its surfaced time and drops whatever is outside the interval |
| 3 | **Topic filter** | Posts from broad outlets pass only if they contain AI/dev vocabulary |
| 4 | **Dedupe** | Within the run, and against the last 14 days of briefs by URL and title |
| 5 | **Read sources** | Fetches and excerpts the source text of the top 60 |
| 6 | **Shortlist** | Channel weight × signal, relevance, freshness and velocity produce a candidate pool of 3× the quota |
| 7 | **Curate & write** | The session (model) reads the candidates, scores them, and writes `[AI]`/`[Dev]` topics |
| 8 | **Verify** | Checks source, time, link, evidence and numbers against the collection record and the source text. Fix or drop, then again (max 3) |
| 9 | **Publish gate** | Compares the ledger with the brief, offline. Any failure means nothing ships |
| 10–13 | **Publish** | web (`briefs.json`) → state (`main`) → Telegram → KakaoTalk relay → Obsidian vault |
| 14 | **Channel check** | Repair → replace → (last resort) disable dead channels. Applies from the next run |

Two-branch publishing: code, config, `state/seen.json` and `state/last_run.json` live on `main` (so the next run sees the latest dedup state and interval start); briefs, collection records, verification ledgers, Obsidian notes, graph layers and `briefs.json` accumulate on `claude/brief-stream`, which Obsidian and the website follow.

---

## Pipeline stages

### 1. Collect

There are three kinds of input.

- **The channel list** — a config file where one line is one channel. 1,488 channels across 807 hosts. Formats vary (RSS/Atom, JSON APIs, Markdown changelogs, dated HTML lists, sitemaps), so a single collector sniffs the response and decides the format. GitHub releases are read through release mirrors, PyPI, npm and raw-file paths because github.com is blocked in the execution environment.
- **Dedicated collectors** — things that do not fit in one line of the list: Hugging Face papers, models and posts, Hacker News (top, breaking, AI search), the Anthropic sitemap, Bluesky and Mastodon search.
- **The X following timeline** — see [X](#x--the-following-timeline) below.

Collection runs in a `ThreadPoolExecutor` with per-host pacing. Collectors never raise — failures are gathered into `failures[]` and the per-channel health record. Each channel's outcome (`ok / empty / blocked / dead / error`) is appended to a health ledger every run, which is what [self-repair](#when-a-channel-dies--self-repair) acts on.

URLs are canonicalized (UTM/tracking parameters stripped, host lowercased, trailing slash normalized). Titles are normalized with NFKD + lowercase + whitespace collapse. Item ID = `sha1(canonical_url)[:40]`.

### 2. Interval gate

Each item gets `surfaced_at` and a `time_basis` (`published` or `first_seen`), and only `start < surfaced_at ≤ now` survives. Rankings, aggregators and date-only lists are judged by "when we first saw it" via the first-seen ledger. On the run where a channel is newly attached or replaced, its list is only registered as a baseline.

### 3. Topic filter

Posts from broad channels such as general news and general tech outlets (115 `general` channels) pass only when they hit the AI/dev lexicon. `core` channels such as lab blogs and release feeds (1,373) are not filtered. For channels without a fixed section (`auto`), the same lexicon decides `[AI]` vs `[Dev]` per post.

### 4. Dedupe

1. **Persistent dedup** — `state/seen.json` holds item IDs + `title_norm` for everything published in the last 14 days. A match on either drops the item.
2. **Within the run** — when the same `id` or `title_norm` appears in several channels, only the highest-weighted one is kept.
3. **Brief history** — candidates are compared with the bodies of the last 14 days of briefs by URL/title overlap (Jaccard ≥ 0.6) and by a semantic content-entity match (company + product + version/event word). A different URL for the same event is still dropped. This comparison is done by the model, not by a regex.

On X, a post reposted by several followed accounts collapses into the single original.

### 5. Read sources

The source text of the top 60 by pre-rank is fetched with `trafilatura` and excerpted. Per-item try/except — on failure `body_excerpt=""` and scoring continues. Channels whose upstream summary is more accurate than DOM extraction (paper abstracts, model cards) are bypassed. Sixty leaves headroom so that replacement candidates still have body context when verification later knocks a topic out.

### 6. Shortlist

Deterministic rules build a pool of **3× the quota**: morning AI 18 / Dev 12, other slots AI 12 / Dev 9.

- **Section** — the section set by the channel list; `auto` channels are judged per post by the lexicon.
- **Primary-source protection** — one AI primary-source candidate, one Dev primary-source candidate, and one major/minor release are marked must-keep so that higher-scoring aggregators cannot push them out.
- **X amplification** — one post reposted by three or more followed accounts is forced into the pool. A repost is evidence that something spread, not that it is true, so the post still has to pass the [author-grade rules](#x--the-following-timeline) to become a topic.
- **Structural caps** — aggregator/radar channels, YouTube/Bluesky/podcasts, trending feeds, and repeats of one channel (≤ 6) are capped in code before any writing happens.

### 7. Curate & write

The session reads `profile.md` (the curation profile), assigns each candidate a [six-axis score](#scoring-formula), and applies the semantic rules top-down to pick the final set within the quota.

- Hard cutoffs: Mute, outside the interval, 14-day duplicates
- A report (media) item yields to the primary source of the same event when that is in the pool ("context only")
- `[Dev]` is for non-AI developer primary sources — language/runtime releases, devtools and frameworks, infra and backend, hardware, big-tech policy and security incidents that directly affect developers, semiconductors. AI model and research announcements belong to `[AI]`
- Patch releases and pre-releases are not standalone topics unless they are security fixes or breaking changes
- A trending item created more than 7 days ago cannot take a slot while a fresher primary source remains
- For items that came from rankings or aggregators, the URL slug and opening paragraphs are re-checked for the original publication time. A gap of 30+ days is written as "resurfacing"; anything over a year old is dropped

Topics are written as a Telegram card plus web detail: a `## [AI]` or `## [Dev]` heading, three or four `▸ label: one sentence` bullets, three or four paragraphs of web-only commentary below `<!-- DETAIL -->`, and a single source line.

### 8–9. Verify · publish gate

Described separately in [What keeps it from being wrong](#what-keeps-it-from-being-wrong).

### 10–13. Publish

1. **Web** — the brief, collection records, verification ledger and a rebuilt `briefs.json` are fast-forward pushed as one commit on top of the `claude/brief-stream` tip. The website reads that file, so this is the moment the brief appears on [taewoopark.com/trendchaser](https://taewoopark.com/trendchaser). If a concurrent push moves the tip: re-fetch and retry (up to 3 times).
2. **State** — selected items go into `state/seen.json`, and this run's collection start time goes into `state/last_run.json`, both pushed to `main`. That time becomes the next brief's interval start. If the web publish failed, this step is skipped — an unpublished brief must not become the start of the next interval.
3. **Telegram** — one message per `<!-- TG-SPLIT -->` marker. A topic card keeps only the bullets and replaces the source line with two links: `자세히` (web deep-link) and `원문` (the collected source URL). The `<!-- DETAIL -->` commentary and diagnostics footer stay on the web. The KakaoTalk open chat is downstream of Telegram.
4. **Vault** — after Telegram is out, Obsidian notes, typed relations and graph clusters are rebuilt and pushed to `claude/brief-stream`. The vault work was moved to the back so it never delays delivery. A final check confirms that the brief and the Obsidian export actually landed on the remote branch, and alerts over Telegram if not.

### 14. Channel check

Runs after the brief is fully out. See [When a channel dies — self-repair](#when-a-channel-dies--self-repair).

---

## What keeps it from being wrong

Sentences written by the model are not shipped as-is. A brief has to pass two gates.

**Verification (`verify_brief`)** — every topic is actually checked, and the results are written to a per-run verification ledger.

| Check | How |
|---|---|
| Source | Is the cited URL **an item collected in this run**? A URL that was not collected cannot be used |
| Time | The time in the source line is **overwritten by the tool** with the surfaced time from the collection record. Is that time inside the interval? |
| Link | The URL is actually opened and the response checked (dead links are out) |
| Evidence | Was the source text, or the collected excerpt, actually read? |
| Numbers | Does every number in the bullets and commentary appear in the source? Notation differences such as `15억` ↔ `1.5 billion` are compared by value |

Before the code comparison, the model reads the source first. Load-bearing claims — affiliations and authors, acronym expansions, numbers, model/repo identifiers, direct quotes — are compared with the source URL; a claim that fails is removed or softened. If a core fact falls apart, the topic is dropped and a replacement is promoted from the candidate pool.

**Publish gate (`postcheck`)** — compares the ledger and the brief with no network. It does not infer age from prose. A single failure means nothing is published.

| Exit code | Meaning |
|---:|---|
| 0 | pass |
| 2 | item outside the interval |
| 3 | format violation (source line, bullets) |
| 4 | no verification ledger, or the brief changed after verification |
| 5 | fewer than 3 topics |
| 6 | cites a URL that was not collected |
| 7 | source-line time differs from the collection record |
| 8 | dead link, or no evidence was read |
| 9 | a number that is not in the source |
| 10 | a section other than `[AI]` / `[Dev]` |

The session fixes or drops the failing topic and verifies again (up to 3 rounds). If something still fails after that, only that topic is excluded and the reason is recorded in the footer.

---

## Source catalog

The 2026-12 revision changed what a "source" is. Each source used to have its own collection code and config entry (184 effective channels as of 2026-07); now **one line in the channel list is the config**. The collection surface is 1,488 channels + dedicated collectors + the X following timeline of 164 accounts.

### Channel list

**1,488 channels** (1,489 registered · 1 off) · 807 hosts.

| Group | Channels | Role | Default section | Weight | Examples |
|---|---:|---|---|---:|---|
| AI labs & models | 241 | origin | ai | 1.5 | lab newsrooms and engineering blogs, model changelogs and release notes, status pages |
| Developer tools, agents, releases | 454 | origin | dev | 1.2 | editor and coding-agent changelogs, SDK and framework releases, platform blogs |
| Dev core (languages, runtimes, cloud, DBs) | 138 | origin | dev | 1.1 | Rust, Go, TypeScript, Python, Node, React, Next.js, cloud and databases |
| Security | 40 | report | dev | 1.0 | security press, CISA KEV, vendor security blogs |
| Media | 79 | report | auto | 1.0 | AI and developer sections of tech outlets |
| Chinese media | 19 | report | ai | 1.0 | Chinese tech outlets and China-AI newsletters |
| Newsletters & curators | 79 | report | auto | 1.1 | language- and field-specific weeklies, AI newsletters |
| Expert blogs | 66 | report | auto | 1.2 | personal blogs of researchers and engineers |
| Evals, policy, safety | 45 | report | ai | 1.2 | evaluation orgs, benchmark changelogs, policy institutes, alignment forums |
| Research | 22 | radar | ai | 1.0 | arXiv category feeds, paper curation, lab blogs |
| Radar (community, trending, catalogs) | 34 | radar | auto | 1.0 | GitHub trending, HN front page, Lobsters, HF trending |
| Korea | 120 | report | auto | 1.0 | Korean tech outlets, company engineering blogs, communities |
| Robotics | 10 | origin | ai | 1.1 | robotics company newsrooms, robotics press |
| YouTube | 83 | report | auto | 0.9 | lab, platform and conference channels |
| Bluesky | 46 | report | auto | 0.8 | researcher, reporter and outlet accounts |
| Podcasts | 12 | report | auto | 0.7 | AI and developer podcasts |

| Path kind | Channels |
|---|---:|
| Web feeds & pages | 932 |
| PyPI release feeds | 131 |
| GitHub releases | 109 |
| Hugging Face API | 100 |
| YouTube channels | 83 |
| npm registry | 63 |
| Bluesky accounts | 46 |
| Status pages | 15 |
| Open VSX | 8 |
| Go module proxy | 1 |

Sections: AI 337 · Dev 648 · decided per post (auto) 503 — scope: core 1,373 · general 115 — 40 channels that publish rarely.

How to read the tables:

- **Role** — *origin*: news issued by the party itself (lab blogs, release notes). *report*: media, newsletters, experts. *radar*: rankings, aggregators, catalogs — judged by first-collected time and never used as sole evidence.
- **Default section** — `auto` decides AI/Dev per post.
- **Weight** — set by the group. YouTube, Bluesky and podcasts together get at most one topic per slot.
- **Scope** — `general` channels (general news, etc.) only pass posts with AI/dev vocabulary.

The per-channel URL list lives in the private implementation repo. This report publishes groups and counts only.

### Dedicated collectors

| ID | Weight | Role |
|---|---:|---|
| `hf_papers` | 1.7 | Hugging Face Daily Papers — paper curation; judged by first-collected time |
| `anthropic_news` | 1.6 | the anthropic.com/news sitemap |
| `hf_models_new` | 1.5 | new models from major lab orgs (foundation-lab whitelist) |
| `hn_breaking` | 1.4 | Hacker News by-date firehose — early momentum |
| `hn_ai_filter` | 1.3 | Hacker News AI/dev keyword search |
| `hn_top` | 1.2 | Hacker News by cumulative points |
| `hf_posts` | 1.2 | Hugging Face community posts |
| `bluesky_keyword_ai` | 1.1 | Bluesky AI keyword search |
| `hf_models_trending` | 0.9 | Hugging Face trending models — freshness controlled by model creation date |
| `mastodon_hashtag_*` | 0.7–0.9 | Mastodon hashtags (two instances) |
| `x_my_following` | 1.5 | the X following timeline — below |

`hn_top` reads cumulative points (already hot); `hn_breaking` reads early momentum (about to be hot). The two are orthogonal on the time axis. With five per-account X fallback paths, that makes 17 dedicated collectors.

### X — the following timeline

X is separate from the channel list. A dedicated X account's **following timeline** (currently 164 accounts) is read back to the previous brief's time by a separate self-hosted relay. Before, the follow list was fanned out and queried account by account, with a warmer keeping that cache hot. Now a single timeline stream is read.

- **The follow list is the collection target.** Rotating channels means changing who is followed — no code change.
- **Reposts are attributed to the original.** A post reposted by several followed accounts collapses into the one original, and who spread it is kept as an amplification signal. Threads are merged into one item.
- **Author grade decides whether a post can be a source.** Every account has a grade — official accounts 76 · principals 15 · reporters 13 · other voices (researchers, commentators) 60.
  - A post by an official account or a principal about **their own organization or product** is a primary source. An announcement made only on X is a legitimate topic. Bullets contain only facts stated in the post.
  - Claims, hearsay and rumors from reporters and commentators become a topic only when the same run's pool has cross evidence (a primary source, or two independent sources), and then the cited source is the primary one.
  - When a post points to a blog, paper or repo, that is the source. The X post is only mentioned in the body as "@handle announced on X".
- **Coverage is recorded as a number.** `x_coverage=61/164 · newest=… · path=timeline` in the brief footer is the number of accounts with a new post in this run, the newest post time, and which path the relay answered with.
- **Failures are not hidden.** If the timeline read fails, a partial result comes through the per-account fallback paths, and the brief carries a line — `⚠ 이번 회차에 받지 못한 경로: X 팔로잉 (일부만 — 타임라인 실패)` ("paths not received this run: X following, partial — timeline failed") — which also goes out over Telegram.

The official X API is not used. The relay returns raw text only, and tokens, the account inventory and the follow-list contents are not published.

---

## When a channel dies — self-repair

Channels die. URLs move, feeds disappear, login walls go up. Nobody can watch 1,488 of them, so the scheduled session checks channels **after the brief has gone out to the web and Telegram** — whatever happens during the check cannot affect a brief that has already shipped.

1. **Triage.** Every run appends each channel's outcome to the health ledger. Only channels past a consecutive-failure threshold are touched: `dead` ×3 · `error` ×4 · `empty` ×6 · `blocked` ×6. One or two failures are ignored.
2. **Repair within the same site** (code). URL variants → the feed the page advertises → list paths in the sitemap or page (`/news`, `/blog`, `/changelog` …) → registry alternatives. Only unambiguous results are applied automatically.
3. **Replace with an equivalent channel** (session). Find another official path from the same publisher, confirm it is actually readable from the execution environment, then switch. Third-party summaries and mirrors are not used.
4. **Disable** (last resort). Only when it has been dead for more than 7 days and no alternative exists.

Every change is logged with its reason, committed to `main`, and takes effect from the next run. At most three channels are changed per session. A replaced channel is re-baselined, so old posts do not surface as news.

**Dedicated collectors are reported, not repaired.** X, Hacker News, Hugging Face, Bluesky search and Mastodon are code, not a line in the list, and X is tied to an account session the scheduled session cannot change. When such a path fails it is recorded in the health ledger in that same run, and a `⚠ 이번 회차에 받지 못한 경로: …` line is attached under the brief's collection line.

---

## Scoring formula

Computed by the session per item during curation. The core score is a **six-axis composite**:

```
total = 0.25·signal       (channel weight × normalized source score)
      + 0.25·affinity     (semantic match to profile.md)
      + 0.20·recency      (step function on surfaced time)
      + 0.20·novelty      (primary emission vs trending piggyback)
      + 0.05·velocity     (normalized HN/HF velocity)
      + 0.05·freshness    (14-day brief-overlap penalty)
```

**Recency** — based on `surfaced_at`, not `published_at`. For rankings and aggregators, `published_at` is the site's resubmission time or the original publication date, neither of which is evidence of freshness.

```
hours since surfaced   score
        ≤ 1              100
        ≤ 3               90
        ≤ 6               75
        ≤ 12              60
        longer intervals  45
```

Trending artifacts (trending models and repos) are measured by **artifact creation date**, not by when we saw them: ≤24h 100 / ≤3d 75 / ≤7d 55 / ≤14d 35 / ≤30d 20 / >30d 10. An old repo does not look new just because it trended today.

**Novelty** — "is this really the first emission of the signal?"

```
source class                              score
primary emission (role = origin; lab,      100
  tool, runtime and robotics channels,
  sitemap, new lab models, X official /
  principal posts about their own work)
curators and experts, top of aggregators    65
trending (an artifact resurfacing)          by creation date
  ≤7 days                                   80
  ≤30 days                                  50
  ≤90 days                                  25
  >90 days                                   0
everything else                             60
```

**Source tiers** — derived from a channel's role and group.

| Tier | Members | Treatment |
|---|---|---|
| S | origin channels (AI labs & models, developer tools, dev core, robotics), X official/principal posts about their own work | primary source; stands on its own |
| S+ | expert blogs, newsletters, X reporters and commentators | synthesized curator signal |
| A | paper curation, trending models, HN top, research, evals & policy | adoption signal |
| B | media, Chinese media | context only — the primary source is used when there is one |
| C | Korea | domain match required |
| D | YouTube, Bluesky, podcasts | at most one per slot |
| radar | community, trending, catalogs | never sole evidence |

**Cross-source boost** — all items of the run are clustered by entity (company × product/model × version or event word). If the same entity appears independently in Tier S/S+/A channels twice, +25; three times or more, +50. It is a promotion signal, not a bypass: the interval, original-URL integrity and the verification gates still apply.

**Rumor penalty** — a title starting with `Sources:`, `Reportedly` and the like multiplies the total by 0.7.

**Hard cutoffs** (excluded regardless of score): `profile.md` `Mute` match · outside the interval · same URL/title/entity in the last 14 days of briefs · release noise (standalone patch or pre-release) · resolved one-off outages · the topic-relevance gate (general politics, non-IT industries on their own, lifestyle; events with direct impact on the developer ecosystem such as big-tech regulation, AI policy or chip export controls pass).

**Selection thresholds** — AI below 60 and Dev below 50 are dropped by default. Only when the whole slot would have fewer than 3 topics are they relaxed, in order: AI 55 → 50 → 45, Dev 40 → external search for primary sources inside the interval → primary sources from the 24 hours just before the interval, only as many as are missing (count and age are enforced by the publish gate). If 3 still cannot be reached, a shorter brief ships and the reason is recorded in diagnostics.

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Runtime | **Python 3.11+**, `from __future__ import annotations` atop every module | type hints + dataclasses |
| Orchestrator | **Cloud scheduled sessions (Claude Code)** | four times a day, runs the routine prompt end to end on a fresh repo clone. Execution moved to GitHub Actions + Codex auth in 2026-07 and has since moved back to scheduled sessions |
| Concurrency | **`concurrent.futures.ThreadPoolExecutor`** (collect 24, enrich 8) + per-host pacing | I/O-bound — threads are enough; avoids asyncio overhead |
| Channel collection | one format-sniffing collector + **`feedparser` ≥ 6.0.10** | RSS/Atom, JSON, Markdown changelogs, HTML lists and sitemaps through one path |
| HTML extraction | **`trafilatura` ≥ 1.12** + `BeautifulSoup4` + `lxml` | best-in-class article body extraction in OSS |
| HTTP | **`requests` ≥ 2.31** + 20s default timeout | per-call timeouts, structured error handling |
| Time | **`python-dateutil` ≥ 2.8** | robust ISO-8601 + RFC-822 parsing |
| Config | **`pyyaml` ≥ 6.0** — channel list, dedicated collectors, X grade roster, lexicon, `profile.md` | human-editable, push-to-deploy |
| X | self-hosted relay (serverless) → following timeline | raw text only, no official API. Tokens never leave the relay |
| Brief authoring | the scheduled session's model — scoring + selection + prose | LLM owns curation judgment; deterministic Python wraps it |
| Verification | `verify_brief` (network comparison) + `postcheck` (offline gate) | code stands between model output and publishing |
| Delivery | **Telegram Bot API** (HTML mode, sendMessage) · optional **Notion API** archive | Telegram = push, Notion = best-effort archive — both free |
| Storage | Two-branch git: config, `state/seen.json`, `state/last_run.json` on `main`; `briefs/`, collection records, verification ledgers, Obsidian notes, graph, `briefs.json` on `claude/brief-stream` | race-safe state plus a web/Obsidian-followable archive |
| Graph layer | deterministic Obsidian export + relation/cluster builders (`networkx`) | rebuilds graph notes from brief artifacts without embeddings or paid vector DBs |
| KakaoTalk relay | forwards Telegram messages into the open chat | no official API for KakaoTalk open-chat push |

No vector DB. No external scoring service. No paid APIs. Deliberately small.

---

## Failure modes & resilience

| Failure | Behavior |
|---|---|
| Channel 5xx / timeout | the collector returns `[]` + a warning and the health ledger records `error`. Other channels continue. |
| A channel dead for days | past the consecutive-failure threshold it is self-repaired after publishing — repair within the site → replace with an equivalent → (last resort) disable. |
| The previous run failed entirely | the interval start was not moved, so the next run's interval is that much longer (capped at 36 hours). What happened in between is not lost. |
| Web publish (push) fails | three retries, then a Telegram alert. The interval start does not move, so the next run sees the same interval again. |
| An old post reappears on a ranking site | if it is already in the first-seen ledger it is outside the interval. Even when seen for the first time, the original publication time is re-checked and it is written as "resurfacing" or dropped. |
| An old post's modification time is updated | a modification time is not a surfaced time. Judged by first-collected time. |
| Hallucinated-claim risk | the model checks against the source → `verify_brief` compares source, time, link, evidence and numbers in code → `postcheck` blocks publishing. |
| Dead link | links are actually opened. If dead, swap to another collected URL or drop the topic. |
| A number that is not in the source | exit 9. Fix or remove the number. |
| A quiet interval (fewer than 3 topics) | relax scores → external supplement → backfill from the preceding 24 hours, in that order. Failing that, ship a short brief and record `floor_unmet`. |
| X timeline read fails | a partial result comes through the per-account fallback paths, and the brief carries a "paths not received" line. `x_coverage` records the actual coverage. |
| X relay auth expires | a path the scheduled session cannot fix — reported as not received, and the brief ships from the other channels. |
| Telegram chunk send error | per-message try/except + one retry with backoff. A failed message does not block the next. |
| Notion API 5xx | logged and skipped. Telegram still ships. Notion archive is best-effort. |
| Concurrent push race | `state/*` rebases onto `main` and retries. `claude/brief-stream` is fast-forward pushed from a temp index on top of the remote tip, retrying on concurrent updates. |
| Silent branch publish failure | the remote branch is checked for the brief and the Obsidian export. Telegram alert if missing. |
| Body extraction fails for one URL | per-item try/except, `body_excerpt=""`, scoring continues. |
| Missing env vars (TELEGRAM_*) | delivery logs a warning and exits 0 (does not kill the run). |

---

## Output format

Brief markdown structure (`briefs/$DATE-$SLOT.md`):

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

The numbers above are illustrative.

- **There is one source-line format**: `(출처: {source_id} — {collected URL} — YYYY-MM-DD HH:MM KST, 약 N시간 전)`. The URL is exactly the one collected in this run; the time is written by a tool from the collection record. A topic that came from a ranking or aggregator says in its body what that time refers to ("circulating in the community right now").
- The **paths-not-received** line appears only when a dedicated collector failed, and it goes out over Telegram too.
- Telegram receives one message per `<!-- TG-SPLIT -->` segment: N topics means title + N topics + the collection line = N+2 messages. The `<!-- DETAIL -->` section, the diagnostics footer and the `TC-SCORES` comment are stripped from Telegram and remain only in the brief file and the web archive.

---

## Telemetry & validation

| Record | Content |
|---|---|
| Run artifacts | raw collection, dedup, body excerpts, shortlist and the verification ledger are kept on `claude/brief-stream` for every run |
| Interval basis | footer `since_basis=last_run / capped / fallback` — where the interval start came from |
| Channel health | footer `health={ok= empty= blocked= dead= error=}` plus the per-run health ledger |
| X coverage | footer `x_coverage=accounts with a new post/accounts followed · newest · path` |
| Verification record | footer `hallu_fetched=N, hallu_fetch_failed=M`; dropped topics as `postcheck_dropped=N(reason)` |
| Publish gate | nothing ships unless it prints `postcheck OK: N topics, M inside the interval` |
| Publish check | confirms the canonical brief + Obsidian export exist on the remote `claude/brief-stream` |
| Website bridge | the publish step regenerates `briefs.json` for `taewoopark.com/trendchaser` |
| Channel change log | every repair, replacement and disable is one line with its reason |

The implementation repo's offline self-tests (28 modules covering interval judgment, channel sniffing, the verification gates, self-repair, X collection, delivery formatting and more) and the relay's unit tests run on every change. The 2026-12-13 revision landed on `main` with all of them passing.

---

## Design principles

- **Only what newly surfaced.** The yardstick is "since the last brief", not "the last 24 hours". A good post that was already visible last time is not news.
- **News-brief tone, not LinkedIn tone.** Compact topic cards plus grounded detail. No bullet salad, no "thought leadership", no "groundbreaking" filler adjectives.
- **The model writes; code checks.** Sources, times, links and numbers are guaranteed by comparison with the collection record, not by the model's attentiveness. Times are never written by hand.
- **Primary sources first.** For the same event, the party's own announcement is the source. Reports, rankings and reposts are signals of discovery and spread, not evidence of fact.
- **Cumulative dedup.** A 14-day rolling window over every brief that shipped. Same event, different URL — still once.
- **Source URL integrity.** Only URLs the collector actually gathered. No synthesized, shortened, or search-result substitutes. Failed verification means the topic is dropped.
- **Failure isolation and visibility.** One channel failing does not drag down another. Paths that could not be read are written into the brief, not hidden.
- **It repairs itself.** A dead channel is repaired or replaced before the next run. No human watches 1,488 channels.
- **Push to deploy.** Edit `profile.md`, the channel list or the lexicon, push to `main`, and the next slot picks it up. No restart, no redeploy.

---

## Project status

Live. Scheduled sessions run at 10:00 / 14:00 / 18:00 / 22:00 KST daily and deliver to the KakaoTalk open chat above and to the [web archive](https://taewoopark.com/trendchaser).

The 2026-12-13 revision (interval model, the two `[AI]`/`[Dev]` sections, 1,488 channels, verification gates, channel self-repair, the X following timeline) applies from the 10:00 slot on December 13. The X timeline path was checked against live responses, including paging to the next page, right after deployment; its stability across regular runs is being watched for a few more days, and the per-account fallback paths stay in place meanwhile.

---

## Releases

User-facing change logs for every revision that affects what shows up in the brief:

| Date | Note | Headline |
|---|---|---|
| 2026-12-13 | [`releases/2026-12-13.md`](./releases/2026-12-13.md) · [한국어](./releases/2026-12-13.ko.md) | The interval model — only what surfaced since the last brief. Two sections (`[AI]`/`[Dev]`), 184 → 1,488 channels, verification gates, channel self-repair, the X following timeline of 164 accounts |
| 2026-07-07 | [`releases/2026-07-07.md`](./releases/2026-07-07.md) · [한국어](./releases/2026-07-07.ko.md) | PRISMA-Codex migration - GitHub Actions + Codex auth, 184 effective enabled channels, academic/source expansion, cross-source confirmation, and stricter scheduled-slot guards |
| 2026-06-12 | [`releases/2026-06-12.md`](./releases/2026-06-12.md) · [한국어](./releases/2026-06-12.ko.md) | Current PRISMA loop documented - 67 enabled channels, X follow-list fan-out, topic-card briefs, hallucination verification, GraphRAG export, and ff-only `brief-stream` publishing |
| 2026-05-11 | [`releases/2026-05-11.md`](./releases/2026-05-11.md) · [한국어](./releases/2026-05-11.ko.md) | Freshness gates land — old articles stop being tagged as "just published," dead Meta/Mistral RSS replaced with live release atoms, X channels start flowing again |
| 2026-05-04 | [`releases/2026-05-04.md`](./releases/2026-05-04.md) · [한국어](./releases/2026-05-04.ko.md) | Release-firehose expansion + novelty axis — first-party signal pushed to the top of the brief |

---

## Author

Built by **Taewoo Park** — physics + math @ KAIST, research intern at the KAIST Ultrafast Spin Dynamics Lab. Aligning physics, code, and culture toward a civilization-scale solution.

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

Other things I'm building:
[NODEPROMPT](https://github.com/TaewoooPark/NODEPROMPT) &nbsp;·&nbsp; [PAIDEIA](https://github.com/TaewoooPark/PAIDEIA) &nbsp;·&nbsp; [PAIDEIA-codex](https://github.com/TaewoooPark/PAIDEIA-codex) &nbsp;·&nbsp; [taewoopark.com](https://github.com/TaewoooPark/taewoopark.com)

---

<p align="center">
  <sub>Trendchaser — disperse, gate by interval, converge.</sub>
</p>
