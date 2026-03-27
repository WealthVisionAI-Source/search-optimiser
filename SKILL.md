---
name: search-optimiser
description: "Benchmark web search strategies to find which query patterns get the best results. Use when: agent wants to improve search quality, compare query formulations, or build a reference guide for search patterns. Scores results on relevance, freshness, and source quality."
homepage: https://github.com/WealthVisionAI-Source/search-optimiser
metadata: { "openclaw": { "emoji": "🔍" } }
---

# Search Optimiser Skill

## When to Use

Use this skill when:
- You want to improve web search quality for a specific task type
- You need to compare different query formulations
- You're building a reference guide for effective search patterns
- Search results are consistently poor or irrelevant

## How It Works

The skill runs a benchmark-driven experiment loop:

1. **Propose query variants** — Pick a task from `benchmark/query_tasks.json` with two query formulations (A = basic, B = optimised)
2. **Run real searches** — Execute both queries using the `web_search` tool
3. **Score results** — Jon (Nemotron) scores both result sets blind on 4 dimensions
4. **Recommend best** — If delta ≥ +0.5, the winning pattern is added to `strategy_guide.md`
5. **Log outcome** — Results are recorded in `runner/experiment_log.md`

## Scoring Dimensions

Each result set is scored 0-10 on:

| Dimension | What It Measures |
|-----------|------------------|
| `relevance` | Do results answer the actual question? |
| `freshness` | Are results recent enough for the task type? |
| `source_quality` | Are sources authoritative (BBC, Reuters, official docs) vs low-quality (SEO farms, AI listicles)? |
| `specificity` | Do results give specific answers, or vague overviews? |

## Recommendation Threshold

A query pattern is recommended only if the **total score delta ≥ +0.5** compared to the baseline. This prevents overfitting to marginal improvements.

## Output Storage

- **Winning patterns** → `strategy_guide.md` (organized by category)
- **Experiment logs** → `runner/experiment_log.md` (timestamped results with scores)
- **Benchmark tasks** → `benchmark/query_tasks.json` (10 canonical search scenarios)

## Files

```
skills/search-optimiser/
├── SKILL.md                 # This file — skill entry point
├── strategy_guide.md        # Curated query patterns by category
├── benchmark/
│   ├── query_tasks.json     # 10 benchmark search tasks
│   └── scorer.md            # Jon's blind scoring rubric
└── runner/
    ├── run_experiment.md    # Experiment execution instructions
    └── experiment_log.md    # Logged results from each run
```
