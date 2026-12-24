---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Ein Design von Hand schreiben
order: 14
summary: Schreib ein Design als kurze Textdatei, mit deinen Bildern daneben, und füg es zu StealthDeck hinzu.
translated-from: b354943a215e7c2bb87cd81846decd193467c262
---

Ein Design ist eine kurze Textdatei. Wenn du gern tippst, kannst du selbst eins in einem einfachen Texteditor schreiben, etwa im Editor von Windows. Diese Anleitung zeigt dir, wie.

## Wörter, die dir begegnen

- **Datei:** eine einzelne Sache, die auf deinem Computer gespeichert ist, etwa ein Foto oder ein Text. Sie hat einen Namen, etwa `theme.json`.
- **Ordner:** ein Platz auf deinem Computer, der Dateien enthält, wie eine Schublade.
- **JSON:** eine Art, Einstellungen als Text zu schreiben. Namen und Wörter stehen in "Anführungszeichen", nach jedem Namen kommt ein `:`, zwischen zwei Einstellungen ein `,`, und geschweifte Klammern `{ }` halten eine Gruppe von Einstellungen zusammen.

## Schritt 1: Einen Ordner anlegen

1. Leg auf deinem Computer einen neuen Ordner an, zum Beispiel auf dem Desktop. Nenn ihn `My Theme`.
2. Leg darin einen weiteren Ordner namens `pictures` an.
3. Leg dein Hintergrundbild in den Ordner `pictures`, zum Beispiel `sunset.png`.

Dein Ordner sieht jetzt so aus (`theme.json` schreibst du in Schritt 2):

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## Schritt 2: Das Design schreiben

Diese Schritte sind für Windows. Auf einem anderen Computer ist nur der Texteditor anders:

- **Mac**: Öffne **TextEdit** und klick zuerst auf **Format** › **In reinen Text umwandeln**. Schreib das Design, das du unten siehst, und sichere es dann als `theme.json` in deinem Ordner `My Theme`. Wenn TextEdit nach der Endung fragt, klick auf **„.json“ verwenden**.
- **Linux**: Nimm irgendeinen Texteditor und speichere die Datei als `theme.json` in deinem Ordner `My Theme`.

Unter Windows:

1. Öffne den **Editor** von Windows (Notepad).
2. Tipp oder kopiere das kleinste Design:

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   Nur die ersten zwei Zeilen braucht ein Design unbedingt. Alles, was du weglässt, bleibt wie in Deep Space, einem der Designs in StealthDeck. Dieses Design macht nur die Akzente knallig pink.
3. Klick auf **Datei** › **Speichern unter**.
4. Öffne deinen Ordner `My Theme`.
5. Wähle neben „Dateityp“ **Alle Dateien**.
6. Tipp als Dateinamen `theme.json`.
7. Wähle neben „Codierung“ **UTF-8** und klick auf **Speichern**.

## Schritt 3: Zu StealthDeck hinzufügen

1. Klick in StealthDeck links auf **Designs** (im Deck unter **Menü**).
2. Klick auf **Neues Design**, dann auf **Aus Datei hinzufügen**.
3. Öffne deinen Ordner `My Theme`, klick auf `theme.json` und dann auf **Öffnen**. StealthDeck zeigt den Schritt **Prüfen**: den Namen des Designs und alles, was nicht stimmt. Oder zieh statt Schritt 2 und 3 `theme.json` auf das StealthDeck-Fenster und lass los.
4. Klick auf **Zu StealthDeck hinzufügen**. Dein Design ist jetzt in der Liste.

Die Bilder im Ordner neben `theme.json` findet StealthDeck von selbst.

**StealthDeck aus dem Mac App Store** kann das nicht: Apple lässt eine App von dort nur die Dateien öffnen, die du auswählst. Klick im Schritt **Prüfen** neben jedem Bild auf **Wählen …** und wähl das Bild aus.

## Ein ganzes Design, mit einem Bild

Hier ist ein Design mit fast allem. Ändere die Werte, wie du willst.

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

Was die Teile bedeuten:

