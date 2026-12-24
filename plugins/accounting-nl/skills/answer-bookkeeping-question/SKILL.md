---
name: answer-bookkeeping-question
description: Beantwoord een vraag over Nederlandse boekhouding, btw, OSS, bewaarplicht, jaarrekening, KVK-deponering of btw-aangifte uit de regels van deze plugin, met id en bron. Gebruik dit bij vragen als "welke rubriek", "welk btw-tarief", "wanneer moet dit binnen zijn" of "hoe lang bewaren".
---

# Vraag over boekhouding of btw beantwoorden

## 1. Zoek de regel

De regels staan in `../../rules/`, één tabelrij per regel:

- `btw.md`: Nederlandse btw (`NL-VAT-01` tot en met `NL-VAT-78`);
- `btw-eu.md`: andere landen, OSS, btw-nummers, Intrastat (`EU-...`);
- `boekhouding-kvk.md`: administratie, bewaren, jaarrekening, winst, lonen (`NL-BOOK`, `NL-EINV`,
  `NL-KVK`, `NL-RGS`, `NL-TAX`, `NL-WKR`, `NL-WAGE`);
- `aangifte.md`: aangifte, boetes, auditfile, indienen (`NL-VAT-79` en verder, `NL-XAF`,
  `NL-FILE`).

Kijk ook onder "Wat verandert er" als de vraag over een later jaar gaat.

## 2. Vraag wat ontbreekt

Vaak hangt het antwoord af van een feit. Vraag alleen wat het antwoord verandert, bijvoorbeeld:
goederen of dienst, klant is ondernemer of particulier, land, datum van levering, kasstelsel of
KOR.

## 3. Controleer de bron

- Wetsartikel: haal de huidige tekst op uit
  [wetgeving-nl](https://github.com/Apolloccrypt/wetgeving-nl) (pad in `index.json`, zoeken op
  titel of BWBR-nummer) en vergelijk die met het citaat. Wijkt de tekst af, volg dan de wet en
  zeg dat de regel verouderd is.
- Andere bron: open de link als dat kan. Bedragen en percentages gelden per jaar; controleer het
  jaar.
- Lukt het niet, zeg dan dat u de bron niet hebt gecontroleerd en noem de datum uit de regel.

## 4. Antwoord

1. Het antwoord in één of twee zinnen, met rubriek, bedrag of datum.
2. De regel: id, bron met link, en het citaat.
3. Bij bedragen de berekening.
4. Staat er "Niet bevestigd" bij de regel, zeg dat dan erbij.

Is er geen regel voor de vraag, zeg dat dan. Verzin geen id en geen bron.

## Wanneer een adviseur nodig is

Zeg dat een belastingadviseur of accountant moet meekijken bij: een regel met "Niet bevestigd",
een correctie of suppletie met kans op een boete, onroerende zaken, gemengde prestaties, een
vestiging of voorraad in het buitenland, en alles waarbij de Belastingdienst al vragen stelt.
De regels zijn met AI geschreven, nog niet nagekeken en geen advies.
