# Regels voor AI-assistenten (Claude, Google AI Studio) — ino-elektra.nl

Hier staan de regels en bevestigde feiten. Geef dit bestand en `docs/` mee aan elke AI die aan de site werkt. Lees erbij als je taak eraan raakt:
- `README.md`: wat staat waar, placeholders, bouwen
- `docs/techniek.md`: CSS/JS per pagina, afbeeldingen, donkere weergave, formulieren, coderegels voor het Telegram-klussenbord
- `docs/engels.md`: Engelse site (`/en/`)
- `docs/cookies-en-google-ads.md`: cookiemelding, Analytics, Google Ads-tag en conversies
- `docs/open-punten.md`: wat nog open staat en wat tot dan niet op de site mag. **Lees dit vóór je een claim, prijs of dienstpagina wijzigt.**
- `worker/README.md`: formulier-backend, live reviews, Telegram-klussenbord instellen
- skill `.claude/skills/ino-google-ads`: Google Ads-teksten (met controlescript)

## Taakverdeling
- Alle werk gebeurt in deze repository (ino-elektra), altijd op een eigen branch met een pull request; nooit direct op `main`. Claude en Google AI Studio werken niet tegelijk aan dezelfde bestanden, anders overschrijven we elkaars werk. De oude werkkopie INOv2 wordt opgeheven (20 dec 2026).
- Eerst een voorstel aan de eigenaar, pas uitvoeren na akkoord. Niets live zetten zonder dat de eigenaar letterlijk "zet live" zegt: een pull request samenvoegen in `main` = live zetten, dat doet alleen de eigenaar.

## Werkwijze
- Bewerk alleen de bron: `content/`, `bouw/`, `assets/`, `worker/`. Alles in de root is gegenereerd en wordt bij de build overschreven: `*.html`, `*/index.html`, `style.css`, `donker.css`, `script.js`, `wizard.*`, `reviews.*`, `rekenhulp.*`, `formulier.js`, `cookies.js`, `*-en.js`, `sitemap.xml`, `robots.txt`, `img/`, `qr/`, `fonts/`.
- Bedrijfsgegevens, prijzen, aanrijtijden, Google-score en reviews staan **alleen** in `bouw/config.py`. In teksten altijd placeholders (`{{uur_dag}}`, `{{groepenkast_1f}}`, `{{aanrijtijd_utrecht}}`, `{{google_score}}` …); in `bouw/wijken.py` en `bouw/storingen.py` met enkele accolades (`{uur_dag}`).
- Pas je een Nederlandse tekst aan, pas dan ook de Engelse tegenhanger aan (`docs/engels.md`).
- Na elke wijziging `python3 build.py --test` (zonder playwright: `python3 build.py`; op Windows `python`) en alle aandachtspunten oplossen vóór je commit. Na wijzigingen in `worker/`: `cd worker && npm test`.

