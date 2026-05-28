# Job Hunter

A Claude Code agent that scores IT/AI job offers against your professional profile.

## Why I built this

I'm pivoting into AI engineering after four years as a mechanical engineer. 
Hunting for my first AI role in early 2026, I quickly noticed two things: 
most "AI" offers weren't actually about building with LLMs, and I was burning 
hours every week reading job posts just to figure that out. So I built an 
agent to do the reading for me — using the same paradigm I'd use at work: 
Claude Code as the runtime, markdown skills defining behavior, structured 
YAML outputs for downstream filtering. Two evenings of work, and now the 
agent filters my own job hunt while doubling as a portfolio piece for the 
roles I'm applying to.

## What it does

- Fetches a job posting from a URL and extracts structured data: role, tech stack, location, employment form, seniority, and salary.
- Scores each offer from 0 to 100 against your profile using a fixed rubric, then labels it APPLY, MAYBE, or SKIP.
- Writes every evaluation to a versioned markdown file with the score breakdown, match analysis, red flags, skill gaps, and pre-application prep.

## How it works

Claude Code is the runtime: it reads instructions, calls tools, and writes files. `PROFILE.md` acts as the agent's constitution — a single source of truth describing who you are, what you are looking for, and your hard constraints. Skills are plain markdown files in `skills/` that define repeatable behaviors, such as how to evaluate a single offer or how to batch-process a list of URLs. Every run produces a markdown file with a YAML frontmatter, so results are diffable, greppable, and version-controlled.

```
job-hunter/
├── CLAUDE.md
├── PROFILE.md (gitignored)
├── PROFILE.example.md
├── skills/
│   ├── evaluate-offer.md
│   └── batch-evaluate.md
├── offers/ (gitignored)
│   └── example-offer.md
└── reports/ (gitignored)
```

## Scoring model

Each offer is scored across four categories that sum to 100:

- **HARD criteria (40 pts)** — location, employment form, seniority, working language, and salary fit. A fail on location or seniority (senior) caps the entire score at 40.
- **Tech match (30 pts)** — proportional to the share of must-have technologies you already know.
- **TARGET match (15 pts)** — how closely the role matches your stated target roles.
- **Quality signals (15 pts)** — a baseline adjusted up for positive signals (disclosed salary, small team, AI-first culture, named tools) and down for red flags (no salary, buzzwords, junior title with senior requirements).

**Structural mismatch override:** if an offer requires substantial commercial experience you do not have (for example "5+ years"), the score is capped at 25 and the offer is marked as a structural mismatch, regardless of the other categories.

**Decision thresholds:**

| Score | Decision |
|-------|----------|
| ≥ 70  | APPLY    |
| 40–69 | MAYBE    |
| < 40  | SKIP     |

## Sample output

A trimmed evaluation from `offers/example-offer.md`. Outputs are written in the language configured in your profile (Polish in this example).

```yaml
---
score: 78
decision: APPLY
hard_fail: false
structural_mismatch: false
stale: false
company: Qwentil Labs
role: Junior AI Engineer (Python & LLM)
location: Hybryda — Kraków (2 dni/tydz) + remote
form: B2B / UoP
seniority: Junior
salary: "10 000–14 000 PLN netto/mies (B2B)"
tech_must: [Python, LLM API, prompt engineering, REST API, Git]
tech_nice: [LangChain, RAG, vector databases, Docker, TypeScript]
url: https://example.com/jobs/qwentil-labs-junior-ai-engineer
date_found: 2026-05-15
date_published: 2026-05-10
language: EN (B2+)
---
```

```markdown
## Match analysis

Solidny match techniczny — Python, LLM API i prompt engineering to rdzeń
profilu i pokrywają wszystkie must-have, a rola „Junior AI Engineer
(Python & LLM)" trafia w target idealnie. Widełki 10–14k netto są podane
jawnie i mieszczą się w sensownym zakresie, a seed-funded zespół ~15 osób
to dobre środowisko do wejścia w branżę. Główny trade-off to lokalizacja:
hybryda z obecnością 2 dni/tydzień w Krakowie jest realnym tarciem dla
kandydata preferującego 100% remote (stąd tylko 8/15 w HARD). Dodatkowo
część obowiązków to utrzymanie wewnętrznych pipeline'ów danych, więc rola
nie jest w 100% „budowaniem z LLM-ami". To klasyczny borderline APPLY —
mocne fundamenty, ale decyzja zależy od tego, czy lokalizacja i profil
obowiązków są do zaakceptowania.
```

## Setup

```bash
git clone https://github.com/[your-username]/job-hunter
cd job-hunter
cp PROFILE.example.md PROFILE.md
# Edit PROFILE.md with your data
claude
```

In Claude Code:

```
Use the evaluate-offer skill on: https://justjoin.it/job-offer/...
```

## What I learned

- **Your weaknesses are your filter.** Most people hide what they don't 
  know. I wrote it down. The agent now skips the offers that would have 
  embarrassed me at the interview.

- **Plain markdown beat any framework.** No LangChain. No graph databases. 
  No vector stores. ~200 lines of markdown, one CLAUDE.md, two skills. 
  That's the whole product.

- **If the output doesn't show its math, it's lying.** Single-number scores 
  are useless. Four-category breakdown turned a black box into something 
  I could debug.

- **The override is more important than the formula.** Score formulas catch 
  the average case. Override rules catch the case you forgot. Mine: 
  "5+ years required → cap at 25, regardless of everything else."


## Tech stack

- Claude Code (Anthropic) as agent runtime
- Markdown-defined skills (no external framework like LangChain)
- web_fetch for offer ingestion
- ~200 lines of markdown define entire agent behavior

## License

MIT - fork it, change it, make it yours.
