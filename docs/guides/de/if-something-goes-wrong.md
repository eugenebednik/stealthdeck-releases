---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Wenn etwas nicht klappt
order: 3
summary: Was du tun kannst, wenn StealthDeck keine Werte zeigt, ein Button nichts tut oder eine Meldung sagt, dass etwas nicht stimmt.
translated-from: 53f4bf16e4f068b8dc0b1fc29f002d5072d02edd
---

Such unten, was du siehst, und lies, was hilft. Die häufigsten Probleme stehen oben.

## StealthDeck zeigt nichts aus dem Spiel

- **Eine Leiste oben sagt, dass etwas nicht stimmt.** Sie nennt den einen Schritt, der hilft, und verschwindet von selbst, sobald es klappt. Deine Handys und Tablets zeigen dieselbe Leiste. Lies [Das Spiel einrichten](set-up-the-game.md).
- **Da steht „Verbunden“, aber es erscheinen keine Werte.** Lade in die Spielwelt und setz dich in dein Schiff: Dann erscheinen deine Werte. Im Menü des Spiels und auf seinen Ladebildschirmen gibt es noch nichts zu sehen.
- **Bis zum letzten Update des Spiels hat es geklappt.** Vielleicht kann diese Version von StealthDeck die neue Version des Spiels nicht lesen. Such nach einer neuen Version von StealthDeck: Klick unter **Einstellungen** auf **Nach Updates suchen**. Gibt es noch keine, sieh in ein paar Tagen wieder nach.
- **Meine eigenen Kacheln sind nicht da.** Sie sind unter **Individuell**. Wähle es oben im Deck oder in der App auf deinem Handy oder Tablet.

## Ein Button tut nichts

- **Im Deck auf deinem Computer.** Seine Buttons sind anfangs aus. Klick oben im Deck auf **Buttons einschalten**. Lies [Das Deck auf deinem Computer](the-deck.md).
- **Auf einem Handy oder Tablet haben die Buttons ein kleines Schloss.** Tipp auf einen davon, dann erfährst du, warum. Bei einem neuen Handy oder Tablet sind die Buttons anfangs aus. Öffne in StealthDeck auf deinem Computer **Geräte**, klick auf das Handy oder Tablet und schalte **Steuerbefehle im Spiel auslösen** ein. Ist es direkt mit dem Spiel verbunden, ist der Schalter in den Einstellungen der App selbst: Lies [Dein Handy direkt mit dem Spiel verbinden](connect-without-the-pc.md).
- **Die Buttons sind an, aber im Spiel passiert nichts.** Öffne in Star Citizen Options › Comms, FOIP, VR & Head Tracking und stell Game Telemetry Actions auf Yes. Bis ein Druck auf einen Button funktioniert hat, steht unter Einstellungen › Einrichtungsprüfungen bei den Buttons „Noch nicht bestätigt“, und in den Einstellungen des Handys auch.
- **Auf dem Button steht HALTEN.** Halt ihn anderthalb Sekunden lang gedrückt. Ein kurzer Druck tut dort mit Absicht nichts.

## Meldungen über eine Design-Datei

Diese erscheinen, wenn du ein Design mit **Neues Design** › **Aus Datei hinzufügen** oder **Design einfügen** hinzufügst. Jede nennt zuerst das Design, dann die Stelle in der Datei. Die Pfeile `→` zeigen den Weg zu dieser Stelle: `buttons → on → glow` heißt zum Beispiel „in buttons, darin in on, der Wert glow“.

### Eine Zahl ist zu groß oder zu klein

`In „Arcade 84“, buttons → on → glow: 60. Möglich ist 0 bis 40.`

**Was es bedeutet:** Die Zahl liegt außerhalb dessen, was StealthDeck zeichnen kann. **Was du tust:** Ändere sie auf eine Zahl in dem Bereich, den die Meldung nennt. Zahlen sind ganze Zahlen, ohne Anführungszeichen.

