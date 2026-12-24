# accounting-nl

De regels voor boekhouding, btw, jaarrekening en aangifte in Nederland, los van welk
boekhoudprogramma ook.

> **Let op:** deze regels zijn met AI geschreven en nog niet nagekeken door een
> belastingadviseur of accountant. Ze zijn geen advies.

```bash
/plugin install accounting-nl@this-should-be-illegal
```

## Regels

| Bestand | Waarover |
| ------- | -------- |
| [btw.md](rules/btw.md) | Tarieven, verleggen, buitenland, aftrek, tijdstip, KOR, marge, facturen |
| [btw-eu.md](rules/btw-eu.md) | Eenloketsysteem (OSS), handel binnen de EU, uitvoer, invoer, btw-nummers, tarieven |
| [boekhouding-kvk.md](rules/boekhouding-kvk.md) | Administratie, bewaren, e-facturen, jaarrekening, KVK, RGS, winst, lonen |
| [aangifte.md](rules/aangifte.md) | Aangifte, betalen, corrigeren, boetes, auditfile, digitaal indienen |

Elke regel heeft een vast id, één of twee zinnen uitleg, de bron met datum, een kort citaat en een
uitgewerkt voorbeeld. De voorbeelden zijn bruikbaar als test voor software. Een id verandert
niet: een regel die vervalt houdt zijn nummer, een nieuwe regel krijgt het volgende.

Staat er **Niet bevestigd** bij een regel, dan gaf de bron geen duidelijk antwoord. Vraag dat na
bij de Belastingdienst of uw adviseur.

## Hoe actueel

- **Wetsartikelen:** gelezen in [wetgeving-nl](https://github.com/Apolloccrypt/wetgeving-nl) op de
  datum in `last_checked`. Een wekelijkse controle meldt het als een genoemd artikel is gewijzigd.
  De links gaan naar wetten.overheid.nl; de teksten zijn daar niet apart vergeleken.
- **Belastingdienst, KVK, EU en andere bronnen:** gelezen op de datum in `sources_checked`. Na een
  jaar keurt de controle het bestand af, zodat iemand alles opnieuw leest.

## Skill

`answer-bookkeeping-question` beantwoordt een vraag over boekhouding of btw uit deze regels, en
noemt het id en de bron. Voorbeeld: *"Moet ik btw rekenen op advies aan een Belgisch bedrijf?"*
