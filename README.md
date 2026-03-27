# search-optimiser

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![OpenClaw Compatible](https://img.shields.io/badge/OpenClaw-compatible-blue)
![Version](https://img.shields.io/badge/version-v0.1.0-green)

> Benchmark web search strategies to find which query patterns get the best results. Scores on relevance, freshness, and source quality.

---

## The Problem

Not all search queries are equal. "UK news today" returns evergreen content. "UK news site:bbc.co.uk after:2026-03-26" returns yesterday's headlines. The difference matters — but most agents never measure it.

**search-optimiser finds the query patterns that actually work:**

- Run two query formulations for the same task (basic vs optimised)
- Score both result sets blind on relevance, freshness, source quality, and specificity
- If the delta is ≥ +0.5, the winning pattern gets added to your strategy guide
- Build up a reference library of proven search patterns over time

---

## When to Use

- Search results are consistently poor, stale, or low-quality
- You want to improve recurring search tasks (news, research, data lookup)
- You're building a repeatable search pattern library
- You need to compare query formulations systematically

---

## How It Works

```
Pick a task from benchmark/query_tasks.json
    ↓
Formulate two queries (A = basic, B = optimised)
    ↓
Run both with web_search tool (real results, no simulation)
    ↓
Score both result sets BLIND on 4 dimensions
    ↓
Delta ≥ +0.5? → Add winning pattern to strategy_guide.md
Delta < +0.5? → Log as inconclusive, no recommendation
    ↓
Repeat for next task
```

---

## Scoring Dimensions

| Dimension | What it measures |
|-----------|-----------------|
| `relevance` | Do results answer the actual question? |
| `freshness` | Are results recent enough for the task type? |
| `source_quality` | Authoritative sources (BBC, Reuters, official docs) vs SEO farms? |
| `specificity` | Specific answers vs vague overviews? |

**Recommendation threshold:** Delta ≥ +0.5 (prevents overfitting to marginal improvements).

---

## Usage

```
run search-optimiser on recurring search queries
benchmark my news search patterns
optimise search quality for regional headlines
compare these two search strategies
```

---

## Example Benchmark Tasks

The skill includes 10 canonical search tasks covering:
1. Breaking news (region-specific)
2. AI/tech headlines
3. Market/financial data
4. Weather lookup
5. Company news
6. Political developments
7. Scientific research
8. Local events
9. Historical context
10. Product/price research

---

## Strategy Guide

Winning patterns are accumulated in `strategy_guide.md`, organised by category. Over time this becomes a reference library of search strategies that have been proven to work better than the baseline.

Example patterns that tend to win:
- Using `site:` filters for authoritative sources
- Using `after:` date filters instead of `freshness` parameter (they conflict)
- Including publication type qualifiers (e.g. "official statement", "press release")
- Combining topic + region + date for news queries

---

## File Structure

```
search-optimiser/
├── SKILL.md                  ← OpenClaw entry point
├── README.md                 ← This file
├── strategy_guide.md         ← Curated winning query patterns
├── benchmark/
│   ├── query_tasks.json      ← 10 benchmark search tasks
│   └── scorer.md             ← Blind scoring rubric
└── runner/
    ├── run_experiment.md     ← Experiment execution instructions
    └── experiment_log.md     ← Logged results (gitignored)
```

---

## Safety

**No telemetry.** No external APIs, no registration, no network calls beyond your existing model provider and the `web_search` tool.

**Filesystem access.** Reads `benchmark/query_tasks.json` and writes to `strategy_guide.md` and `runner/experiment_log.md`. No other files are read or written.

---

## Support the Project

☕ [Ko-fi](https://ko-fi.com/fgili) · 💛 [GitHub Sponsors](https://github.com/sponsors/WealthVisionAI-Source)

---

## License

MIT © 2026 — free to use, modify, and redistribute.
