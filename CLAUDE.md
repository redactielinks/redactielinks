# Werkafspraken

## Nieuwe projecten en features

Start elk nieuw project of elke nieuwe feature met de skill `/grill-me`.
Laat Grill Me het plan eerst scherpstellen, en begin pas met bouwen als de vragen zijn beantwoord.

Stel de vragen van Grill Me altijd als multiple choice:
- Gebruik het AskUserQuestion-tool, met 2 tot 4 opties per vraag en maximaal 4 vragen per aanroep.
- Zet je aanbevolen antwoord als eerste optie met "(Aanbevolen)" achter het label.
- Zet de vraag zelf in de `question`, en de onderbouwing in de `description` van de optie.
- Vragen die van elkaar afhangen gaan naar een latere ronde, zoals de grilling-skill beschrijft.