## Bevestigd door de eigenaar
- Prijzen van de live site kloppen; ook de homepage volgt `config.py` (geen losse bedragen).
- Groepenkast all-in: 1-fase € 695, 3-fase € 815 (de calculator rekent met dezelfde bedragen).
- Perilex-stekker aansluiten € 125 incl. btw en garantie, exclusief kabel: die heeft de klant zelf, dus niet "all-in" noemen (`perilex_aansluiten`; eigenaar, 27 dec 2026), nieuw perilex stopcontact aanleggen vanaf de meterkast **vanaf** € 150 (`perilex_kookgroep`): startprijs, de eindprijs volgt na de schouw (afstand, boorwerk, ruimte in de kast; bevestigd 27 dec 2026). Nooit € 150 als vaste of all-in prijs noemen. Er bestaat geen € 275.
- Thuisbatterij aansluiten: richtprijs € 350–750 (`thuisbatterij_min`/`thuisbatterij_max`). Fabrieksgarantie materialen: 2 jaar.
- Zaterdag, zondag, feestdagen en 22:00–08:00: nachttarief.
- Aanrijtijd vanuit Overvecht (`AANRIJTIJD`): gemeente Utrecht 5–30 min, daarbuiten 15–40 min. Geen andere tijden noemen. Voor Amersfoort en Veenendaal geen aanrijtijd noemen tot de eigenaar die bevestigt.
- **Niet** NEN 1010-gecertificeerd, wel werken **volgens** NEN 1010. **Wel** NEN 3140-gecertificeerd.
- Voorrijkosten in de gemeente Utrecht: altijd € 0, ook 's nachts, in het weekend en op feestdagen (23 dec 2026).
- Complete elektra-renovatie (/elektra-vernieuwen/, 26 dec 2026): voor mensen die net verhuisd zijn, alles aanleggen van meterkast tot stopcontact, ongeveer 1 week voor een gemiddelde woning, altijd op offerte. Geen vanaf-prijs noemen.
- Werkervaring bij Stedin, Heijmans en Liander niet noemen als verkooppunt op de site (26 dec 2026). Stedin noemen als netbeheerder mag wel.
- Garantie (26 dec 2026): schrijf "12 maanden gratis herstel" (werk en geleverd materiaal, zonder voorrijkosten), niet "12 maanden garantie". Bij uitleg altijd erbij: wettelijke rechten blijven gelden.
- Betalen (26 dec 2026): betaalverzoek (Tikkie/iDEAL), bankoverschrijving of contant. Pinnen kan niet.
- Perilex (26 dec 2026): geen meetrapport beloven. Wel: alles getest en werkend achtergelaten.
- Ruim 85% van de storingen is binnen het eerste uur opgelost.
- Engels spreken: bevestigd (6 nov 2026).
- Vakmanschap (26 sept 2026): MBO Monteur Laagspanningsdistributie (Crebo 25769, Techniek College Rotterdam), STIPEL VP LS-netten (BEI BLS), 2,5 jaar monteur bij Stedin, VP bij Heijmans en Liander, 4 jaar zelfstandig. LinkedIn: `BEDRIJF["linkedin"]`.
- Google: 5,0 uit 71 reviews (31 dec 2026), `google_score`/`google_aantal`. De site toont het live aantal. KvK 86669346.
- Werkgebied: Utrecht met alle wijken, Maarssen, Nieuwegein, Vianen, Breukelen, Houten, Zeist, IJsselstein, De Bilt, Woerden, Amersfoort, Veenendaal. Niets daarbuiten zonder akkoord.
- Klussen verdelen (2 dec 2026): elke aanvraag gaat ook, met alle gegevens, naar een besloten Telegram-groep met INO en hooguit vijf betrouwbare vakmensen. Wie als eerste oppakt, heeft de klus; heropenen kan alleen wie de klus heeft of de eigenaar (maker van de groep). Zo weinig mogelijk tekst in de groep. Regels: `worker/README.md`, "Telegram-klussenbord".
- INO IT (https://ino-it.nl/, 15 dec 2026) is onderdeel van hetzelfde bedrijf (KvK 86669346): wifi, netwerk, camera's, mail en AI. URL in `BEDRIJF["ino_it"]`. Link alleen als kaart op /contact/ en /en/contact/, niet in header of footer. Geen prijzen of claims van ino-it.nl overnemen.
- Voltfix Elektrotechniek (Amsterdam, eigenaar Hassan) is een bevriende elektricien. Link alleen op /werkgebied/ (#collega-netwerk) en /contact/, nooit in header of footer. Geen claims over hun diensten.

## Nooit doen
- Reviews, namen, cijfers, certificaten, claims of aanrijtijden verzinnen. Bij twijfel: vragen.
- `AggregateRating`- of `Review`-schema over het eigen bedrijf. Score alleen zichtbaar tonen.
- Microdata (`itemprop`). Structured data komt alleen uit `bouw/layout.py` (JSON-LD; FAQ-schema automatisch uit `.faq-q`/`.faq-a`).
- Uitleg hoe klanten zelf aan de groepenkast of leidingen werken (de bestaande veilige eerste stappen op storingspagina's niet uitbreiden).
- Wijkpagina's maken door alleen de plaatsnaam te wisselen (doorway pages). Elke wijk: eigen woningtypes, buurten, klussen en FAQ; `"praktijk"` alleen met echte klussen.
- Sitewide links naar andere bedrijven.
- Google Analytics of de Google Ads-tag laden vóór akkoord in de cookiemelding (`bouw/layout.py` + `assets/extra/cookies.js`). Ook niet: een 'ja' uit de oude melding (één schakelaar, tekst "geen advertenties") als toestemming voor Google Ads behandelen.
- Externe scripts of fonts laden (Inter staat lokaal), behalve Cloudflare Turnstile op de formulierpagina's.
- Secrets (API-keys, wachtwoorden) in de repo, HTML of JavaScript. Die van de Worker staan alleen in Cloudflare.
- Een beheer-/CRM-/inlogpagina op de publieke site zetten. Een login in client-side JavaScript is schijnbeveiliging (met één console-regel te omzeilen) en klantgegevens in localStorage zijn niet AVG-veilig. CRM hoort in een afgeschermd hulpmiddel (Brevo CRM, Moneybird). /beheer/ is om die reden verwijderd (24 okt 2026); niet opnieuw toevoegen.

## SEO en tekst
- Title ≤ 60 tekens, description 120–160, precies één H1 met zoekwoord.
- Je/jij-vorm, zakelijk-vriendelijk, korte zinnen, duidelijke prijzen.
- Interne links altijd met slash (`/offerte/`). `/pagina.html` is een doorverwijzing naar `/pagina/`.

## Code en snelheid
- Budgetten: `style.css` 55 KB, `script.js` 30 KB, pagina 80 KB HTML (build waarschuwt).
- Mobiel: geen pagina breder dan 390 px (`build.py --test` controleert dit).
- De rest staat in `docs/techniek.md`.

## Nog open (eigenaar)
- Alle open punten: `docs/open-punten.md`.
- Google Ads: de sitelink-ankers `#groepenkast`, `#kookgroep`, `#laadpaal`, `#storing` en `#contact` op de homepage moeten blijven bestaan. Zet de conversieactie CONTACT nooit op primair, anders telt elk contact dubbel. Tag, gebeurtenissen en conversieacties: `docs/cookies-en-google-ads.md`.