| Einstellung | Von | Bis |
|---|---|---|
| `corners` | 0 (eckig) | 40 (ganz rund) |
| `edge` | 0 | 8 |
| `raised` | 0 (flach) | 10 |
| `shadow` | 0 | 40 |
| `glow` | 0 | 40 |
| `darken` | 0 | 90 |
| `blur` | 0 | 40 |

### Eine Farbe, die StealthDeck nicht kennt

`In „Arcade 84“, colours → accent: "neon pink". Das ist keine Farbe, die StealthDeck kennt. Schreib sie so: #FF3EA5.`

**Was es bedeutet:** Farben schreibst du als Code oder mit einem der Farbnamen des Webs. **Was du tust:** Schreib ein `#` und sechs Ziffern oder Buchstaben von A bis F, etwa `#FF3EA5`. Englische Farbnamen wie `"hotpink"` oder `"black"` gehen auch. Lies [Farben ändern](change-the-colours.md).

### Eine Webadresse

`In „Arcade 84“, background → file: "https://…". StealthDeck lädt nie etwas herunter: Leg das Bild in den Ordner des Designs und schreib seinen Namen, etwa "pictures/sunset.png".`

**Was es bedeutet:** Ein Design bringt StealthDeck nie dazu, etwas aus dem Internet zu holen, deshalb kann eine Webadresse nicht funktionieren. **Was du tust:** Lade das Bild selbst herunter (wenn du es nutzen darfst), leg es in den Ordner `pictures` des Designs und schreib seinen Namen: `"pictures/sunset.png"`. Ein Name darf auch nicht mit `/` oder `C:` anfangen und kein `..` enthalten.

### Ein Bild, das noch fehlt

`pictures/sunset-grid.png fehlt noch. Ohne die Datei zeigt das Design stattdessen das Sternenfeld oder das Glas von StealthDeck.`

**Was es bedeutet:** Das Design nennt ein Bild, aber das Bild war nicht dabei. Bei einem Design, das du aus einem KI-Chat eingefügt hast, ist das normal. **Was du tust:** Wähle das Bild, wenn StealthDeck danach fragt. Wenn du es nicht hast, bitte die Person darum, die das Design gemacht hat, oder wähle ein eigenes Bild.

### Ein Wort, das StealthDeck nicht kennt

**Was es bedeutet:** In der Datei steht eine Einstellung, die es in einem Design nicht gibt, oft ein Tippfehler. StealthDeck sagt, welches Wort es ist. **Was du tust:** Vergleich die Schreibweise mit [Die Design-Datei, vollständig erklärt](../../themes.md). Der häufigste Fehler: Schreib `colours` und `colour`, nicht `colors` und `color`. Diesen Hinweis gibt dir StealthDeck auch selbst.

### StealthDeck kann die Datei gar nicht lesen

**Was es bedeutet:** Der Text ist nicht so geschrieben, wie ein Design es sein muss: Oft fehlt ein Komma oder es ist eins zu viel, oder es fehlt ein Anführungszeichen oder eine geschweifte Klammer. **Was du tust:** Schau nahe der Stelle nach, die StealthDeck nennt. Setz ein `,` zwischen zwei Einstellungen, aber nicht nach der letzten in einer Gruppe. Nimm gerade Anführungszeichen `"`. Lies [Ein Design von Hand schreiben](write-a-theme-by-hand.md).

### StealthDeck hat im eingefügten Text kein Design gefunden

**Was es bedeutet:** Im eingefügten Text ist kein Design. **Was du tust:** Kopiere noch einmal die ganze Antwort des KI-Chats, samt dem Kasten mit dem Code. Lies [Ein Design mit einem KI-Chat erstellen](make-a-theme-with-an-ai-chat.md).

## Bilder, Videos und Schriften

