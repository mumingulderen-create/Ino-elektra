# Code, opmaak en formulieren

Budgetten en de grens van 390 px staan in `CLAUDE.md`.

## CSS en JavaScript
- Voor één pagina: `assets/extra/<naam>.css|js` + front-matter `"extra": ["<naam>"]`. Nu: `wizard` en `formulier` op /offerte/, `formulier` op /afspraak/ en spoed, `reviews` op /reviews/, `rekenhulp` op /tarieven/.
- Geen `backdrop-filter` of zware animaties.
- Conditioneel blok: `<!--ALS sleutel-->…<!--/ALS-->` toont alleen als `BEDRIJF[sleutel]` gevuld is.
- Rekenhulp storingskosten alleen op /tarieven/ (op spoed moet de klant direct kunnen bellen).
- /review/ (noindex) stuurt door naar `google_review_url`. QR-code en A6-kaart: `assets/qr/` → /qr/.

## Afbeeldingen
- Origineel in `assets/foto/`, altijd met beschrijvende `alt`. De build maakt WebP-varianten en ruimt varianten van verwijderde foto's op.
- SVG-beelden (zoals het SBB-beeldmerk) ook in `assets/foto/`; de build kopieert ze ongewijzigd naar `img/`. Nooit los in `img/` zetten: de build ruimt dat op.

## Donkere weergave (11 nov 2026)
- Volgt de instelling van het toestel (`prefers-color-scheme`). Met de knop naast NL | EN kiest de bezoeker zelf; die keuze staat in `localStorage` (`ino_thema`) en wordt in de `<head>` toegepast vóór de pagina tekent.
- Ontwerp gewoon licht in `style.css`. De build leidt `donker.css` af uit `style.css`, `assets/extra/*.css`, `<style>`-blokken en inline stijlen (`bouw/donker.py`). Klopt iets niet in het donker: regel toevoegen aan `HANDMATIG` in `bouw/donker.py`.
- De kaart op /werkgebied/ blijft licht.
- Logo (21 nov 2026): de build maakt `img/logo-390-donker.png` uit `logo.png` (`donker_logo()` in `bouw/beelden.py`: wit wordt doorzichtig, zwarte lijnen en grijze tekst licht, groen blijft). Header en footer bevatten beide logo's (`logo-licht`/`logo-donker`), `donker.css` wisselt ze. Nieuw logo? Alleen `logo.png` vervangen.

## Formulieren
- quoteForm, spoedForm en appointmentForm → Turnstile → Cloudflare Worker `ino-form-api` (`worker/`, `POST https://api.ino-elektra.nl/api/form`) → Brevo → info@ino-elektra.nl + bevestiging aan de klant. Geen FormSubmit.
- Actief sinds 24 okt 2026 (bevestigd door de eigenaar). `FORM_ENDPOINT` en `TURNSTILE_SITEKEY` staan in `config.py`; de secrets `TURNSTILE_SECRET_KEY` en `BREVO_API_KEY` alleen in Cloudflare.
- Nieuw formulierveld: ook toevoegen aan de witte lijst in `worker/src/validatie.js` en zo nodig aan de kaart in `worker/src/telegram.js`.

## Live Google-reviews
- `GET /api/reviews` in de Worker (`worker/src/reviews.js`) werkt (gecontroleerd 22 dec 2026). De site vult daarmee score en aantal in; de vaste waarden in `config.py` zijn de terugval.
- Place ID staat in `worker/wrangler.toml`. INO is een servicegebied-bedrijf en alleen vindbaar met `includePureServiceAreaBusinesses`. Secret `GOOGLE_PLACES_API_KEY` alleen in Cloudflare.
- `BEDRIJF["werkspot"]`: pull request 9 maakt dit leeg, daarmee gaat de Werkspot-link uit. Reden: het profiel op Werkspot klopt nog niet. Weer invullen zodra de eigenaar het profiel heeft bijgewerkt.

## Telegram-klussenbord: regels voor de code (2 dec 2026)
Werking, afspraken met de eigenaar en instellen: `worker/README.md`. Bij wijzigingen in `worker/src/telegram.js`, `worker/src/tg.js` of `worker/src/klussenbord.js` geldt:
- De mail blijft de basis. Telegram komt daarna en een fout daar heeft geen gevolg voor de klant.
- Op het bord (Durable Object `Klussenbord`) **geen klantgegevens** opslaan; die staan alleen in het Telegram-bericht en de mail.
- Geen extra knoppen of meldingen zonder akkoord. Eén knop per kaart, de kaart wordt bijgewerkt, foto's zonder onderschrift, bericht max. 1000 tekens.
- Opmaak via entities, nooit `parse_mode`.
- Secrets `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET` en `TELEGRAM_CHAT_ID` alleen in Cloudflare.
- /privacy/ en /en/privacy/ noemen de groep en "automatisch verwijderen na een maand". Verandert dat, pas dan die tekst aan.
