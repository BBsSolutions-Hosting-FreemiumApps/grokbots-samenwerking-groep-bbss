# Bouwprompt 3 – Josie Stargazer, tweetalige kernsite (NL/EN)
Versie: concept 11-11-2026 (004 Web Lead). Bron: /workspace/strategie/josiestargazer/strategie-concept.md (012, concept; vijf regels 012 van 11-11 verwerkt, tot stand gekomen met EGM, Antigravity 2.0 en ChatGPT). Status: teksten 003 (11-11) verwerkt, nagekeken door 000 Boss; wacht op antwoorden van Josie (nog niet gesteld). Niets live zetten; niemand neemt contact op met Josie zonder Bens OK.

---- PLAK VANAF HIER IN CLAUDE DESKTOP ----

Je bent een ervaren webdesigner en front-end developer. Bouw een kleine tweetalige website (Nederlands en Engels) voor Josie Stargazer.

## Eindvorm
- Statische HTML, netjes per sectie opgebouwd, zodat we hem later naar WordPress omzetten (Josie moet teksten zelf visueel kunnen aanpassen).
- Mappen: `/nl/` en `/en/` met per taal: `index.html` (Home), `aanbod.html`/`offerings.html`, `over-josie.html`/`about-josie.html`, `contact.html`, `bedankt.html`/`thank-you.html`. Plus gedeelde `styles.css`. Domein: [DOMEIN].
- Taalwisselaar op elke pagina, `hreflang`-koppeling tussen NL en EN, `lang`-attribuut per taal.
- Geen frameworks, geen trackers. Mobiel eerst, toegankelijk (WCAG AA). Elk bestand volledig in een eigen codeblok.

## Merk en toon
- Merkverhaal: Helen, Spelen, Delen.
- Menu concreet: Aanbod / Offerings, Over Josie / About Josie, Contact.
- Doelgroep: vrouwen die werken met hart, innerlijk kind, womb en trauma; natuur en voeding als element. Regio Drenthe, readings ook online/internationaal.
- Warm, rustig, natuurlijk. Stijl, kleuren en logo: [STIJL-JOSIE].
- Beloof GEEN genezing, traumaverwerking, hormoon- of vruchtbaarheidsresultaten. Beschrijf alleen wat Josie doet. Geen shows of vuurhoepelen; hoopdance alleen als hulpmiddel bij heling.
- Verzin geen reviews, citaten, cijfers of opleidingen.

## Aanbod (sessiekaarten op Aanbod-pagina en kort op Home)
1. Readings.
2. Natuurcoaching (met voeding).
3. Hoopdance als hulpmiddel.
- Tarieven: €7,77 korte video-reading (1 tot 3 kaarten); €77 sessie van 30 tot 60 minuten, live of via videocall. [TE BEVESTIGEN DOOR JOSIE]
- Aparte kaart "Op donatiebasis voor lage inkomens" met link naar [INSTAGRAM-HANDLE] en eventueel [YOUTUBE-LINK]. [TE BEVESTIGEN DOOR JOSIE]
- Hoofdaanbod bij lancering: [HOOFDAANBOD] (zet dit als eerste kaart).
- Kruiden en vrouwencirkels NIET tonen (toekomstplannen).

## Over Josie
Korte tekst [OVER-JOSIE-TEKST], met plek voor opleiding en werkgrenzen [OPLEIDING-WERKGRENZEN].

## Contact / aanvraagformulier
- Velden: sessie (keuzelijst met de drie sessies), online of Drenthe, voorkeursdagdeel, naam, e-mail, korte notitie, verplicht vinkje privacyverklaring ([PRIVACY-URL-JOSIE]), standaard uit.
- Geen boekingssysteem en geen vragen naar gezondheid of andere gevoelige gegevens.
- Verborgen honeypot-veld tegen spam.
- `action="[FORM-URL-JOSIE]"`, `method="post"`, daarna naar de bedankpagina. Geen sleutels of API-code. Bouw geen eigen achterkant.
- Bedanktekst: "Dank je! Josie bevestigt je aanvraag zelf." / "Thank you! Josie will confirm your request personally."

## Teksten (gebruik deze letterlijk, laat [ ... ] staan)
### HOME
NL
- Kop: Delen, Helen, Spelen
- Subkop: Readings en natuurcoaching voor vrouwen die met hun hart, hun innerlijk kind en hun lichaam aan de slag willen. In Drenthe en online.
- Knop: Bekijk het aanbod
- Korte intro: Ik ben Josie. Ik bied readings, wandelingen in de natuur met aandacht voor voeding, en hoopdance als rustig hulpmiddel. Ik geef je ruimte om stil te staan bij wat er in je speelt, in je eigen tempo.
EN
- Heading: Share, Heal, Play
- Subheading: Readings and nature coaching for women who want to work with their heart, their inner child and their body. In Drenthe (NL) and online.
- Button: See the offerings
- Short intro: I'm Josie. I offer readings, time in nature with attention to food, and hoopdance as a gentle tool. I give you space to explore what is going on inside you, at your own pace.