- **`colours`**: die neun Farben. Lies [Farben ändern](change-the-colours.md).
- **`background`**: was hinter den Kacheln ist. `"file"` ist der Name des Bildes in deinem Design-Ordner: `pictures/sunset.png`. `"darken": 30` macht es 30 % dunkler.
- **`fonts`**: die Schriften. Schreib den Namen einer Schrift genau wie in [Schriften wählen](choose-fonts.md).
- **`tiles`**: wie jede Kachel aussieht. `"surface": "solid"` nimmt das Glas weg. `"raised": 6` lässt die Kacheln hervorstehen wie echte Tasten.
- **`buttons`**: Änderungen für die Kacheln, die du drücken kannst. Was in `"on"` steht, gilt nur, solange ein Button an ist.
- **`readings`**: Änderungen für die Kacheln, die nur einen Wert zeigen.
- **`styles`**: benannte Stile, die du einzelnen Buttons unter **Stil** geben kannst.

Jeder Schlüssel, jeder Wert und jeder Bereich steht in [Die Design-Datei, vollständig erklärt](../../themes.md).

## Regeln, die man leicht übersieht

- Schreib `colours` und `colour`, nicht `colors` und `color`.
- Setz ein `,` zwischen zwei Einstellungen, aber nicht nach der letzten in einer Gruppe.
- Nimm gerade Anführungszeichen `"`, keine geschwungenen `„ “`. Der Editor von Windows nimmt gerade; manche Textverarbeitungen nicht, also schreib ein Design nicht in Word.
- Schreib Bilder mit `/` zwischen den Ordnern: `pictures/sunset.png`. Nie eine Webadresse und nie einen Pfad, der mit `C:` oder `/` anfängt.
- Zahlen haben keine Anführungszeichen: `"darken": 30`, nicht `"darken": "30"`.

## Änderungen machen

Um dein Design zu ändern, ändere `theme.json` in deinem Texteditor, speichere es und füg es mit **Aus Datei hinzufügen** noch einmal hinzu. StealthDeck fügt es als neues Design hinzu und setzt „ 2“ hinter den Namen. Lösch das alte mit **Design löschen**.

Oder ändere den Rest per Klick in StealthDeck: Es ist jetzt ein ganz normales Design.

## Eine Hilfe für alle, die Werkzeuge mögen

Kostenlose Editoren wie Visual Studio Code können ein Design prüfen, während du tippst. Sie nutzen dafür die Datei [theme.schema.json](../../theme.schema.json) aus der Dokumentation von StealthDeck. Öffne in Visual Studio Code die Einstellungen, such nach „json schemas“ und verbinde `theme.json` mit dieser Datei. Der Editor unterstreicht dann Fehler und erklärt jede Einstellung, wenn du darauf zeigst.

## Wenn etwas nicht klappt

- **StealthDeck sagt, dass etwas nicht stimmt.** Es nennt das Design, die Stelle und was zu tun ist, etwa `In „Sunset Console“, buttons → on → glow: 60. Möglich ist 0 bis 40.` Berichtige diese Stelle in der Datei, speichere und füg die Datei noch einmal hinzu.
- **StealthDeck sagt, dass die Datei kein Design ist oder dass es sie nicht lesen kann.** Prüf die Kommas, die Anführungszeichen und die geschweiften Klammern. Ein fehlendes `,` oder ein überzähliges `,` vor `}` ist der häufigste Fehler.
- **StealthDeck sagt, dass ein Bild noch fehlt oder dass es die Datei nicht lesen konnte.** Prüf, ob das Bild im Ordner `pictures` ist und ob sein Name in `theme.json` genau gleich ist, auch bei Groß- und Kleinbuchstaben. Oder klick neben dem Bild auf **Wählen …** und wähl es aus: In StealthDeck aus dem Mac App Store geht es nur so.
- **Ich finde theme.json im Dateifenster nicht.** Vielleicht hat der Editor es als `theme.json.txt` gespeichert. Speichere es noch einmal, mit **Alle Dateien** bei „Dateityp“. Auf einem Mac endet der Name vielleicht auf `.txt`: Sichere die Datei noch einmal und klick auf **„.json“ verwenden**.
- **Etwas anderes.** Lies [Wenn etwas nicht klappt](if-something-goes-wrong.md).
