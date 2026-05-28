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

## Score breakdown

- **HARD criteria: 33/40**
  - Lokalizacja (hybryda Kraków 2 dni/tydz — friction dla profilu preferującego 100% remote): 8/15
  - Forma (B2B / UoP): 5/5
  - Seniority (Junior): 10/10
  - Język (EN B2+ — w zasięgu): 5/5
  - Widełki (10–14k netto, podane jawnie): 5/5
- **Tech match: 23/30**
  - Must-have w całości pokryte: Python ✓✓✓, LLM API ✓✓✓, prompt engineering ✓✓✓, REST API ✓, Git ✓. Bonus za Python.
  - Minus: oferta zakłada FastAPI + async w produkcji (kandydat ma Flask, nie FastAPI), brak formalnego RAG / vector DB.
- **TARGET match: 13/15**
  - Junior AI Engineer (Python & LLM) = dokładny target. Minus 2: część obowiązków to utrzymanie wewnętrznych pipeline'ów danych, co lekko rozmywa czysty AI-engineering.
- **Quality signals: 9/15**
  - Baseline: 7
  - Bonusy (+5): widełki jawne +2, wzmianka o seed fundingu +1, zespół ~15 osób +1, production usage of LLMs +1
  - Red flags (−3): „fast-paced environment" bez konkretu −1, on-call rotation wspomniany dla roli juniorskiej −2

**SUMA: 33 + 23 + 13 + 9 = 78/100 → APPLY (borderline)**

## Match analysis

Solidny match techniczny — Python, LLM API i prompt engineering to rdzeń profilu i pokrywają wszystkie must-have, a rola „Junior AI Engineer (Python & LLM)" trafia w target idealnie. Widełki 10–14k netto są podane jawnie i mieszczą się w sensownym zakresie, a seed-funded zespół ~15 osób to dobre środowisko do wejścia w branżę. Główny trade-off to lokalizacja: hybryda z obecnością 2 dni/tydzień w Krakowie jest realnym tarciem dla kandydata preferującego 100% remote (stąd tylko 8/15 w HARD). Dodatkowo część obowiązków to utrzymanie wewnętrznych pipeline'ów danych, więc rola nie jest w 100% „budowaniem z LLM-ami". To klasyczny borderline APPLY — mocne fundamenty, ale decyzja zależy od tego, czy lokalizacja i profil obowiązków są do zaakceptowania.

## Red flags

- „Fast-paced environment" w opisie bez konkretów, co to oznacza w praktyce.
- On-call rotation wspomniany dla stanowiska juniorskiego — nietypowe i warte dopytania.
- Część zakresu to utrzymanie wewnętrznych pipeline'ów danych (rozmywa AI-engineering focus).
- Hybryda 2 dni/tydz w jednym mieście — policzone już w HARD, ale realna bariera dla remote-first.

## Missing skills

- **RAG / vector databases** (Pinecone / Chroma / Weaviate) — kandydat budował agentów „ręcznie", bez formalnego RAG. Luka: **średnia**.
- **FastAPI + async Python w produkcji** — kandydat ma Flask, nie FastAPI. Luka: **kosmetyczna** (szybkie do nadrobienia).
- **LangChain** — nie używany (budowane bez frameworka). Luka: **kosmetyczna** (nice-to-have).
- **Docker w produkcji** — na poziomie podstaw. Luka: **kosmetyczna**.

## Hypothesis: aplikować czy nie?

APPLY, ale świadomie — to borderline 78, nie pewniak. Tech i target są idealne, widełki sensowne; cała decyzja sprowadza się do lokalizacji: jeśli 2 dojazdy/tydz do Krakowa są akceptowalne (lub da się je wynegocjować na full remote), to mocna oferta. Jeśli kandydat bezwzględnie wymaga 100% remote — to dealbreaker do wyjaśnienia przed włożeniem czasu w proces.

## Pre-apply prep

1. Zapytać wprost w aplikacji, czy hybryda 2 dni/tydz jest negocjowalna na full remote — to rozstrzyga sens całej aplikacji.
2. Przed rozmową techniczną zbudować mini-projekt RAG z vector DB (np. Chroma), żeby pokryć największą lukę (średnią).
3. W CV podlinkować konkretne projekty Python + LLM API (prompt engineering, agenci) jako bezpośredni dowód pokrycia must-have.

<!--
This is an anonymized example output from the evaluate-offer skill.
Real outputs are kept private in the gitignored offers/ directory.
-->
