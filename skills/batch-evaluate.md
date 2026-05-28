# Skill: Batch evaluate offers

## Trigger

Olek mówi "oceń pending", "batch", "zrób wszystkie z urls" lub podobnie.

## Kroki

### 1. Czytaj kolejkę
Otwórz `scratch/urls.md`, sekcja "Pending".

### 2. Iteruj
Dla każdego URL z "Pending":
- Użyj skilla evaluate-offer (pełna procedura: web_fetch, ocena, plik w offers/)
- Po przetworzeniu URL — przenieś go z "Pending" do "Done" w urls.md, w formacie:
  `- [YYYY-MM-DD] <Company> <Role> → offers/<filename>.md (score: X, DECISION)`
- Nie pytaj o potwierdzenie między ofertami, przelatujesz wszystkie.

### 3. Po wszystkim — digest w czacie
Wypisz:
- **Liczby:** ile ocenione, ile APPLY / MAYBE / SKIP
- **Top 3 APPLY** (najwyższy score) z 1-zdaniowym uzasadnieniem każde
- **Top 3 MAYBE** (najciekawsze średniaki) z pytaniem "czy chcesz głębszy research któregoś?"
- **Statystyki:** średni score, mediana, rozrzut (min-max)
- **Spójność:** czy zauważyłeś niespójności w score'ach między ofertami o podobnym profilu? Jeśli tak — wymień je. To sygnał dla Olka że trzeba iterować skill.
- **Trendy:** jeśli coś się rzuca w oczy (np. "8/10 ofert wymaga LangChain", "większość firm to agencje, nie produkty") — napisz to.

### 4. Zapisz digest
Zapisz cały digest również jako `reports/<YYYY-MM-DD>-batch.md` żeby zostawić ślad.

## Zasady
- NIE pomijaj URL-i nawet jeśli wyglądają "oczywiście nie".
- Jeśli web_fetch fail na którymś URL — w outputie dla tej oferty zapisz `decision: ERROR`, krótko opisz problem, idź dalej.
- Jeśli URL prowadzi do oferty już ocenionej (sprawdź folder offers/) — pomiń, ale wspomnij w digeście.