| Problem | Was du tust |
|---|---|
| StealthDeck sagt, dass es ein iPhone-Foto (HEIC) nicht lesen kann. | Speichere das Foto zuerst als JPEG. Lies „Fotos von einem iPhone (HEIC)“ in [Ein eigenes Bild oder Video als Hintergrund](background-picture-or-video.md). |
| Das Bild ist zu groß. | Nimm eines mit höchstens 40 MB und höchstens 8192 × 8192 Bildpunkten. |
| Das Video ist zu groß oder zu lang. | Nimm ein MP4-Video mit höchstens 100 MB und höchstens 60 Sekunden. |
| Das Video wird nicht angenommen. | Es muss MP4 sein (H.264 oder HEVC). Viele Video-Apps können als MP4 speichern. |
| Die Schrift wird nicht angenommen. | Es muss eine `.ttf`- oder `.otf`-Datei mit höchstens 30 MB sein. `.woff`-Dateien gehen nicht. |
| StealthDeck löscht ein Bild, Video oder eine Schrift nicht. | Ein Design oder Layout nutzt es noch; StealthDeck sagt, welches. Wähle dort zuerst etwas anderes, dann lösch es. |
| Die Zahlen zeigen seltsame Formen. | DSEG7 hat nur Ziffern. Nutze sie für **Zahlen**, nicht für **Wörter**. |

## Grenzen

StealthDeck hält alles in Größen, die ein Handy gut zeigen kann.

| Was | Grenze |
|---|---|
| Der Name eines Designs oder Layouts | 1 bis 40 Zeichen |
| Wer ein Design gemacht hat (`author`) | bis zu 60 Zeichen |
| Der Satz eines Designs über sich selbst (`about`) | bis zu 200 Zeichen |
| Der eigene Name eines Buttons | bis zu 24 Zeichen |
| Die eigenen Wörter eines Buttons (An, Aus, Wechselt) | je bis zu 12 Zeichen |
| Benannte Stile in einem Design | bis zu 32; ein Name hat 1 bis 24 Kleinbuchstaben, Ziffern und `-` |
| Kacheln in einem Layout | bis zu 48 |
| Layouts (Tabs) auf einem Handy | 1 bis 5 |
| Layouts (Tabs) auf einem Tablet | 1 bis 6 |
| Handys und Tablets, die mit einem Computer gekoppelt sind | bis zu 8. Um ein weiteres zu koppeln, entferne eins unter Geräte. |
| Eine `.stealthdeck`-Datei | bis zu 16 Designs, 16 Layouts, 100 Bilder, Videos und Schriften und zusammen 200 MB |

## Wenn du das Fenster schließt

Unter Windows, und unter Linux, wenn StealthDeck ein Symbol neben der Uhr hat, läuft es für deine Handys und Tablets weiter, nachdem du sein Fenster geschlossen hast. Zum Beenden klick mit der rechten Maustaste auf dieses Symbol (unter Windows steckt es vielleicht hinter dem kleinen Pfeil dort) und wähle **StealthDeck beenden**.

Auf einem Mac läuft es auch weiter. Um das Fenster wieder zu sehen, klick im Dock auf StealthDeck. Zum Beenden klick oben in der Menüleiste auf sein Symbol und wähle **StealthDeck beenden**.

Unter Linux ohne dieses Symbol fragt StealthDeck jedes Mal, wenn du das Fenster schließt: **Weiterlaufen lassen** oder **Beenden**. Um das Fenster wieder zu sehen, wenn es weiterläuft, starte StealthDeck noch einmal.

## Im Design-Editor

- **Meine Änderung ist in einer Kopie gelandet.** Das Design kommt von StealthDeck, also bleibt es, wie es ist. Deine Änderung ist in deiner eigenen Kopie, die StealthDeck geöffnet hat.
- **StealthDeck sagt, dass „an“ und „wechselt“ sich zu ähnlich sehen.** Wähle für das Wechseln eine Farbe, die sich stärker von der Farbe für an unterscheidet.
- **Die Wörter sind schwer zu lesen.** Mach die Wörter auf einem dunklen Bildschirm heller oder auf einem hellen dunkler. Bei einem Bild dahinter schieb **Abdunkeln** nach rechts.
- **Ein Design, das ich hinzugefügt habe, heißt „Arcade 84 2“.** Ein Design mit diesem Namen war schon da. Nichts wurde ersetzt. Benenn eins davon um, oder lösch das, das du nicht willst.
- **Ein Design wird nicht, wie du willst.** Fang noch einmal mit einem Design an, das funktioniert. Klick auf ein Design von StealthDeck, klick auf **Kopie erstellen** und ändere immer nur eine Sache. So siehst du sofort, welche Änderung das Problem macht.

