# Een wijzer voor NPO Start

Een browserextensie die uit het overweldigende aanbod van NPO Start een korte shortlist voor jou aanwijst.

Een grote pixel-cursor vliegt naar een titel. Een teleprompter typt eerst **waarom dit bij jou past**, daarna de feiten. Jij klikt zelf; de extensie wijst alleen. Je kunt per titel aangeven dat je hem al zag, dat hij niets voor je is, of dat je hem voor later bewaart. Die keuzes bepalen wat de volgende keer niet meer langskomt.

Achter de schermen draait op je eigen computer een kleine server met een database. Die haalt eens per week de metadata van NPO Start op (alleen lezen), laat een AI-model de titels labelen en rekent met jouw profiel een persoonlijke keuze door.

## Wat je straks hebt

- Een extensie die op NPO Start een shortlist aanwijst met een persoonlijk "waarom".
- Een eigen profielpagina met je interesses, je uitsluitingen en je kijkgeschiedenis.
- Een wekelijkse sync die om toestemming vraagt en meldt als NPO iets verandert.
- Alles lokaal. Niets staat in een cloud.

## Wat je nodig hebt

- Een coding assistent die in een map kan werken (Claude Code, Cursor of vergelijkbaar).
- Een Chromium-browser (Chrome, Edge, Brave, Arc).
- Een computer die op gezette tijden aan staat.
- Voor de labels en aanbevelingen een AI-model via abonnement of API-sleutel. Zonder AI kan het ook, met eenvoudiger aanbevelingen.

## Starten

Open [START.md](START.md). Daar staat de prompt die je aan je assistent geeft. Je beantwoordt een reeks vragen, krijgt een bouwplan en bouwt daarna in stappen.

## Wat er in deze map staat

| Bestand | Voor wie |
|---|---|
| [START.md](START.md) | Jij: hoe begin je. |
| [AGENTS.md](AGENTS.md) | Je assistent: de werkwijze (en `CLAUDE.md` verwijst ernaar). |
| [kennis/](kennis/) | Je assistent: architectuur, keuzes, valkuilen en checklist. |

Er staat bewust geen code in en ook geen concrete adressen of selectors van NPO. Wat jij bouwt is dus jouw versie, met jouw keuzes.

## Let op

- Dit is een hulpmiddel voor eigen gebruik. De kit gaat uit van alleen metadata, alleen lezen en een vriendelijk tempo.
- De interne werking van NPO Start is niet gedocumenteerd en kan veranderen. De kit leert je dat te zien en snel te herstellen.
- Lees de voorwaarden van NPO voordat je iets bouwt, en deel je eigen versie niet zonder dat te hebben gedaan.
