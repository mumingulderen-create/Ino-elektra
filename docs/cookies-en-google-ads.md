# Cookiemelding, Analytics en Google Ads

## Cookiemelding (12 nov 2026)
- `assets/extra/cookies.js` (Engels via `vertaling_js.py`), door `initCookies` in `assets/script.js` alleen geladen zonder geldige keuze of na een klik op Cookie-instellingen.
- Eerste laag (13 nov 2026, akkoord eigenaar): kop "Help je ons even?", korte uitleg (klein elektrabedrijf uit Utrecht, via Google zien wat werkt), knoppen "Alleen noodzakelijk" en "Akkoord" even groot naast elkaar, linkje "Zelf kiezen".
- Tweede laag: noodzakelijk (altijd aan), statistieken = Google Analytics, advertentiemeting = Google Ads. Apart te kiezen, nooit vooraf aan; de accepteerknop heet dan "Alles accepteren".
- Weigeren moet even makkelijk blijven als accepteren (AP).
- `bouw/layout.py`: Consent Mode v2 standaard alles `denied`, `ad_personalization` altijd `denied`. Keuze `ino_cookies` = `{"stat","ads"}`, 365 dagen geldig; verlopen of oude `ja` = opnieuw vragen.
- Intrekken: meten stopt, `_ga*`/`_gcl_*` weg, pagina herlaadt.
- `track()` alleen met statistieken, `trackAds()` alleen met advertentiemeting.
- Nieuwe cookie of opslag? Ook de tabel op /privacy/ en /en/privacy/ bijwerken (die en de cookiemelding noemen Google Ads).
- Test: `bouw/test_cookies.py` (draait in `build.py --test`, Google en Worker nagebootst).

## Google Ads-tag (11 nov 2026)
- `GOOGLE_ADS_ID` in `config.py` laadt samen met GA4, pas na akkoord, via `bouw/layout.py`. Geen Tag Manager-code (GTM-…) op de site zetten.
- Tag: `AW-18443669404` (bevestigd 13 nov 2026 in Google Ads > Gegevensbeheer > Google-tag, container GTM-KB8W4CM4). Niet `AW-7124503256`: dat is het accountnummer 712-450-3256 en gaf 0 hits.
- Ankers voor sitelinks op de homepage: `#groepenkast`, `#kookgroep`, `#laadpaal`, `#storing`, `#contact`.

## Conversies (gecontroleerd 20 dec 2026, alle geïmporteerd uit GA4)

| Conversieactie | GA4-gebeurtenis | Rol | Telt bij toestemming voor |
|---|---|---|---|
| `generate_lead` | formulier verstuurd, of WhatsApp in de offerte-wizard | primair | statistieken |
| `klik_bellen` | tik op bellen | primair | statistieken |
| `klik_whatsapp` | tik op WhatsApp | primair | statistieken |
| CONTACT | `conversion_event_contact` | **secundair** | statistieken én advertentiemeting |
| "Contact" (kleine letters) | `ads_conversion_Contact_1` = /contact laden | secundair, geen lead | statistieken |

- Elk contact stuurt twee gebeurtenissen: één van de drie primaire én `conversion_event_contact`. Zet CONTACT dus nooit óók op primair, anders telt elk contact dubbel.
- `conversion_event_contact` gaat alleen uit met toestemming voor advertentiemeting. Dubbel tikken telt één keer; WhatsApp in de offerte-wizard één keer per pagina. De naam komt uit het gebeurtenisfragment van de conversieactie CONTACT (geen `send_to` met label).
- Google Ads ontvangt conversies (bevestigd 20 dec 2026 uit de export van de eigenaar): advertenties draaien sinds de week van 9 nov 2026, eerste conversie 13 nov 2026.
- Op 12 nov 2026 stond CONTACT nog als primair. Wie het heeft omgezet en wanneer, is niet nagegaan (Wijzigingsgeschiedenis in Google Ads).
