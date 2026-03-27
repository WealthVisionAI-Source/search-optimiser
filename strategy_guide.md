# Search Strategy Guide

**Curated query patterns by category** — proven winners from benchmark experiments

---

## News / Current Events

**When freshness matters most**

### Winning Pattern
```
<topic> date_after:YYYY-MM-DD site:bbc.co.uk OR site:reuters.com OR site:theguardian.com
```

### Why It Works
- `date_after` filters for results published after a specific date (use YYYY-MM-DD format)
- Avoid `freshness` parameter — it conflicts with explicit date filters
- `site:` operators target authoritative news organizations
- OR chain allows multiple trusted sources

### Example
```
political scandal date_after:2026-03-23 site:bbc.co.uk OR site:reuters.com
```

---

## Technical Documentation

**API docs, framework guides, library references**

### Winning Pattern
```
<technology> <topic> <current_year> site:<official_docs_domain>
```

### Why It Works
- Adding the year (e.g., `2026`) excludes outdated documentation
- `site:` targets official project documentation (ReadTheDocs, project sites)
- Avoids Stack Overflow duplicates and outdated blog tutorials

### Example
```
Python requests authentication 2026 site:requests.readthedocs.io
```

---

## Product & Price Research

**Consumer electronics, software, comparisons**

### Winning Pattern
```
<product> review price comparison <year> site:techradar.com OR site:pcmag.com OR site:wirecutter.com
```

### Why It Works
- Review sites provide structured comparisons, not just marketing
- Year ensures current pricing and availability
- Multiple trusted review sources via OR chain

### Example
```
laptop review price comparison 2026 site:techradar.com OR site:pcmag.com
```

---

## People & Company Research

**Executives, founders, professional profiles**

### Winning Pattern
```
<person_name> OR <company> "title" site:linkedin.com OR site:crunchbase.com OR site:bloomberg.com
```

### Why It Works
- Professional databases have verified information
- Quoted title terms (e.g., `"chief executive"`, `"founder"`) increase precision
- Avoids news articles and speculative profiles

### Example
```
"Sam Altman" "CEO" site:linkedin.com OR site:crunchbase.com
```

---

## How-To / Tutorials

**Step-by-step technical instructions**

### Winning Pattern
```
"<exact_command>" tutorial <OS> <year> site:digitalocean.com OR site:<project_docs>
```

### Why It Works
- Quotes around commands match exact syntax tutorials
- OS specification (Ubuntu, macOS, Windows) filters irrelevant variants
- Tutorial sites provide structured guides, not forum snippets

### Example
```
"ssh-keygen -t ed25519" tutorial Ubuntu 2026 site:digitalocean.com
```

---

## UK-Specific News

**British politics, local current events**

### Winning Pattern
```
Westminster OR Britain OR UK <topic> date_after:YYYY-MM-DD site:theguardian.com OR site:telegraph.co.uk OR site:bbc.co.uk
```

### Why It Works
- "Westminster" and "Britain" disambiguate from non-UK political contexts
- UK-specific news domains prioritize local coverage
- Date filter ensures current developments

### Example
```
Westminster parliament Britain budget date_after:2026-03-23 site:theguardian.com
```

---

## AI / ML Research Papers

**arXiv preprints, conference papers, academic work**

### Winning Pattern
```
<paper_topic> arXiv <year_range> site:arxiv.org "<key_phrase>"
```

### Why It Works
- `arXiv` term + `site:arxiv.org` ensures preprint repository
- Year range (e.g., `2025..2026`) finds recent work
- Quoted key phrases match technical terminology precisely

### Example
```
transformer architecture arXiv 2025..2026 site:arxiv.org "attention mechanism"
```

---

## Financial Data

**Stock prices, market indices, economic metrics**

### Winning Pattern
```
<index_or_ticker> <exchange> today site:ft.com OR site:bloomberg.com OR site:reuters.com
```

### Why It Works
- Exchange specification (LSE, NYSE, NASDAQ) disambiguates listings
- "today" signals freshness requirement
- Financial news orgs provide real-time data and context

### Example
```
FTSE 100 index LSE today site:ft.com OR site:bloomberg.com
```

---

## Health & Science Facts

**Medical information, scientific research, clinical data**

### Winning Pattern
```
<condition_or_topic> clinical site:nhs.uk OR site:mayoclinic.org OR site:pubmed.ncbi.nlm.nih.gov
```

### Why It Works
- Medical authorities (NHS, Mayo Clinic) provide vetted patient info
- PubMed targets peer-reviewed research
- "clinical" filters consumer health content from medical sources

### Example
```
vitamin D deficiency clinical site:nhs.uk OR site:mayoclinic.org
```

---

## Local Information

**Weather, events, community news**

### Winning Pattern
```
<location> <county> <info_type> site:<official_source> "<local_query>" <month_year>
```

### Why It Works
- County specification disambiguates place names (e.g., Haslemere, Surrey)
- Official sources (Met Office, council sites) provide authoritative local data
- Quoted local queries match event listings precisely

### Example
```
Haslemere Surrey weather forecast site:metoffice.gov.uk "Haslemere events" March 2026
```

---

## General Best Practices

### Operators That Always Help

| Operator | Use Case | Example |
|----------|----------|---------|
| `site:` | Restrict to domain | `site:gov.uk` |
| `"quotes"` | Exact phrase match | `"error 503"` |
| `date_after:` | Freshness filter | `date_after:2026-03-01` |
| `OR` | Multiple sources | `site:bbc.com OR site:reuters.com` |
| `-term` | Exclude terms | `python -snake` |
| `intitle:` | Title match | `intitle:"API reference"` |

### Anti-Patterns (Avoid These)

❌ `freshness` parameter + `date_after` — they conflict
❌ Generic queries without year — stale results
❌ No site operators for technical queries — SEO farms dominate
❌ Single-word queries — too vague to score well

---

## Experiment Log Reference

See `runner/experiment_log.md` for dated results from each benchmark run.
