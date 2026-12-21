# Starten

Je hebt een coding assistent nodig: bijvoorbeeld Claude Code, Cursor of een vergelijkbare tool die in een map kan werken en bestanden kan maken.

## Optie A: de map staat op je computer (aanbevolen)

1. Haal deze repo binnen en open de map `npo/extensie` in je assistent.
2. Plak dit:

```
Je gaat me helpen een eigen browserextensie voor NPO Start te bouwen.
Lees eerst AGENTS.md in deze map en daarna kennis/README.md en de
bestanden waar die naar verwijst. Volg de werkwijze uit AGENTS.md.
Begin met een korte kennismaking en stel me de eerste vraag.
Bouw niets voordat mijn keuzes in MIJN-KEUZES.md staan en ik het
bouwplan heb goedgekeurd.
```

Gebruik je Claude Code, dan leest hij `CLAUDE.md` vanzelf en wijst die naar `AGENTS.md`; de prompt hierboven werkt dan ook.

## Optie B: een gewone chat zonder toegang tot bestanden

Een chat kan geen mappen lezen. Plak dan eerst alle tekst achter elkaar. Op een Mac maak je die zo klaar en zet je hem op het klembord:

```bash
cat AGENTS.md kennis/*.md | pbcopy
```

Plak het resultaat in de chat, gevolgd door:

```
Hierboven staat een werkwijze met achtergrondkennis om me te helpen een
eigen browserextensie voor NPO Start te bouwen. Volg de werkwijze. Begin
met een korte kennismaking en stel me de eerste vraag. Omdat je geen
bestanden kunt maken: leg mijn keuzes aan het eind van elk antwoord in
een kort lijstje vast, dan plak ik dat de volgende keer terug.
```

Een chat kan de extensie niet zelf op je computer neerzetten. Je krijgt dan code en uitleg om zelf in bestanden te zetten. Voor het bouwen werkt een coding assistent met toegang tot een map veel beter.

## Wat er daarna gebeurt

1. **Interview.** Je krijgt één vraag tegelijk, met opties en een aanbeveling. Weet je het niet, dan kiest de assistent de standaard.
2. **Bouwplan.** Je krijgt een samenvatting van je keuzes en de stappen. Er wordt pas gebouwd als jij ja zegt.
3. **Bouwen in stappen.** Na elke stap kijk je zelf of het werkt: data, labels, server, aanbevelingen, extensie, planner.
