# Architectuur

Zo hangt het geheel samen. Alles draait op de computer van de gebruiker; er is geen eigen server in de cloud.

```
 NPO Start (de bron)
      │  ophalen: alleen metadata, alleen lezen
      ▼
 Verzamelaar ───► Lokale database ◄─── Labeler (AI)
                       ▲   ▲
     profiel + feedback│   └── Personaliseerder (AI): kiest en schrijft het "waarom"
                       │
                Lokale server  (alleen bereikbaar vanaf deze computer)
                       ▲
                       │ berichten
         Brug: de achtergrondtaak van de extensie
                       ▲
         Content script op de NPO-pagina: wijzer + teleprompter
         Popup: één programma aanwijzen

 Planner van het besturingssysteem ─► Sync-wrapper (vraagt toestemming)
                                       └► verzamelaar → labeler → personaliseerder
```

## Onderdelen

| Onderdeel | Taak | Ontwerpkeuze die ertoe doet |
|---|---|---|
| Verzamelaar | Haalt titels, beschrijvingen, genres, afleveringen en beschikbaarheid op | Alleen metadata. Controleert bij elke run of de structuur van de bron nog klopt. |
| Database | Bewaart alles lokaal | Eén bestand (SQLite is ruim genoeg). Nooit delen of committen. |
| Labeler | Laat een AI-model elke titel labelen (toon, zwaarte, aandacht, actualiteit, onderwerpen, één zin, waarom) | Gestructureerde uitvoer met een vast schema; hervatbaar; alleen wat nog geen label heeft. |
| Personaliseerder | Kiest uit de titels op de pagina en schrijft per titel een persoonlijk "waarom" | Eerst een gewoon filter, dan pas het model. Valt terug op een algemeen "waarom" als dat mislukt. |
| Lokale server | API voor de extensie en een profielpagina | Alleen op de eigen computer bereikbaar en streng over wie mag vragen. |
| Brug | Praat namens de pagina met de lokale server | Nodig omdat de pagina dat zelf niet mag (zie valkuilen). |
| Content script | Tekent de wijzer en de teleprompter op de pagina | Wijst alleen, klikt nooit zelf. |
| Planner + wrapper | Draait de sync op gezette tijden | Vraagt eerst toestemming, ook als de planner dagelijks afgaat. |

## Gegevens (globaal)

- **Programma's** (series en programma's): titel, korte naam in de URL, beschrijving, genres, omroep, leeftijd, label.
- **Afleveringen en films**: duur, uitzenddatum, beschikbaar van/tot, gratis of met abonnement, collectie, label.
- **Runs en meldingen**: wanneer er gesynct is en welke controles waarschuwden of faalden.
- **Profiel**: een paar vrije tekstblokken van de gebruiker.
- **Feedback**: per titel een status (gestart, gezien, niet voor mij, later) met tijdstip.
- **Aanbevelingen**: de laatst berekende keuze met persoonlijk "waarom", en een vingerafdruk van het profiel waarmee ze zijn berekend.

## Wat er gebeurt bij één "wijs mij iets aan"

1. De gebruiker beweegt over het kader linksonderin. Het content script verzamelt de titels die zichtbaar zijn op de pagina.
2. De brug stuurt die lijst naar de lokale server.
3. De server haalt wat de gebruiker al zag of afwees eruit, en geeft maximaal tien titels terug, in volgorde, met een persoonlijk "waarom".
4. De wijzer vliegt naar de eerste titel. De teleprompter typt eerst het "waarom", daarna de feiten.
5. De gebruiker klikt zelf, bladert verder of geeft feedback ("gezien", "niet voor mij", "later"). Feedback gaat terug naar de server en bepaalt wat de volgende keer niet meer verschijnt.

## Principes

- **Lokaal en privé.** Het profiel verlaat de computer alleen als tekst naar het AI-model tijdens het berekenen. Zeg dat ook in de interface.
- **Alleen metadata.** Geen video, geen streams, geen inloggegevens, geen accountdata.
- **Wijzen is niet klikken.** De extensie neemt nooit een beslissing namens de gebruiker.
- **Zacht falen.** Is de server weg, het model stuk of het profiel leeg, dan blijft de extensie werken met een eenvoudiger resultaat en een duidelijke melding.
- **Hervatbaar.** Elke stap kan opnieuw draaien zonder dat er iets dubbel of kapot gaat.
