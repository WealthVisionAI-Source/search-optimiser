# Search Results Scoring Rubric

**Reviewer:** Jon (Nemotron 3 Super 120B)
**Mode:** Blind scoring — score each result set without knowing which query produced it

## Scoring Dimensions (0-10)

### Relevance
Do results answer the actual question?

| Score | Criteria |
|-------|----------|
| 9-10 | Results directly answer the query intent; top 3 results are all on-topic |
| 7-8 | Most results relevant; 1-2 tangential results in top 10 |
| 5-6 | Mixed relevance; half the results address the query |
| 3-4 | Mostly off-topic; query intent misunderstood |
| 1-2 | Irrelevant; results about something else entirely |

**Ask:** If someone searched this, would they find what they wanted?

---

### Freshness
Are results recent enough for the task type?

| Score | Criteria |
|-------|----------|
| 9-10 | All results within expected timeframe (e.g., 24h for news, 1y for tech) |
| 7-8 | Most results fresh; 1-2 older but still valid |
| 5-6 | Mixed ages; some outdated for task type |
| 3-4 | Mostly stale; misses recent developments |
| 1-2 | Results are years old; clearly outdated |

**Task-type expectations:**
- News/current events: ≤24-48 hours
- Technical docs: ≤1-2 years
- Research papers: ≤3 years (unless seminal)
- Evergreen how-to: ≤2 years acceptable

---

### Source Quality
Are sources authoritative vs low-quality?

| Score | Criteria |
|-------|----------|
| 9-10 | All sources highly authoritative (BBC, Reuters, official docs, .gov, .edu, peer-reviewed) |
| 7-8 | Mostly authoritative; 1-2 mid-tier sources |
| 5-6 | Mixed; some reputable, some content farms |
| 3-4 | Mostly low-quality (SEO farms, AI listicles, clickbait) |
| 1-2 | All sources unreliable or spammy |

**Authoritative indicators:**
- Established news orgs (BBC, Reuters, AP, Guardian)
- Official documentation (.gov, .edu, project docs)
- Peer-reviewed journals (PubMed, arXiv, Nature)
- Recognized industry leaders (Bloomberg, FT for finance)

**Low-quality indicators:**
- Content farms (demand for traffic, thin content)
- AI-generated listicles without citations
- Clickbait headlines, ad-heavy pages
- Unknown domains with no editorial standards

---

### Specificity
Do results give specific answers, or vague overviews?

| Score | Criteria |
|-------|----------|
| 9-10 | Results provide precise, actionable answers; exact data points |
| 7-8 | Mostly specific; some general context but answers the question |
| 5-6 | Mixed; half specific, half vague overviews |
| 3-4 | Mostly high-level; lacks concrete details |
| 1-2 | Completely generic; no specific information |

**Ask:** Could someone act on this information, or is it just background noise?

---

## Scoring Process

1. **Fetch both result sets** — Run query_a and query_b, capture full results
2. **Score blindly** — Do not label which query produced which results
3. **Record scores** — Document all 4 dimensions for each set
4. **Calculate delta** — Compare total scores (sum of 4 dimensions)
5. **Recommend if delta ≥ 0.5** — Winning pattern goes to strategy guide

## Score Sheet Template

```
Task ID: sq_XXX
Category: <category>

Result Set A:
- Relevance: __/10
- Freshness: __/10
- Source Quality: __/10
- Specificity: __/10
- Total: __/40

Result Set B:
- Relevance: __/10
- Freshness: __/10
- Source Quality: __/10
- Specificity: __/10
- Total: __/40

Delta: B - A = __
Recommendation: [ ] Adopt B pattern  [ ] Keep A (delta < 0.5)
```
