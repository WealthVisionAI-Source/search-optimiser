# Running a Search Benchmark Experiment

## Prerequisites

- OpenClaw workspace with `search-optimiser` skill installed
- `web_search` tool available (Brave API configured)
- Jon (Nemotron) available for blind scoring

## Step-by-Step Instructions

### 1. Pick a Task

Open `benchmark/query_tasks.json` and select one task by ID:

```bash
# View available tasks
cat /home/node/.openclaw/workspace/skills/search-optimiser/benchmark/query_tasks.json | jq '.[] | {id, category, topic}'
```

Note the task ID, category, query_a, and query_b.

---

### 2. Run Query A

Execute the basic query using the `web_search` tool:

```
web_search(query="<query_a>", count=10)
```

Capture the full result set (titles, URLs, snippets, published dates if available).

Save to a temporary file or variable for scoring.

---

### 3. Run Query B

Execute the optimised query:

```
web_search(query="<query_b>", count=10)
```

Capture the full result set identically to step 2.

---

### 4. Blind Scoring (Jon)

Present both result sets to Jon **without labeling which query produced which**:

```
Score these two search result sets on:
- relevance (0-10)
- freshness (0-10)
- source_quality (0-10)
- specificity (0-10)

Result Set 1:
[list results]

Result Set 2:
[list results]

Task context: <topic>
Category: <category>
```

Jon returns scores for both sets. Record them.

---

### 5. Side-by-Side Comparison

Reveal which query produced which results and create a comparison:

```
┌─────────────────────────────────────────────────────────┐
│ Task: sq_XXX — <topic>                                  │
├─────────────────────────────────────────────────────────┤
│ Query A (basic): <query_a>                              │
│ Query B (opt):   <query_b>                              │
├─────────────────────────────────────────────────────────┤
│ Dimension     │ Set A │ Set B │ Delta                   │
│ Relevance     │   __  │   __  │  __                     │
│ Freshness     │   __  │   __  │  __                     │
│ Source Qual.  │   __  │   __  │  __                     │
│ Specificity   │   __  │   __  │  __                     │
├─────────────────────────────────────────────────────────┤
│ TOTAL         │  __/40│  __/40│  __                     │
└─────────────────────────────────────────────────────────┘

Delta (B - A): __
Threshold: ≥ 0.5 for recommendation
```

---

### 6. Decision

**If delta ≥ +0.5:**
- Add the winning query pattern to `strategy_guide.md` under the appropriate category
- Note the improvement observed

**If delta < +0.5:**
- Do not update the strategy guide
- The basic query is sufficient for this task type

---

### 7. Log the Result

Append to `runner/experiment_log.md`:

```markdown
## [YYYY-MM-DD HH:MM] — Task sq_XXX

**Category:** <category>
**Topic:** <topic>

**Query A:** <query_a>
- Relevance: __ | Freshness: __ | Source: __ | Specificity: __
- Total: __/40

**Query B:** <query_b>
- Relevance: __ | Freshness: __ | Source: __ | Specificity: __
- Total: __/40

**Delta:** __ (B - A)
**Outcome:** [Pattern adopted | No change]
**Notes:** <any observations>
```

---

## Automation Notes

For batch runs:
- Loop through all 10 tasks in `query_tasks.json`
- Score each experiment
- Aggregate results to identify which categories benefit most from optimisation
- Update `strategy_guide.md` with all winning patterns

---

## Example Session

```
Task: sq_001 — Breaking news on major political developments
Category: news

Query A: "political news today"
→ Results: Generic political headlines, mixed sources, some >1 week old

Query B: "political news UK date_after:2026-03-23 site:bbc.co.uk OR site:reuters.com"
→ Results: Today's UK political news from BBC and Reuters only

Scores:
- A: Rel 7, Fresh 5, Src 6, Spec 6 = 24/40
- B: Rel 9, Fresh 10, Src 10, Spec 8 = 37/40
- Delta: +13 (B wins decisively)

Outcome: Add date_after + site operator pattern to strategy_guide.md for news category
```