## Auf der Seite Layouts

- **Auf einem Button steht eine Warnung.** Er sendet etwas anderes, als er zeigt. Wenn du das nicht wolltest, öffne **Diesen Button gestalten** und stell **Was gesendet wird** auf **Standardaktion**.

## Auf dem Handy

Dieser Teil ist für ein Handy oder Tablet, das mit StealthDeck auf deinem Computer gekoppelt ist. Wenn deins direkt mit dem Spiel verbunden ist, lies [Dein Handy direkt mit dem Spiel verbinden](connect-without-the-pc.md).

- **Das Handy zeigt noch das alte Aussehen.** Öffne **Geräte**, klick auf das Handy und prüf sein **Design**. Prüf, ob das Handy verbunden ist.
- **Der Hintergrund bewegt sich nicht.** Öffne in StealthDeck auf deinem Computer **Designs**, klick auf das Design, das dein Handy nutzt, und schalte unter **Hintergrund** den Schalter **Bewegter Hintergrund** ein. Kommt das Design von StealthDeck, landet die Änderung in deiner eigenen Kopie: Öffne **Geräte**, klick auf das Handy und wähle die Kopie als **Design**. Ein Handy, das auf „Bewegung reduzieren“ eingestellt ist, hält den Hintergrund still.
- **Der Akku ist schnell leer.** Schalte an derselben Stelle **Bewegter Hintergrund** aus.
- **Ein Button hat ein kleines Schloss oder tut nichts.** Lies „Ein Button tut nichts“ oben auf dieser Seite.
- **Die App spricht eine andere Sprache, als ich will.** Sie spricht die Sprache von StealthDeck auf deinem Computer. Um nur für dieses Handy eine andere zu wählen, tipp oben links auf das Menü. Es öffnet die Einstellungen. Tipp dann unter **Sprache** auf **Sprache ändern**.
- **Der Stil eines Buttons erscheint nicht.** Das Design des Handys hat keinen Stil mit diesem Namen. Der Button sieht dann aus wie die anderen.
- **Das Handy kann sich gar nicht verbinden.** Lies [Wenn sich das Handy nicht verbinden kann](phone-cannot-connect.md).

## Sprachwarnungen

- **Ich höre nichts.** Lies „Du hörst nichts?“ in [Sprachwarnungen](voice-warnings.md).
- **Es spricht die falsche Sprache.** Der F/A-18-Stil und der F-16-Stil sprechen immer Englisch: Wähle unter **Sprechweise** einen anderen. Die übrigen sprechen die Sprache, die du für StealthDeck gewählt hast.
- **Ich höre jede Warnung doppelt.** Dein Computer und ein Handy sprechen beide. Schalte eins davon aus, auf dem Gerät selbst unter **Einstellungen › Sprachwarnungen**.

## Die Problemdatei

Wenn in StealthDeck etwas schiefgeht, schreibt es eine Zeile darüber in eine kleine Textdatei, `stealthdeck-problems.txt`. Um die Datei zu sehen, öffne diese Seite in StealthDeck, unter **Hilfe**, und klick am Ende auf **Problemdatei zeigen**. Der Ordner mit der Datei öffnet sich.

- **Was darin steht.** Wann etwas schiefging und in welchem Teil von StealthDeck. Nichts aus dem Spiel kommt hinein, nichts, was du getippt hast, und auch keine Passphrase, keine Namen und keine Adressen.
- **Wer sie sieht.** Nur du. Die Datei bleibt auf deinem Computer, und StealthDeck schickt sie nie weg. Wenn dir jemand bei einem Problem hilft, kannst du sie ihm zeigen, wenn du magst.
- **Wie groß sie wird.** Sie bleibt klein: Die ältesten Zeilen verschwinden von selbst. Du kannst die Datei auch jederzeit löschen.
