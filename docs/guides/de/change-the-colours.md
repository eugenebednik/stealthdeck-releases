---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Farben ändern
order: 4
summary: Wähle deine eigenen Farben für Buttons, die an sind, für die Wörter und für den Bildschirm dahinter.
translated-from: ece5cb6e599dcd94bbdfb96649e153beef6d2898
---

Ein Design hat neun Farben. Jede hat ihre eigene Aufgabe, etwa „Buttons, die an sind“ oder „die Wörter“. Diese Anleitung zeigt dir, wie du sie änderst.

Ein Design ändert deine eigenen Kacheln: Wähle oben im Deck oder in der App **Individuell**, dann siehst du sie. Das Glaspanel und die MFDs behalten ihr eigenes Aussehen.

## Eine Farbe ändern

1. Klick links auf **Designs** (im Deck unter **Menü**).
2. Klick in der Liste auf dein Design. Wenn dort **Von StealthDeck** steht, landet deine erste Änderung in deiner eigenen Kopie davon, und StealthDeck öffnet die Kopie.
3. Such **Farben**. Das ist der erste Teil des Design-Editors. Du siehst die neun Farben. Bei jeder steht, wofür sie ist.
4. Klick auf die Farbe, die du ändern willst. Eine Farbauswahl öffnet sich.
5. Wähle eine neue Farbe. Oder tipp ohne die Farbauswahl einen Farbcode, etwa `#FF3EA5`, in das Feld neben der Farbe. Die Handy-Vorschau auf der Seite ändert sich sofort.
6. Ändere weitere Farben genauso. StealthDeck speichert jede Änderung sofort.

![Der Bereich Farben im Design-Editor, mit neun Farben und wofür jede ist](../images/theme-editor-colours.png)

## Die neun Farben

| In StealthDeck | Was sie färbt | In einer Design-Datei | In Deep Space |
|---|---|---|---|
| **Akzente** | Den gewählten Tab, das Hologramm und den Balken eines Werts ohne Grenzen | `accent` | `#62E3FF` Cyan |
| **Was an ist** | Buttons, die an sind, und Werte innerhalb ihrer Grenzen (auf Metall haben sie die Farbe **Text**) | `on` | `#5BD98F` Grün |
| **Was aus ist** | Das Wort und das Licht von etwas, das aus ist | `off` | `#EE7480` weiches Rot |
| **Was gerade wechselt** | Etwas, das gerade läuft, etwa ein ausfahrendes Fahrwerk oder eine Quantenreise | `moving` | `#7CC4FF` Hellblau |
| **Werte zum Beobachten** | Ein Wert, der seine Warngrenze erreicht hat, etwa Treibstoff unter der Hälfte | `caution` | `#FFC15A` Gelb |
| **Probleme und Gefahr** | Ein Wert, der seine Gefahrengrenze erreicht hat, und Probleme wie „keine Verbindung“ | `warning` | `#FF5C6C` Rot |
| **Text** | Der Haupttext und Werte ohne Grenzen | `text` | `#EEF3FF` Weiß |
| **Namen und Einheiten** | Kachelnamen, Einheiten und Hinweise | `dim` | `#9AA6C0` Graublau |
| **Hinter allem** | Die Farbe hinter allem | `ground` | `#03050C` fast Schwarz |

Die Namen in der dritten Spalte brauchst du nur, wenn du ein Design als Text schreibst. Beim Klicken zeigt StealthDeck stattdessen einfache Wörter.

## Was die Farben dir sagen

In Deep Space und in jedem Design, das diese Farben behält:

- **Grün**: an oder in Ordnung.
- **Rot**: aus oder in Gefahr. Handle jetzt.
- **Gelb**: Behalt es im Auge, etwa Treibstoff unter der Hälfte.
- **Hellblau**: Etwas läuft gerade, etwa ein ausfahrendes Fahrwerk oder ein Quantensprung.
- **Weiß**: ein einfacher Wert, etwa deine Geschwindigkeit. Auf Metall auch eine Zahl innerhalb ihrer Grenzen.

