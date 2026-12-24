---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Einen Button gestalten
order: 8
summary: Gib einem Button einen eigenen Namen, eigene Wörter, ein Symbol, Farben und einen zweiten Wert, und wähle, was er sendet.
translated-from: 20af81502884d03df8f7297d5c6a49baf311fac8
---

Jeder Button deiner eigenen Kacheln, unter **Individuell**, kann sein eigenes Aussehen haben. Der Button für das Fahrwerk kann DOWN und UP sagen, ein kleines Fahrwerk zeigen, rot leuchten und dazu deine Höhe über dem Boden zeigen.

Die Gestaltung eines Buttons gehört zu einem **Layout**, nicht zu einem Design. Deshalb gestaltest du Buttons auf der Seite Layouts.

## Die Gestaltung eines Buttons öffnen

1. Klick links auf **Layouts** (im Deck: **Individuell**, dann **Kacheln hinzufügen oder entfernen**, dann **Alle Layouts**).
2. Klick auf ein Layout. Wenn es von StealthDeck kommt, landet deine erste Änderung in deiner eigenen Kopie davon, und StealthDeck öffnet die Kopie.
3. Klick auf dem Bildschirm in der Mitte der Seite auf den Button, den du gestalten willst. Ein Bereich namens **Diesen Button gestalten** öffnet sich.

![Der Bereich Diesen Button gestalten, mit dem gewählten Button für das Fahrwerk](../images/design-this-button.png)

## Was du ändern kannst

Ändere nur, was du willst. Alles, was du nicht anfasst, bleibt, wie es war.

### Name

**Name** ist der eigene Name des Buttons, etwa „Fahrwerk“. Er kann bis zu 24 Buchstaben lang sein. Lass ihn leer, um den Namen von StealthDeck zu nehmen.

### Wörter

**Wörter** sind das, was der Button in jedem Zustand sagt:

- **An**, etwa DOWN beim Fahrwerk.
- **Aus**, etwa UP.
- **Wechselt**, während er sich ändert, etwa WAIT.

Jedes Wort kann bis zu 12 Buchstaben lang sein. Lass eins leer, um das Wort von StealthDeck zu behalten.

### Symbol

Ein Symbol ist ein kleines Bild auf dem Button.

- Klick auf **Symbol wählen** und dann auf eines der Symbole von StealthDeck, etwa das Fahrwerk.
- Oder klick auf **Eigenes Bild verwenden …** und wähle ein kleines eigenes Bild. Am besten geht eine einfache Form auf durchsichtigem Hintergrund, etwa als PNG- oder SVG-Datei.

### Zweiter Wert

**Zweiter Wert** fügt dem Button einen zweiten, kleineren Wert hinzu. Der Button für das Fahrwerk kann zum Beispiel auch deine Radarhöhe zeigen: wie hoch du über dem Boden bist. Klick darauf und wähle einen Wert aus der Liste.

### Stil

**Stil** gibt dem Button ein benanntes Aussehen aus dem Design des Handys, etwa den runden Button „big-red“ im Design Arcade 84. Wenn das Design des Handys keinen Stil mit diesem Namen hat, sieht der Button einfach aus wie die anderen.

### Eigene Farben

**Eigene Farben** gibt diesem einen Button eigene Farben, zum Beispiel Gelb, wenn die Lichter an sind. Diese Farben gehen vor denen des Designs.

### Farbe je nach Wert

Bei einem Wert, der eine Zahl ist, etwa Geschwindigkeit, Treibstoff oder Hülle, legt **Farbe je nach Wert** fest, wann die Kachel gelb und wann sie rot wird. Gib die Grenzen in der Einheit des Werts ein, etwa m/s oder %:

- **Zu niedrig**: Gelb bei oder unter einer Zahl, Rot bei oder unter einer kleineren. Für Treibstoff oder Hülle.
- **Zu hoch**: Gelb bei oder über einer Zahl, Rot bei oder über einer größeren. Für Geschwindigkeit oder Temperatur.

Lass ein Feld leer, wenn es dort keine Grenze geben soll. Die Kachel zeigt neben ihrem Namen auch **NIEDRIG** oder **HOCH**, damit du es auch ohne die Farbe erkennst.

