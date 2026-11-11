# Bouwprompt 2 – Gratis websitescan-pagina (funnel €88-bundel)
Versie: concept 11-11-2026 (004 Web Lead). Status: wacht op ChatGPT-review (012); formuliereisen 006 (11-11) en teksten 003 verwerkt. Niet nagekeken door 000 Boss. Niets live zetten.

---- PLAK VANAF HIER IN CLAUDE DESKTOP ----

Je bent een ervaren webdesigner en front-end developer. Bouw een kleine funnel in het Nederlands voor BBsS · BenBuilds Solutions.

## Eindvorm
- Statische HTML: `index.html` (scan aanvragen), `check-je-mail.html` (na stap 1), `proefpas.html` (stap 2), `bedankt.html`, `styles.css`, eventueel `script.js` voor kleine dingen.
- Geen frameworks, geen build-stap, geen externe trackers. Mobiel eerst, snel, toegankelijk (WCAG AA).
- Geef elk bestand volledig, in een eigen codeblok, met de bestandsnaam erboven. Bouw geen eigen achterkant.
- Stijl gelijk aan onze landingspagina: paars als hoofdkleur, metallic grijs als tweede kleur, veel wit, goed contrast, geen stockfoto's.

## Doelgroep
Zzp'ers en mkb'ers die al een website hebben en willen weten wat er beter kan.

## Belofte
Een gratis scan van je site, met een kort rapport in gewone taal. Beloof GEEN meer bezoekers, omzet of hogere posities in Google. Verzin geen reviews, cijfers of namen.

## Stap 1 – index.html
- Formulier: naam, e-mailadres, website-URL en bedrijfsnaam (optioneel).
- Apart vinkje "Ja, je mag me maximaal 3 opvolgberichten sturen. Afmelden kan altijd." Dit vinkje staat STANDAARD UIT en is niet verplicht.
- Verplicht vinkje voor de privacyverklaring ([PRIVACYVERKLARING-URL]), ook standaard uit.
- Verborgen honeypot-veld tegen spam.
- `action="[SCAN-WEBHOOK-URL]"`, `method="post"`. Laat [SCAN-WEBHOOK-URL] precies zo staan. Geen sleutels of API-code in de pagina.
- Regel onder het formulier: [LIMIET-REGEL]
- Daarna naar `check-je-mail.html`: "Bevestig je e-mailadres; pas daarna sturen we je rapport."

## Stap 2 – proefpas.html
- Aanbod: proefpas van 3 dagen voor de €88-bundel: opvolging van aanvragen, mailconcepten en een dagrapport om 17:00.
- Vinkje voor automatisch starten van de bundel (tekst hieronder). Dit staat STANDAARD UIT; alleen als de klant het zelf aanvinkt, start de bundel.
- Uitleg: op dag 2 krijg je een herinnering met een stopknop.
- Voorwaardentekst: [VOORWAARDEN-PROEF]
- Formulier `action="[PROEF-URL]"`, `method="post"`, daarna naar `bedankt.html`.
- Geen afmeldlink of stopknop op deze pagina; die komen later in de mails.

## Teksten (gebruik deze letterlijk)
- Kop: Laat je website gratis scannen
- Subkop: Je krijgt een kort rapport in gewone taal, met wat er goed gaat en wat beter kan.
- Knop stap 1: "Scan mijn site".
- Onder de knop: "Bevestig je e-mailadres, dan sturen we je het rapport."
- Vinkje opvolging (standaard uit): "Ja, je mag me maximaal 3 opvolgberichten sturen. Afmelden kan altijd."
- Proefpas: "Probeer 3 dagen gratis: we volgen je aanvragen op, schrijven mailconcepten en sturen je om 17:00 een dagrapport. Op dag 2 krijg je een herinnering met een stopknop."
- Vinkje bundel (standaard uit): "Start daarna automatisch de bundel van €88 [PRIJS-PERIODE-BTW]."
- check-je-mail.html: "Bedankt! Kijk in je mail en bevestig je e-mailadres. Daarna sturen we je het rapport."
- bedankt.html: "Je scan wordt gemaakt. Je krijgt het rapport per mail." (geen tijdsbelofte)
- Overige korte teksten mag je voorlopig schrijven tussen `<!-- TEKST VOORLOPIG -->`-opmerkingen.

## Oplevering
Geef na de bestanden een lijst van alle plekken met [ ... ] die nog ingevuld moeten worden.

---- TOT HIER ----

## Nog in te vullen (niet door Claude)
1. [LIMIET-REGEL], [VOORWAARDEN-PROEF], [PRIJS-PERIODE-BTW]: 012 na de ChatGPT-review (Ben plakt eerst de review-prompt).
2. [SCAN-WEBHOOK-URL] en [PROEF-URL]: 006 Auto Lead, pas na Bens OK; automatisering blijft gepauzeerd.
3. [PRIVACYVERKLARING-URL]: van Ben.
