# Open punten (eigenaar)

## Nog doen
- **Google-aantal bijhouden.** De live teller werkt: `https://api.ino-elektra.nl/api/reviews` gaf op 22 dec 2026 5,0 uit 66. Pull request 9 zet ook de vaste terugval in `config.py` op 66 (was 46). Die vaste waarde staat in de HTML die Google leest en in de voorbeelden van de skill `ino-google-ads`; af en toe gelijktrekken met de live teller. Score en aantal in de HTML: `data-g="score"`/`data-g="aantal"`.
- **Telegram-klussenbord** (gebouwd 2 dec 2026): bot en groep maken, de drie secrets zetten en deployen (`worker/README.md`, "Instellen"). De route `/api/telegram` staat live (22 dec 2026); of de secrets gezet zijn, is niet gecontroleerd. Zolang ze leeg zijn, werken de formulieren zoals eerst. De privacytekst over de groep staat al online.
- **Worker deployen gaat niet vanzelf.** De GitHub-workflow test wel, maar slaat de deploy over zolang `CLOUDFLARE_API_TOKEN` niet als repository-secret is ingesteld (gezien bij de run van 21 dec 2026). Na een wijziging in `worker/` dus zelf `cd worker && npx wrangler deploy`.
- Eventueel `BEDRIJF["btw"]` invullen.
- Echte foto's (`assets/foto/`) en echte praktijkvoorbeelden per wijk.

## Nog bevestigen
- Staat al op de site, niet uitbreiden: samenwerking met stratenmakers (/tuinverlichting-buitenelektra/), staffelkorting bij 3+ stopcontacten (/frezen-stopcontacten-verleggen/), "offerte doorgaans binnen 24 uur" (/tarieven/), betalen via betaalverzoek of factuur (/spoed/, /faq/).
- Aanrijtijd voor Amersfoort en Veenendaal. Tot dan niet noemen.
- Nieuwe dienstpagina's (15 okt 2026, concept, eigenaar past later aan): /buitengesloten-cilinder-vervangen/, /slim-deurslot-installeren/, /videodeurbel-installeren/, /inductiekookplaat-aansluiten/, /tv-ophangen/, /mv-box-vervangen/.
  - Nog geen vaste prijzen: uurtarief (+ materiaal apart). Vaste prijzen alleen in `config.py` na opgave eigenaar.
  - Nog bevestigen: legitimatiecheck bij deur openen, SKG-cilinder als optie, buitensluiting ook 's avonds/weekend, plaat inbouwen op uurtarief, beugel door klant of in overleg.

## /aardpen-slaan/ (22 okt 2026)
- Bevestigd: KLIC-melding vooraf, meestal binnen één dagdeel klaar, altijd een meetrapport.
- Prijs: alleen "offerte op aanvraag" + schouw, geen bedragen.
- Niet gebruiken: pneumatisch/machinaal slaan, "officieel certificaat", 166 ohm, 6–15 meter.
- "Erkend installateur" pas toevoegen als de eigenaar de organisatie (en nummer) heeft opgegeven; tot dan "NEN 3140-gecertificeerd, werkt volgens NEN 1010".