Einige Werte haben schon Grenzen: die von CIG bei Treibstoff, Gesundheit und Sauerstoff und die von StealthDeck bei Hülle und Schilden. Die Felder zeigen sie. Ändere sie für diese eine Kachel, oder klick auf **Grenzen von StealthDeck verwenden**, um zurückzugehen. Geschwindigkeit und Höhe haben keine: Sie bleiben weiß, bis du welche eingibst, denn Schiffe sind zu verschieden, als dass eine Zahl für alle passt.

StealthDeck prüft jedes Feld, während du tippst. Es sagt dir, wenn etwas keine Zahl ist oder wenn Rot vor Gelb käme.

### Was gesendet wird

**Was gesendet wird** ist das, was im Spiel passiert, wenn du den Button drückst.

- **Standardaktion** ist die übliche Wahl. Der Button tut, was er zeigt: Der Button für das Fahrwerk bewegt das Fahrwerk.
- Du kannst auch jede andere Aktion des Spiels nach ihrem Namen aus der Liste wählen. Das geht sogar bei Aktionen, zu denen es in StealthDeck keinen Wert gibt.
- **Nichts (zeigt nur an)** lässt den Button seinen Wert zeigen, ohne etwas zu senden.

Die Liste der Aktionen kommt aus dem Spiel. Wenn sie leer ist, starte Star Citizen und lass StealthDeck sich damit verbinden.

## Deine Buttons bleiben sicher

- **Ein Druck sendet eine Aktion, einmal.** StealthDeck drückt nie etwas von selbst: nicht nach einer Uhr und nicht, weil sich ein Wert geändert hat.
- **Die Buttons sind aus, bis du sie einschaltest.** Jedes neue Handy oder Tablet kann nur Werte zeigen. Damit es Buttons drücken darf, klick auf **Geräte**, klick auf das Handy und schalte **Steuerbefehle im Spiel auslösen** ein.
- **Auch das Spiel muss es erlauben.** Öffne in Star Citizen Options › Comms, FOIP, VR & Head Tracking und stell Game Telemetry Actions auf Yes.
- **StealthDeck warnt dich, wenn ein Button etwas anderes sendet, als er zeigt.** Zum Beispiel: „Zeigt Fahrwerk, sendet Außenlichter“. Du siehst das im Editor auf dem Button und bevor ein Layout aus einer Datei hinzugefügt wird. Wenn du es so wolltest, ist das in Ordnung. Wenn nicht, stell **Was gesendet wird** zurück auf **Standardaktion**.
- **Ein Design kann nie ändern, was ein Button sendet.** Das kannst nur du, hier.
- **Für Buttons, die du nicht aus Versehen drücken willst,** schalte **Zum Senden gedrückt halten** ein. Dann sendet das Handy die Aktion erst, wenn du den Button 1,5 Sekunden gedrückt hältst. Bei einem neuen Button, der dich herausschleudert, das Schiff im Notfall verlässt, es sprengt oder seine Fracht abwirft, ist das von Anfang an an.

## Wenn etwas nicht klappt

- **Meine Änderung ist in einer Kopie gelandet.** Das Layout kommt von StealthDeck, also bleibt es, wie es ist. Deine Änderung ist in deiner eigenen Kopie, die StealthDeck geöffnet hat.
- **Meine Wörter sind abgeschnitten.** Nimm kürzere Wörter, oder mach die Kachel zwei Spalten breit.
- **Der Button hat auf meinem Handy ein kleines Schloss und tut nichts.** Die Buttons sind für dieses Handy aus. Klick auf **Geräte**, klick auf das Handy und schalte **Steuerbefehle im Spiel auslösen** ein.
- **Ich drücke, aber im Spiel passiert nichts.** Prüf die Einstellung im Spiel: Options › Comms, FOIP, VR & Head Tracking › Game Telemetry Actions: Yes.
- **Der Stil erscheint nicht.** Das Design des Handys hat keinen Stil mit diesem Namen. Wähle ein anderes Design für das Handy, oder füg den Stil zu seinem Design hinzu.
- **Die Liste unter „Was gesendet wird“ ist leer.** StealthDeck ist nicht mit dem Spiel verbunden. Starte Star Citizen und warte einen Moment.
- **Ein Button zeigt eine Warnung.** Er sendet etwas anderes, als er zeigt. Stell **Was gesendet wird** auf **Standardaktion**, wenn das nicht dein Plan war.
