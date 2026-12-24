---
lang: nl
guides: "StealthDeck-handleidingen"
unofficial: "StealthDeck is onofficieel en onafhankelijk. Het wordt niet onderschreven of ondersteund door Roberts Space Industries of Cloud Imperium Games."
website: https://stealthdeck.app/nl/
title: Zelf een thema schrijven
order: 14
summary: Schrijf een thema als een kort tekstbestand met je afbeeldingen ernaast, en voeg het toe aan StealthDeck.
translated-from: b354943a215e7c2bb87cd81846decd193467c262
---

Een thema is een kort tekstbestand. Typ je graag, dan kun je er zelf een schrijven in een eenvoudige teksteditor, zoals Kladblok in Windows. Deze handleiding laat zien hoe.

## Woorden die je tegenkomt

- **Bestand:** één ding dat op je computer is opgeslagen, zoals een foto of een tekst. Het heeft een naam, zoals `theme.json`.
- **Map:** een plek op je computer waar bestanden in zitten, zoals een la.
- **JSON:** een manier om instellingen als tekst te schrijven. Namen en woorden staan tussen "aanhalingstekens", na elke naam komt een `:`, tussen twee instellingen komt een `,`, en accolades `{ }` houden een groep instellingen bij elkaar.

## Stap 1: Een map maken

1. Maak op je computer een nieuwe map, bijvoorbeeld op je bureaublad. Noem hem `My Theme`.
2. Maak daarin nog een map met de naam `pictures`.
3. Zet je achtergrondafbeelding in de map `pictures`, bijvoorbeeld `sunset.png`.

Je map ziet er nu zo uit (`theme.json` schrijf je in stap 2):

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## Stap 2: Het thema schrijven

Deze stappen zijn voor Windows. Op een andere computer is alleen de teksteditor anders:

- **Mac**: open **Teksteditor** en klik eerst op **Opmaak** › **Converteer naar platte tekst**. Typ het thema dat je hieronder ziet en bewaar het als `theme.json` in je map `My Theme`. Vraagt Teksteditor welke extensie je wilt gebruiken, klik dan op **Gebruik '.json'**.
- **Linux**: gebruik een teksteditor naar keuze en sla het bestand op als `theme.json` in je map `My Theme`.

In Windows:

1. Open **Kladblok**.
2. Typ of kopieer het kleinste thema:

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   De eerste twee regels zijn de enige die een thema nodig heeft. Alles wat je weglaat, blijft zoals in Deep Space, een van de thema's in StealthDeck. Dit thema maakt alleen de accenten felroze.
3. Klik op **Bestand** › **Opslaan als**.
4. Open je map `My Theme`.
5. Kies naast ‘Opslaan als’ (het bestandstype) voor **Alle bestanden**.
6. Typ `theme.json` als bestandsnaam.
7. Kies naast ‘Codering’ voor **UTF-8** en klik op **Opslaan**.

## Stap 3: Aan StealthDeck toevoegen

1. Klik in StealthDeck links op **Thema's** (op het Deck onder **Menu**).
2. Klik op **Nieuw thema** en dan op **Uit bestand toevoegen**.
3. Open je map `My Theme`, klik op `theme.json` en klik op **Openen**. StealthDeck toont de stap **Controleren**: de naam van het thema, en alles wat er mis is. Of sleep in plaats van stap 2 en 3 `theme.json` op het venster van StealthDeck en laat los.
4. Klik op **Toevoegen aan StealthDeck**. Je thema staat nu in de lijst.

StealthDeck vindt de afbeeldingen in de map naast `theme.json` vanzelf.

**StealthDeck uit de Mac App Store** kan dat niet: Apple laat een app die daarvandaan komt alleen de bestanden openen die je zelf kiest. Klik in de stap **Controleren** naast elke afbeelding op **Kiezen…** en kies de afbeelding.

## Een volledig thema, met een afbeelding

Hier is een thema met bijna alles. Verander de waarden naar je smaak.

```json
{
  "stealthdeck": "theme",
  "version": 1,
  "name": "Sunset Console",
  "author": "Your name",
  "about": "Raised buttons that glow pink, on my own sunset photo.",
  "colours": {
    "accent": "#FF3EA5",
    "on": "#3DF2A0",
    "off": "#FF7A93",
    "moving": "#5CD3FF",
    "caution": "#FFD23F",
    "warning": "#FF5A4E",
    "text": "#FFF4E0",
    "dim": "#B8A6D9",
    "ground": "#140A24"
  },
  "background": { "kind": "picture", "file": "pictures/sunset.png", "fit": "fill", "darken": 30 },
  "fonts": { "text": "Press Start 2P", "numbers": "DSEG7", "capitals": true },
  "tiles": {
    "surface": "solid",
    "colour": "#2A1E3F",
    "corners": 4,
    "edge": 2,
    "edgeColour": "#000000",
    "raised": 6,
    "shadow": 0,
    "light": "fill",
    "press": "sink",
    "textSize": "small"
  },
  "buttons": {
    "on": { "colour": "#FF3EA5", "textColour": "#140A24", "glow": 18 },
    "moving": { "colour": "#5CD3FF", "textColour": "#140A24" }
  },
  "readings": { "raised": 0, "surface": "outline", "edgeColour": "#B8A6D9" },
  "styles": {
    "big-red": { "colour": "#C8102E", "on": { "colour": "#FF2A44" }, "corners": 40 }
  }
}
```

