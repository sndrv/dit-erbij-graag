# Valkuilen

Dit liep mis of was lastig. Gebruik het als je een stap bouwt, niet als vooraf te lezen lijst.

## Verbinding tussen pagina en server

- **De pagina mag de lokale server niet zelf aanroepen.** Een script op een beveiligde (https) pagina mag geen onbeveiligde lokale aanroep doen; de browser blokkeert dat. Laat de achtergrondtaak van de extensie het doen, met toestemming voor alleen het lokale adres, en laat het content script er berichten naartoe sturen.
- **Beveilig de lokale server, ook al is hij "alleen lokaal".** Luister alleen op het lokale adres, niet op alle adressen. Controleer de `Host`-kop (tegen aanvallen via een andere sitenaam die naar je computer wijst) en de `Origin`-kop (alleen je eigen extensie en je eigen profielpagina). Controleer in de extensie ook wie het bericht stuurt.
- **Valideer alles wat binnenkomt.** Een status moet uit een vaste lijst komen, een lijst van titels krijgt een maximum, en een titelnaam wordt nooit als instructie behandeld.

## Titels vinden op de pagina

- **Niet elke link is een titel.** Menulinks en categorielinks lijken erop. Accepteer alleen adressen die echt naar een titelpagina wijzen.
- **Dezelfde titel staat vaak meerdere keren in de pagina**, deels verborgen in carrousels. Neem alleen elementen die zichtbaar zijn (afmeting, en niet verborgen door de opmaak).
- **Wat is de "kaart" van een titel?** Klim vanaf de link omhoog zolang er maar één programma in zit, en stop bij een maximale grootte. Dat is de plek voor de teleprompter.
- **De pagina verandert onder je.** Titels kunnen verdwijnen, de pagina kan scrollen. Volg de kaart elk beeld opnieuw, sla een verdwenen titel over, scroll hem in beeld als hij te dicht bij de rand zit, en stop zodra het adres verandert of na een maximale duur.

## De wijzer zelf

- **Beweeg met een zachte veer, niet met stappen.** Rustig optrekken en rustig afremmen leest als "wijzen". Laat de veer pas na een korte aanloop volle kracht krijgen, anders schiet hij weg.
- **Tijdens het vliegen mag de pointer niets aanraken** (geen muisgebeurtenissen). Pas bij aankomst mag hij klikbaar worden.
- **Eigen pointer betekent de echte verbergen.** Verberg de systeemcursor met een klasse op de pagina en zet hem altijd terug: bij stoppen, bij verlaten van de pagina en bij een fout. Een cursor die blijft verdwijnen is erger dan elke bug.
- **De extensie kan herladen terwijl de pagina nog open staat.** Berichten sturen geeft dan een fout; vang die op.
- **Een typmachine-effect** werkt het best met één vaste timer en een teller voor het aantal tekens per seconde, niet met een timer per teken. Laat de tekst naar boven schuiven als de kaart vol is.
- **Teleprompter op kleine kaarten.** Schaal het lettertype met de hoogte van de kaart, met een ondergrens.

## Data ophalen

- **Series en films hebben een andere structuur.** Films vind je via andere pagina's, hebben vaak geen regio-veld en missen genres in de lijst; die haal je apart op.
- **Een beschrijving is soms een tekst en soms een object** met een korte en een lange variant. Normaliseer.
- **Beschikbaarheid is meer dan "ja of nee".** Er is gratis, met abonnement en per regio. Kies bij meerdere opties de gratis variant voor de eigen regio, en bewaar of het gratis is.
- **De bron geeft maar een beperkt aantal afleveringen terug, nieuwste eerst.** Voor "wat kijk ik vanavond" is dat genoeg.
- **Wees vriendelijk.** Wacht tussen aanroepen, vraag details alleen voor wat nieuw is, stuur een eerlijke herkenbare naam mee, en doe het niet vaker dan nodig.
- **Slaag je gedeeltelijk, schrijf dat dan op.** Meld een run die te weinig opleverde als fout, ook als er geen uitzondering optrad.

## AI-labels en aanbevelingen

- **Gebruik gestructureerde uitvoer met een schema.** Controleer dat alle verplichte velden er zijn en beschouw een label zonder "waarom" als onvolledig.
- **Maak het hervatbaar.** Label alleen titels zonder (compleet) label, een mislukte titel blijft leeg en komt de volgende keer terug, probeer elke titel twee keer, en meld het als meer dan een derde faalt.
- **Draai het model kaal.** Geef het geen hulpmiddelen, geen projectinstellingen, geen opgeslagen sessie en een neutrale werkmap. Anders neemt het je projectcontext mee, wordt het duurder en onvoorspelbaar.
- **Geef het model het zware werk niet alleen.** Doe eerst een gewoon filter: haal weg wat de gebruiker al zag of afwees, beperk de kandidaten (ongeveer dertig) en laat het model daaruit maximaal tien kiezen.
- **Controleer wat het model teruggeeft.** Het kan een titel noemen die niet in de kandidatenlijst stond. Gooi die weg. Houd de uitsluitingen van de gebruiker ("kijk ik nooit") hard en controleer ze ook zelf.
- **Bereken niet bij elk bezoek opnieuw.** Bewaar de uitkomst met een vingerafdruk van het profiel; reken pas opnieuw als het profiel veranderde of er nieuwe labels zijn.
- **Test je labels.** Een label waar twee modellen het maar over de helft over eens waren, is geschrapt. Laat nooit ongecontroleerde labels leidend zijn.

## Planning en toestemming

- **Laat de planner dagelijks afgaan en de wrapper beslissen.** Zo werkt een gemiste dag, een slaapstand of een geweigerde vraag zonder dat je iets herstelt.
- **Een venster dat nooit wordt beantwoord mag niets doen.** Geef de vraag een time-out die naar "overslaan" gaat.
- **Gebruik afsluitcodes.** Eén code voor goed, één voor "de bron lijkt veranderd", één voor "deels mislukt". De wrapper kiest daarmee de juiste melding.

## Beheer van het project

- **Zet de database, logbestanden en eventuele sleutels in een bestand dat Git negeert.** De database bevat je profiel en je kijkgedrag.
- **Zet geen absolute paden en geen namen in het planner-bestand** dat je met anderen deelt.
- **Laat de popup duidelijk zeggen wat er mis is:** pagina niet open, pagina verversen, server niet bereikbaar.