Ein Wert wird an seiner Warngrenze gelb und an seiner Gefahrengrenze rot. Neben seinem Namen erscheint dann das Wort **NIEDRIG** oder **HOCH**, damit du es auch ohne die Farbe erkennst. Die Grenzen kommen aus dem Spiel von CIG (Treibstoff: Gelb bei 50 %, Rot bei 20 %), bei Hülle und Schilden von StealthDeck (Gelb bei 50 %, Rot bei 25 %) oder von dir: Lies [Einen Button gestalten](design-a-button.md), um Grenzen für eine einzelne Kachel festzulegen, etwa ein Tempo, das du nicht überschreiten willst.

Solange die Energie deines Schiffs aus ist, warnt StealthDeck nicht vor 0 % Treibstoff oder Schilden, und es warnt auch nicht vor Schilden, die du im NAV-Modus ausgeschaltet hast.

## Was ist ein Farbcode?

Ein Farbcode ist ein `#` und sechs Ziffern und Buchstaben, etwa `#FF3EA5` (knalliges Pink).

- Die ersten zwei sagen, wie viel Rot, die nächsten zwei, wie viel Grün, und die letzten zwei, wie viel Blau.
- `00` heißt nichts, und `FF` heißt am meisten. `#000000` ist also Schwarz und `#FFFFFF` Weiß.

Ausrechnen musst du sie nicht. Wähle eine Farbe in der Farbauswahl von StealthDeck, oder such im Web nach „Farbwähler“ und kopiere den Code, den er zeigt.

## Tipps für Farben, die funktionieren

- **Wörter müssen gut lesbar sein.** Nimm helle Wörter auf einem dunklen Bildschirm oder dunkle Wörter auf einem hellen. Halt dein Handy auf Armlänge weg: Kannst du die kleinsten Wörter noch lesen?
- **„An“, „aus“ und „wechselt“ müssen verschieden aussehen, genauso „beobachten“ und „Gefahr“.** Wenn zwei davon nah beieinander liegen, kannst du sie nicht auf einen Blick unterscheiden. StealthDeck sagt dir, wenn sich zwei zu ähnlich sehen.
- **Prüf es auch im Dunkeln.** Viele spielen in einem dunklen Zimmer. Sehr helle Farben können blenden.
- **Hast du ein Bild?** StealthDeck kann für dich Farben aus deinem Hintergrundbild wählen. Es lässt Grün, Rot, Gelb und Hellblau, wie sie sind, damit sie weiterhin dasselbe bedeuten. Lies [Ein eigenes Bild oder Video als Hintergrund](background-picture-or-video.md).

## Farben nur für einen Button

Ein einzelner Button kann eigene Farben haben, etwa ein großer roter Button für das Fahrwerk. Lies [Einen Button gestalten](design-a-button.md).

## Wenn etwas nicht klappt

- **Meine Änderung ist in einer Kopie gelandet.** Das Design kommt von StealthDeck, also bleibt es, wie es ist. Deine Änderung ist in deiner eigenen Kopie, die StealthDeck geöffnet hat. Um ihr einen Namen zu geben, klick auf den Stift neben ihrem Namen.
- **StealthDeck nimmt meinen Farbcode nicht an.** Schreib `#` und dann sechs Ziffern oder Buchstaben von A bis F, etwa `#62E3FF`. Keine Leerzeichen.
- **Die Wörter sind schwer zu lesen.** Mach die Farbe **Text** (`text`) auf einem dunklen Bildschirm heller oder auf einem hellen dunkler. Wenn ein Bild hinter den Kacheln ist, schieb **Abdunkeln** nach rechts.
- **Mein Handy zeigt noch die alten Farben.** Öffne **Geräte**, klick auf dein Handy und prüf, ob unter **Design** dieses Design gewählt ist. Wähle auf dem Handy oben **Individuell**.
