---
name: course-sync
description: Synchronizace přehledu kurzů v tomto repu s realitou — posbírá novinky z e-mailů od robot_dreams/SKVOT, z telefonátů nahraných Plaudem a ze stránek kurzů, a promítne je do README a aktivního rozhodovacího dokumentu. Použij, když uživatel řekne "/course-sync", "aktualizuj kurzy", "synchronizuj kurzy podle e-mailů", "mrkni, co je nového od robot_dreams", nebo po telefonátu/e-mailu od obchodníka robot_dreams.
---

# course-sync

Aktualizace sekce „Kurzy, které mě nyní zajímají" v [README.md](../../../README.md) a případného aktivního rozhodovacího dokumentu `selection-*.md` podle aktuálních zdrojů. Před netriviálním rozhodováním načti skill `kodex`.

## Kroky

1. **Kontext z paměti a repa:** přečti memory soubor `robotdreams-courses-context.md` (předplacené kurzy, obchodní kontakt, průběh jednání) a sekci „Práce se zdroji" v [AGENTS.md](../../../AGENTS.md) (jak stahovat stránky, rate limit). Zjisti z README datum „stav k …" — od něj se sbírají novinky.

2. **Sběr zdrojů (paralelně):**
   - **Gmail:** `search_threads` s dotazem na domény robotdreams.cz a l-a-b-a.cz (from i to) od data posledního stavu; vlákna čti přes `get_thread` s `messageFormat: PLAIN_TEXT`.
   - **Plaud:** `list_files` s filtrem data a dotazem „kurz"; u relevantních nahrávek čti **přepis** (`get_transcript`, blok `transaction`), ne souhrn — souhrny Plaudu mají artefakty v číslech a datech. Souhrn (`get_note`) používej jen jako mapu, co v přepisu hledat.
   - **Web:** stránky kurzů stahuj `curl -sL -A "<Chrome User-Agent>"` do scratchpadu (WebFetch dostává 403); text vytáhni z HTML (server-rendered). Katalog je stránkovaný (`/course/2`, `/course/3`…) a neúplný — viz [AGENTS.md](../../../AGENTS.md), sekce Práce se zdroji. Slug kurzu má variantu s pořadím běhu (`587-t4-…` = 4. běh kurzu 587); `tN` je registrovaný alias, jiné číslo dá 404, příští běh se neuhodne.

3. **Křížová kontrola:** termíny z různých zdrojů si často protiřečí (zastaralý web, šablonovité e-maily, přeřeky v hovoru). Každé datum se dnem v týdnu ověř výpočtem (`date`/`cal`) — den v týdnu nepočítej z hlavy. Rozpory nezahlazuj, vyznač je („e-mail říká X, telefonicky Y").

4. **Zápis:**
   - README: aktualizuj řádky kurzů v sekci „Kurzy, které mě nyní zajímají" a datum „Termíny běhů odpovídají stavu k …"; ceny do README nepatří.
   - Dokončený kurz (proběhly lekce a závěrečný projekt je ohodnocený) přesuň z „Probíhající" do „Absolvované kurzy", do tematické podsekce, ve formátu ostatních řádků: `(poskytovatel, rok, Nh, lektor: …, [kurz](…)) – témata, závěrečný projekt: …`. Hodiny = počet lekcí × 1,5 h (lekce mají ~90 min); údaje o zápisu a termínech běhu vypusť.
   - Aktivní `selection-*.md` (existuje-li): doplň sekci „Průběh" o časovou osu nových událostí a aktualizuj řádek Status, dotčené tabulky a sekci „Co ověřit u robot_dreams".
   - Paměť: aktualizuj `robotdreams-courses-context.md` (stav, termíny, výsledky jednání).

5. **Kontrola před commitem:** jméno firmy, která kurzy hradí, nesmí být v žádném commitovaném souboru (hlídá i hookify pravidlo) — `git grep` přes staged obsah. Ceny a fakturační detaily patří jen do `selection-*.md`, ne do README.

6. **Commit nabídni, neprováděj** — konvenční zpráva česky (`docs: …`), push jen na výslovné přání.

7. **CV:** změnily-li se absolvované, probíhající nebo plánované kurzy, připomeň uživateli aktualizaci CV podle [AGENTS.md](../../../AGENTS.md) (zhuštěná kopie ve všech třech jazykových verzích). Běží-li session v repu CV, stačí jí poslat zadání — co se změnilo, se kterými commity tohoto repa, a omezení z AGENTS.md (jméno firmy, ceny, hodnocení třetích osob).
