# Checklist

Loop dit door na elke bouwstap, en helemaal voordat de gebruiker het gaat vertrouwen. Vink af wat de gebruiker daadwerkelijk heeft zien werken, niet wat je denkt dat werkt.

## Data
- [ ] De verzamelaar draait twee keer achter elkaar zonder dubbele titels.
- [ ] Series, programma's en films zijn alle drie gevuld; films hebben genres.
- [ ] Een run met opzettelijk te weinig resultaat (bijvoorbeeld zonder netwerk) levert een fout en laat de oude data staan.
- [ ] Er is een lijst met meldingen die de interface kan tonen.

## Labels
- [ ] Dertig willekeurige titels zijn met de hand nagelopen: kloppen toon, zwaarte en "waarom"?
- [ ] Een afgebroken run kan hervat worden en labelt alleen wat nog mist.
- [ ] Er staan geen sleutels in bestanden.

## Server
- [ ] Hij luistert alleen op het lokale adres (probeer hem vanaf een ander apparaat te bereiken: moet mislukken).
- [ ] Een aanroep met een vreemde `Host` of `Origin` wordt geweigerd.
- [ ] Een ongeldige status of een te lange lijst wordt geweigerd.

## Personalisatie
- [ ] Zonder profiel krijgt de gebruiker een algemene lijst, met een duidelijke melding.
- [ ] Met profiel verschijnt een persoonlijk "waarom".
- [ ] Alles in "wat kijk ik nooit" komt niet terug, ook niet als het model dat toch probeert.
- [ ] Een titel die als "gezien" of "niet voor mij" is gemarkeerd verschijnt niet meer.
- [ ] Een profielwijziging zorgt voor een nieuwe berekening; zonder wijziging niet.

## Extensie
- [ ] Hover op het kader start; zonder server komt er een duidelijke melding.
- [ ] De wijzer wijst, de teleprompter toont eerst het "waarom".
- [ ] Vorige, volgende, pijltjestoetsen en Escape werken.
- [ ] Er wordt nergens automatisch geklikt.
- [ ] Naar een andere pagina gaan, scrollen of de extensie herladen laat geen verborgen cursor of zwevende elementen achter.
- [ ] De extensie vraagt alleen de rechten die hij gebruikt (de actieve pagina en het lokale adres).

## Planner
- [ ] Een droge run toont de vraag zonder iets te doen.
- [ ] "Overslaan", "over een uur" en een niet beantwoord venster doen wat ze beloven.
- [ ] Elke afsluitcode geeft de juiste melding.

## Privacy en netheid
- [ ] De database, logs en sleutels staan in het bestand dat Git negeert.
- [ ] In de bestanden die je deelt staat geen gebruikersnaam, pad of profieltekst.
- [ ] In de interface staat dat het profiel als tekst naar het model gaat bij het berekenen.
