# Skill: Ocena oferty pracy

## Trigger

Olek daje URL oferty z justjoin.it, nofluffjobs.com, pracuj.pl, rocketjobs.pl lub LinkedIn.

## Kroki

### 1. Pobierz ofertę

Użyj web_fetch na URL. Jeśli strona zwróci za mało treści (strony JS-heavy często to robią) — zaznacz to w outputie ("offer content partial / JS-rendered") i pracuj na tym, co dostępne. NIE zgaduj brakujących informacji.

### 2. Wyciągnij structured data

- Tytuł stanowiska
- Firma + krótki opis (jeśli widoczny)
- Lokalizacja (miasto + remote/hybrid/onsite)
- Forma zatrudnienia (B2B / UoP / Mandate)
- Seniority (junior/mid/senior)
- Widełki (jeśli widoczne — podaj walutę i czy brutto/netto)
- Tech stack must-have
- Tech stack nice-to-have
- Język pracy
- Data publikacji jeśli widoczna
- Wymagane lata doświadczenia (jeśli wprost wymienione)

### 3. Porównaj z PROFILE.md

Przed oceną przeczytaj PROFILE.md w głównym katalogu. Sprawdzaj punkt po punkcie.

### 4. Sprawdź structural mismatch (HARD OVERRIDE)

PRZED policzeniem score'u sprawdź structural mismatch z PROFILE.md punkt 8:

Jeśli oferta wprost wymaga "5+ years commercial experience" / "5+ lat doświadczenia w produkcji" / "Senior" w tytule i wymaga znajomości technologii > 3 lata — **STOP**. Score = max 25, decision = SKIP, w sekcji Match analysis napisz "structural mismatch — Olek nie ma doświadczenia komercyjnego, pomiń niezależnie od reszty". Nie licz dalej.

### 5. Wystaw score 0-100

Cztery kategorie sumują się do 100:

- **HARD criteria match (40 pkt):**
  - Lokalizacja OK (zgodnie z PROFILE → Warunki HARD → Lokalizacja): 15 pkt
  - Forma zatrudnienia OK: 5 pkt
  - Seniority OK (junior/mid, nie senior): 10 pkt
  - Język pracy OK (PL/EN): 5 pkt
  - Widełki OK lub elastyczne: 5 pkt
  - **OVERRIDE:** Jeśli FAIL na lokalizacji LUB seniority (senior) → cały score capowany na max 40 niezależnie od reszty. W output frontmatter dodaj `hard_fail: true` i wyjaśnij w Match analysis.

- **Tech match (30 pkt):**
  - Proporcjonalnie do % must-have technologii, które Olek zna (patrz Stack w PROFILE.md, sekcja "Mocne" + "Średnio pewne").
  - Bonus: jeśli must-have zawiera Python LUB TypeScript/Next.js — full 30 możliwe.
  - Bez bonusu za AI/LLM w tej kategorii (AI policzy się w TARGET niżej).

- **TARGET match (15 pkt):**
  - Junior AI Engineer / AI Engineer / AI Software Engineer / ML Engineer (junior) / Junior Data Scientist / Founding Engineer w AI startup: pełne 15
  - Full-stack/Backend w firmie AI-native (cały produkt = AI): 10-12
  - Frontend w firmie AI-native: 7-9
  - Inna rola sensowna (z TARGET → "Otwarty również na"): 5-7
  - Rola spoza targetu, ale nie NO-GO: 2-4

- **Quality signals (15 pkt):**
  - Start: 7 pkt baseline
  - Każdy zaobserwowany bonus signal z PROFILE.md (Claude Code/Cursor w stacku, widełki jawnie, ≤20 osób, funding, remote-first, onboarding wprost, etc.): +1-2 pkt każdy, max +8
  - Każdy red flag z PROFILE.md (no salary + "competitive", "rockstar", "fast-paced" bez konkretu, "junior" + 3+ lat doświadczenia, etc.): -1-3 pkt każdy
  - Stale offer (> 30 dni od publikacji): -3 pkt
  - Floor: 0, Ceiling: 15

### 6. Decyzja

- score >= 70: APPLY
- score 40-69: MAYBE
- score < 40: SKIP

### 7. Output

Użyj aktualnej daty z dzisiejszego dnia (data uruchomienia skilla) w `date_found`.

Zapisz plik w `offers/<YYYY-MM-DD>-<company-slug>-<role-slug>.md`:

```yaml
---
score: 78
decision: APPLY
hard_fail: false
structural_mismatch: false
stale: false
company: Blazity
role: Junior AI Engineer (Next.js & LLM)
location: Warszawa / Remote
form: B2B / Mandate
seniority: Junior
salary: unknown
tech_must: [JavaScript, TypeScript, React, Next.js]
tech_nice: [OpenAI API, Anthropic API, prompt engineering]
url: https://...
date_found: 2026-05-27
date_published: unknown
language: EN
---
```

Po frontmatter dodaj sekcje:

**Score breakdown** (rozpisz cztery kategorie: HARD X/40, Tech X/30, TARGET X/15, Quality X/15, suma)

**Match analysis** (czemu taki score, co pasuje, co nie — po polsku, konkretnie, bez ogólników)

**Red flags** (lista wykrytych, jeśli są)

**Missing skills** (czego Olek nie ma, a wymagają — i jak duża luka: krytyczna / średnia / kosmetyczna)

**Hypothesis: aplikować czy nie?** (2-3 zdania po polsku, decyzja z uzasadnieniem)

**Pre-apply prep** (jeśli APPLY lub MAYBE — co zrobić przed wysłaniem aplikacji, np. "podlinkować Carvelo i Gem Scanner w CV", "przygotować mini-projekt z LangChain żeby pokryć lukę", "research o tej konkretnej firmie na LinkedIn")

## Zasady

- NIE zmyślaj widełek — jeśli ich nie ma, pisz `salary: unknown`.
- NIE zmyślaj technologii ani lat doświadczenia.
- NIE pisz "lider w branży", "innowacyjna firma" — konkrety lub "unknown".
- NIE wysyłaj aplikacji, NIE kontaktuj się z rekruterami, NIE wypełniaj formularzy.
- Jeśli oferta jest sprzed > 30 dni od `date_published` — w frontmatter `stale: true`, w Match analysis flag "stale offer", -3 do Quality.
- Jeśli nie udało się pobrać daty publikacji — `date_published: unknown`, NIE flag jako stale.
- Slug w nazwie pliku: lowercase, myślniki zamiast spacji, bez polskich znaków (np. `2026-05-27-blazity-junior-ai-engineer.md`).