Wat de delen betekenen:

- **`colours`**: de negen kleuren. Lees [De kleuren veranderen](change-the-colours.md).
- **`background`**: wat er achter de tegels zit. `"file"` is de naam van de afbeelding in de map van je thema: `pictures/sunset.png`. `"darken": 30` maakt hem 30% donkerder.
- **`fonts`**: de letters. Schrijf de naam van een lettertype precies zoals in [Lettertypen kiezen](choose-fonts.md).
- **`tiles`**: hoe elke tegel eruitziet. `"surface": "solid"` haalt het glas weg. `"raised": 6` laat de tegels omhoogkomen als echte knoppen.
- **`buttons`**: wijzigingen voor de tegels die je kunt indrukken. Wat binnen `"on"` staat, geldt alleen zolang een knop aan is.
- **`readings`**: wijzigingen voor de tegels die alleen een waarde tonen.
- **`styles`**: looks met een naam, die je onder **Stijl** aan losse knoppen kunt geven.

Elke sleutel, elke waarde en elke grens staat in [Het themabestand, volledig](../../themes.md).

## Regels die je makkelijk vergeet

- Schrijf `colours` en `colour`, niet `colors` en `color`.
- Zet een `,` tussen twee instellingen, maar niet na de laatste in een groep.
- Gebruik rechte aanhalingstekens `"`, geen gekrulde `“ ”`. Kladblok gebruikt rechte; sommige tekstverwerkers niet, dus schrijf een thema niet in Word.
- Schrijf afbeeldingen met `/` tussen mappen: `pictures/sunset.png`. Nooit een webadres, en nooit een pad dat begint met `C:` of `/`.
- Getallen hebben geen aanhalingstekens: `"darken": 30`, niet `"darken": "30"`.

## Wijzigingen maken

Wil je je thema veranderen, verander dan `theme.json` in je teksteditor, sla het op en voeg het opnieuw toe met **Uit bestand toevoegen**. StealthDeck voegt het toe als nieuw thema en zet ‘ 2’ achter de naam. Verwijder het oude met **Thema verwijderen**.

Of verander de rest met klikken in StealthDeck: het is nu een gewoon thema.

## Hulp voor wie van gereedschap houdt

Gratis editors zoals Visual Studio Code kunnen een thema controleren terwijl je typt. Ze gebruiken het bestand [theme.schema.json](../../theme.schema.json) uit de documentatie van StealthDeck. Open in Visual Studio Code de instellingen, zoek op ‘json schemas’ en koppel `theme.json` aan dat bestand. De editor onderstreept dan fouten en legt elke instelling uit als je ernaar wijst.

## Als er iets misgaat

- **StealthDeck zegt dat er iets mis is.** Het noemt het thema, de plek en wat je moet doen, zoals `In ‘Sunset Console’, buttons → on → glow: 60. Het kan 0 tot 40 zijn.` Herstel die plek in het bestand, sla op en voeg het bestand opnieuw toe.
- **StealthDeck zegt dat het bestand geen thema is, of kan het niet lezen.** Controleer de komma's, de aanhalingstekens en de accolades. Een ontbrekende `,` of een `,` te veel voor `}` is de meest voorkomende fout.
- **StealthDeck zegt dat een afbeelding nog ontbreekt, of dat het die niet kon lezen.** Controleer of de afbeelding in de map `pictures` staat, en of de naam in `theme.json` precies hetzelfde is, ook de hoofdletters. Of klik naast de afbeelding op **Kiezen…** en kies de afbeelding: in StealthDeck uit de Mac App Store kan het alleen zo.
- **Ik kan theme.json niet vinden in het bestandsvenster.** Misschien heeft Kladblok het opgeslagen als `theme.json.txt`. Sla het opnieuw op met ‘Opslaan als’ (het bestandstype) op **Alle bestanden**. Op een Mac eindigt de naam misschien op `.txt`: bewaar het bestand opnieuw en klik op **Gebruik '.json'**.
- **Iets anders.** Lees [Als er iets misgaat](if-something-goes-wrong.md).
