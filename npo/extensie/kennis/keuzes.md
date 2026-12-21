# Keuzes

Dit zijn de beslispunten. Elk heeft opties met een als-dan, en een aanbeveling voor wie het niet weet. Stel ze één voor één aan de gebruiker, in deze volgorde, en leg het antwoord vast in `MIJN-KEUZES.md`.

## K1 · Wat moet de extensie doen?
- **Als** de gebruiker overweldigd raakt door het aanbod: laat de extensie een korte shortlist aanwijzen. *(aanbevolen)*
- **Als** de gebruiker alleen gezien titels wil verbergen: een filter volstaat; sla dan de AI-stappen over.
- **Als** de gebruiker alleen een eigen lijst wil: een losse pagina met aanbevelingen kan ook, zonder extensie.

## K2 · Welk besturingssysteem en welke browser?
- **Als** macOS: de planner is launchd en toestemming vraag je met een systeemvenster.
- **Als** Windows: Taakplanner en een eigen dialoog of melding.
- **Als** Linux: systemd-timer of cron, en een melding via het bureaublad.
- **Als** een Chromium-browser (Chrome, Edge, Brave, Arc): Manifest V3, de aanpak in deze kit.
- **Als** Firefox of Safari: de extensie-API en de achtergrondtaak werken anders. Zeg dat vooraf en kies liever Chromium.

## K3 · In welke taal schrijf je de server?
- **Als** de gebruiker geen voorkeur heeft: Python met alleen de standaardbibliotheek en SQLite. Weinig om te installeren. *(aanbevolen)*
- **Als** de gebruiker JavaScript kent: Node past ook, dan heeft de hele kit één taal.

## K4 · Waar draait de server?
- **Als** alleen op de eigen computer wordt gekeken: lokaal, bereikbaar alleen via het eigen adres van de computer. *(aanbevolen)*
- **Als** ook op een telefoon of tv: dat is een ander ontwerp (netwerktoegang, inloggen) en valt buiten deze kit. Zeg dat eerlijk.
- **Als** de gebruiker het in de cloud wil zetten: raad het af. Het profiel is persoonlijk en de bron is niet van jou.

## K5 · Welke gegevens haal je op?
- **Altijd:** alleen metadata: titel, beschrijving, genres, omroep, duur, beschikbaarheid.
- **Nooit:** video, streams, afbeeldingen in bulk, inloggegevens, accountgegevens.
- **Als** de gebruiker zijn kijkgeschiedenis wil gebruiken: lees die niet uit het account. Laat de gebruiker in de extensie zelf aangeven wat hij zag (kies, zie K8).

## K6 · Hoe vind je de data in de bron?
Laat de gebruiker, of zoek zelf, dit uitzoeken in de eigen browser en neem niets aan:
1. **Als** de pagina zijn data gestructureerd meelevert in de bron van de pagina (moderne sites doen dat vaak): gebruik dat. *(voorkeur)*
2. **Als** er aparte JSON-aanroepen zichtbaar zijn in het netwerktabblad: gebruik die, voor details en lijsten.
3. **Als** niets van dat werkt: lees het zichtbare scherm uit. Dit is het kwetsbaarst.

Wat je ook kiest: leg vast wat je verwacht te vinden (zie K11).

## K7 · Laat je een AI-model labelen?
- **Als** de gebruiker echte persoonlijke aanbevelingen wil: ja. Labels als toon, zwaarte (1–5), aandacht (achtergrond, meekijken, volle aandacht), actualiteit, onderwerpen, één zin en een "waarom".
- **Als** de gebruiker geen AI wil of kan gebruiken: gebruik genres en beschrijving met eenvoudige regels. Het "waarom" wordt dan algemeen.
- **Hoe roep je het model aan?**
  - **Als** de gebruiker een abonnement heeft met een opdrachtregelprogramma: dat kan, zonder sleutel. Zet het model dan in een kale modus (geen hulpmiddelen, geen projectinstellingen, geen opgeslagen sessie).
  - **Als** de gebruiker een API-sleutel heeft: bewaar die in de omgeving of sleutelhanger, nooit in een bestand of in de repo.
  - Kies een klein, snel model; het werk is eenvoudig en komt in grote aantallen.
- **Test elk label voordat je het gebruikt:** laat twee modellen dezelfde dertig titels labelen en vergelijk. Een label waar ze het maar over de helft eens zijn, is ruis. Schrap het.

## K8 · Personalisatie
- **Profiel:** een paar vrije tekstblokken. Die werkten goed: *wat interesseert me*, *wat kijk ik nooit* (harde uitsluitingen), *hoe wil ik verrast worden*, *vaste gewoonten*.
- **Feedback per titel:** gestart, gezien, niet voor mij, later. De eerste drie verbergen de titel voortaan, "later" bewaart hem.
- **Als** er geen profiel is of het model faalt: toon een algemene volgorde met het algemene "waarom", en zeg dat erbij.
- **Variatie:** laat de volgorde per dag een beetje wisselen, deterministisch, zodat het niet elke keer hetzelfde is maar wel reproduceerbaar.

## K9 · Hoe ziet de interactie eruit?
- **Aanwijzen:** een grote pointer vliegt rustig naar de titel. *(de smaak van deze kit)* **Als** de gebruiker dat te druk vindt: een omlijsting of label op de titel doet hetzelfde stiller. Bied altijd een manier om bewegingen te beperken.
- **Teleprompter:** eerst *waarom dit bij jou past*, daarna de feiten. De volgorde doet ertoe: de reden is het product, de feiten zijn de onderbouwing.
- **Bediening:** vorige en volgende (knoppen en pijltjestoetsen), Escape stopt altijd.
- **Starten:** een vast kader in de hoek dat op hover start. Wil je niets automatisch, kies dan een knop.
- **Regel:** de extensie klikt nooit zelf. Een klik op de pointer of de titel komt van de gebruiker.
- **Profielpagina:** bereikbaar via een tandwiel naast het kader; daar staan profiel, kijkgeschiedenis en meldingen.

## K10 · Hoe vaak en wanneer synchroniseren?
- **Aanbevolen:** één keer per week. De bron verandert niet sneller en je blijft vriendelijk.
- **Toestemming:** laat de planner elke dag afgaan maar laat de wrapper beslissen: alleen vragen als het tijd is, of als de laatste goede sync te oud is. Zo overleef je een gemiste week of een computer in slaapstand.
- **Als** de gebruiker op een netwerk zit waar dat niet hoort (werk, mobiele data): geef drie knoppen: *overslaan*, *over een uur*, *nu draaien*, met een time-out die naar overslaan gaat.
- **Meld de uitkomst** met een melding, per soort resultaat: goed, structuur gewijzigd, deels mislukt.

## K11 · Wat doe je als de bron verandert?
- Schrijf per bron een **contract**: welke velden verwacht je, hoeveel titels minimaal. Controleer dat bij elke run.
- Onderscheid **waarschuwing** (een veld ontbreekt bij een paar items) van **fout** (te weinig items, de meeste aanroepen mislukken).
- Bij een fout: stop de latere stappen, laat de oude data staan, toon een melding in de interface.
- Maak het herstel eenvoudig: de melding zegt de gebruiker dat hij zijn coding assistent kan vragen de verzamelaar te repareren.

## K12 · Voor wie bouw je dit?
- **Als** alleen voor de gebruiker zelf: dit is een persoonlijk hulpmiddel; houd alles lokaal.
- **Als** de gebruiker het wil delen of aanbieden aan anderen: stop en bespreek de voorwaarden van de bron, het gebruik van andermans merk en wat er met profielen gebeurt. Dat is een ander project.
