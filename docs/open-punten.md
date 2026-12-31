# Open punten (eigenaar)

## Nog doen
- **Google-aantal bijhouden.** Bezoekers zien het live aantal (`https://api.ino-elektra.nl/api/reviews`, 31 dec 2026: 5,0 uit 71). De vaste terugval `google_aantal` in `config.py` staat ook op 71. Die staat in de HTML die Google leest; trek hem af en toe gelijk met de live teller. De voorbeelden in de skill `ino-google-ads` noemen nog 46.
- **Telegram-klussenbord** (gebouwd 2 dec 2026): bot en groep maken, de drie secrets zetten en deployen (`worker/README.md`, "Instellen"). De route `/api/telegram` staat live (22 dec 2026); of de secrets gezet zijn, is niet gecontroleerd. Zolang ze leeg zijn, werken de formulieren zoals eerst. De privacytekst over de groep staat al online.
- **Worker deployen gaat niet vanzelf.** De GitHub-workflow test wel, maar slaat de deploy over zolang `CLOUDFLARE_API_TOKEN` niet als repository-secret is ingesteld (gezien bij de run van 21 dec 2026). Na een wijziging in `worker/` dus zelf `cd worker && npx wrangler deploy`.
- Eventueel `BEDRIJF["btw"]` invullen.
- Echte foto's (`assets/foto/`) en echte praktijkvoorbeelden per wijk.

## Nog bevestigen
- Staat al op de site, niet uitbreiden: samenwerking met stratenmakers (/tuinverlichting-buitenelektra/), staffelkorting bij 3+ stopcontacten (/frezen-stopcontacten-verleggen/), "offerte doorgaans binnen 24 uur" (/tarieven/).
- Aanrijtijd voor Amersfoort en Veenendaal. Tot dan niet noemen.
- Nieuwe dienstpagina's (15 okt 2026, concept, eigenaar past later aan): /buitengesloten-cilinder-vervangen/, /slim-deurslot-installeren/, /videodeurbel-installeren/, /inductiekookplaat-aansluiten/, /tv-ophangen/, /mv-box-vervangen/.
  - Nog geen vaste prijzen: uurtarief (+ materiaal apart). Vaste prijzen alleen in `config.py` na opgave eigenaar.
  - Nog bevestigen: legitimatiecheck bij deur openen, SKG-cilinder als optie, buitensluiting ook 's avonds/weekend, plaat inbouwen op uurtarief, beugel door klant of in overleg.

## /aardpen-slaan/ (22 okt 2026)
- Bevestigd: KLIC-melding vooraf, meestal binnen één dagdeel klaar, altijd een meetrapport.
- Prijs: alleen "offerte op aanvraag" + schouw, geen bedragen.
- Niet gebruiken: pneumatisch/machinaal slaan, "officieel certificaat", 166 ohm, 6–15 meter.
- "Erkend installateur" pas toevoegen als de eigenaar de organisatie (en nummer) heeft opgegeven; tot dan "NEN 3140-gecertificeerd, werkt volgens NEN 1010".