### AANBOD / OFFERINGS
Intro NL: Kies wat bij je past. Josie bevestigt elke aanvraag zelf.
Intro EN: Choose what suits you. Josie confirms every request personally.

Kaart 1 – [HOOFDAANBOD] (eerste kaart, tekst volgt na antwoord Josie)

Readings
- NL: Een korte video-reading met 1 tot 3 kaarten, of een sessie van 30 tot 60 minuten, live of via videocall. Een moment om stil te staan bij een vraag die je bezighoudt.
- EN: A short video reading with 1 to 3 cards, or a 30 to 60 minute session, in person or by video call. A moment to reflect on a question that is on your mind.
- Prijs: €7,77 (video-reading) / €77 (sessie) [TE BEVESTIGEN DOOR JOSIE]

Natuurcoaching / Nature coaching
- NL: Samen naar buiten, in de natuur van Drenthe. We praten, lopen en kijken ook naar wat voeding voor je kan betekenen.
- EN: Time outdoors together in the nature of Drenthe. We talk, walk and also look at the role food plays for you.
- Prijs: [TE BEVESTIGEN DOOR JOSIE]

Hoopdance als hulpmiddel / Hoopdance as a tool
- NL: Bewegen met een hoepel als rustige manier om in je lijf te komen. Geen show, geen techniek nodig.
- EN: Moving with a hoop as a calm way to connect with your body. No show, no skills needed.
- Prijs: [TE BEVESTIGEN DOOR JOSIE]

Op donatiebasis / Donation based
- NL: Is je inkomen laag? Dan kun je een sessie op donatiebasis aanvragen. Stuur Josie een bericht via [INSTAGRAM-HANDLE].
- EN: On a low income? You can ask for a session on a donation basis. Send Josie a message via [INSTAGRAM-HANDLE].
- [TE BEVESTIGEN DOOR JOSIE]

### OVER JOSIE / ABOUT JOSIE
- NL kop: Over Josie / EN: About Josie
- NL: Ik ben Josie Stargazer. Ik woon in Drenthe en werk vanuit drie woorden: delen, helen en spelen. [OVER-JOSIE-TEKST] 
- EN: I'm Josie Stargazer. I live in Drenthe and work from three words: share, heal and play. [OVER-JOSIE-TEKST]
- Opleiding en werkgrenzen: [OPLEIDING-WERKGRENZEN]
- Vaste regel NL: Mijn sessies vervangen geen medische of psychologische zorg.
- Vaste regel EN: My sessions do not replace medical or psychological care.

### CONTACT
- NL kop: Vraag een sessie aan / EN: Request a session
- NL intro: Vul het formulier in. Josie neemt zelf contact met je op om een moment af te spreken.
- EN intro: Fill in the form. Josie will contact you herself to arrange a time.
- Knop: Verstuur aanvraag / Send request
- Vinkje (standaard uit) NL: Ik heb de [privacyverklaring] gelezen. EN: I have read the [privacy statement].

### BEDANKT / THANK YOU
- NL: Dank je! Josie bevestigt je aanvraag zelf.
- EN: Thank you! Josie will confirm your request personally.

Alleen voor ontbrekende korte teksten (zoals knoppen of foutmeldingen) mag je iets schrijven tussen `<!-- TEKST VOORLOPIG -->`-opmerkingen.

## Oplevering
Geef na de bestanden een lijst van alle plekken met [ ... ].

---- TOT HIER ----

## Nog in te vullen (niet door Claude)
1. [HOOFDAANBOD], [TE BEVESTIGEN DOOR JOSIE] (tarieven en donatiekaart), [OPLEIDING-WERKGRENZEN]: antwoorden van Josie (vragen 1, 5 en 6 uit het strategieconcept; nog niet gesteld, alleen na Bens OK via de Leads-bot).
2. Taalkeuze tweetalig en NL/internationaal-prioriteit: bevestiging Josie (vragen 2 en 3).
3. [INSTAGRAM-HANDLE] (@josiestargazer of @josiestargzer?) en [YOUTUBE-LINK]: Josie (vraag 4).
4. [STIJL-JOSIE] en [OVER-JOSIE-TEKST]: Ben en Josie. De regel "Mijn sessies vervangen geen medische of psychologische zorg" moet Josie nog goedkeuren.
5. [FORM-URL-JOSIE]: 006 Auto Lead na Bens OK. [PRIVACY-URL-JOSIE] en [DOMEIN]: Ben.
