---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Die MFDs
order: 3
summary: Was die quadratischen Bildschirme eines Kampfjets zeigen, wie du sie anordnest, einem ein eigenes Fenster gibst oder sie mit einem USB-Rahmen drückst.
translated-from: dba1391e5248eea4d1cdfb4957b8afade954fb03
---

MFDs sind die quadratischen Bildschirme mit Tasten rundherum, die du aus Kampfjets kennst. Um sie zu sehen, wähle oben im Deck **MFDs**, auf dem Computer, Handy oder Tablet. Zurück geht es mit **Glaspanel** oder **Individuell**. MFDs können auch über diesen beiden liegen: siehe [Das Glaspanel ändern](change-the-glass-panel.md).

## So funktioniert ein MFD

Jedes MFD ist ein quadratischer Bildschirm mit fünf Buttons an jeder Seite.

- **Die untere Reihe wählt die Seite.** Der letzte Button ist **MENU**, er zeigt alle Seiten.
- **Die Buttons an den anderen Seiten lösen Steuerbefehle aus.** Neben jedem Button steht sein Name, etwa **GEAR** (Fahrwerk), und darunter der Zustand im Spiel, etwa **AUSGEF.** Grün heißt an, Rot heißt aus, Hellblau heißt, dass sich gerade etwas bewegt. **---** in Grau heißt, dass dein Schiff diese Funktion nicht hat oder dass das Spiel sie nicht sendet.
- **Ein Kasten um einen Namen** heißt, dass diese Funktion an ist oder dass diese Seite gezeigt wird.
- **Die zwei Wippen in den Ecken** machen den Bildschirm dunkler oder heller (**BRT**) und die Beschriftung schwächer oder kräftiger (**SYM**).

Steuerbefehle lösen die Tasten nur aus, solange die Buttons an sind: Klick oben im Deck auf **Buttons einschalten**.

Die Seiten:

| Seite | Was sie zeigt | Ihre Buttons |
|---|---|---|
| **FLT** | Kurs, Geschwindigkeit, Höhe, Radarhöhe, Steigrate, G-Kraft, den Steigwinkel und die Drehrate. | GEAR (Fahrwerk), VTOL, CPLD (gekoppelter Flug), CRZ (Tempomat), LIM (Tempolimit) |
| **SYS** | Energie: Kraftwerke, Kühler, Lebenserhaltung, Sensoren, Schwerkraft, Schildemitter. Wasserstofftank, Quantentank und Boost. | ENG, WPN, SHLD (Energie für Triebwerke, Waffen, Schilde), SHIP (Schiffsenergie), LITE (Lichter), DOOR (Türen), LOCK (Schlösser), LAMP (Nachtsicht) |
| **SHLD** | Jede Schildseite und die Hülle. | PWR (Schildenergie) |
| **WPN** | Waffenvorwahl, Master Mode, Waffen bereit, Köder und Störladungen. | GMBL (Gimbal-Sperre), STAG (versetztes Feuer), PREC (Präzisionslinien), PIP (Einzel-Pip), PWR (Waffenenergie) |
| **QT** | Quantenreise: Zustand, Anlauf, Kalibrierung, Ziel, Restzeit, Entfernung und Treibstoff. | keine |
| **IFCS** | Jede Flughilfe, an oder aus. | CPLD, ESP, GSAFE, GCMP (Grav-Kompensation), CRZ, LIM, PROX, STAB, CORE, WIND |
| **BIO** | Deine Gesundheit, Sauerstoff, Hunger, Durst, Puls, Temperaturen, Schwerkraft, Luftdruck und ob du die Luft atmen kannst. | keine |
| **CHK** | Die Einrichtungsprüfungen von StealthDeck. Nur auf dem Computer: Handy und Tablet haben diese Seite nicht. | keine |

Das Spiel sendet keine Nick- oder Rolllage. Deshalb zeigt die Seite FLT den **Steigwinkel** (FPA), berechnet aus deiner Geschwindigkeit und Steigrate, und die **Drehrate**, berechnet daraus, wie schnell sich dein Kurs ändert.

Die Geschwindigkeit erscheint in der Einheit, die du unter **Einstellungen › Einheiten** gewählt hast: m/s, außer du hast km/h oder mph gewählt. Ab 100.000 m/s steht sie in km/s, oder in Meilen pro Sekunde (mi/s), wenn du mph gewählt hast.

**Zwei Looks**: Öffne **Designs** und such unter der Liste **MFDs auf diesem Computer**. **Stealth** ist grau und ruhig, **Grün** sieht aus wie die Bildschirme eines älteren Jets.

## Die Warnleuchten

Über den MFDs sind zehn Warnlichter, die eigenen Warnungen des Spiels: Energie, Waffen, Triebwerke, Schilde, Kühlung, Quantenantrieb, Radar, Abstand, Treffer und Rakete. Ein Licht bleibt dunkel, solange alles in Ordnung ist. Es wird gelb bei einem kleinen Problem und rot bei einem großen. StealthDeck kann sie auch laut ansagen: siehe [Sprachwarnungen](voice-warnings.md).

## Die MFDs anordnen

- **Eines verschieben**: Zieh die Leiste darüber. Ein Rahmen zeigt, wo es landet. Lass es auf einem anderen MFD los, dann tauschen die beiden die Plätze. Oder klick auf die Leiste und nimm die Pfeiltasten.
- **Die Größe ändern**: Klick in der Leiste auf **−** oder **+**, oder zieh die Ecke unten rechts. Die MFDs daneben machen Platz.
- **Eines hinzufügen**: Klick oben rechts auf **MFD hinzufügen**. Das Deck hat Platz für bis zu 8.
- **Eines entfernen**: Klick auf das **×** in seiner Leiste. Es fragt noch einmal nach.
- **Von vorn anfangen**: Klick unten auf **MFDs zurücksetzen**. Dann stehen alle wieder wie am Anfang. Auch die in eigenen Fenstern kommen zurück. Ihre Seiten bleiben. Den Button siehst du, sobald du ein MFD verschoben, seine Größe geändert oder ihm ein eigenes Fenster gegeben hast.

Die MFDs stehen immer sauber ausgerichtet, und keines verdeckt ein anderes. Ein MFD in einem eigenen Fenster lässt auf dem Deck einen leeren Platz: Den verschiebst du genauso. Halt mit den Pfeiltasten die **Umschalttaste**, dann geht es viermal so weit. StealthDeck lässt die MFDs dort, wo du sie hingestellt hast.

## Ein MFD in einem eigenen Fenster

Klick in der Leiste eines MFDs auf den **Pfeil**, dann bekommt es ein eigenes Fenster. Stell das Fenster hin, wo du willst: auf einen anderen Monitor oder neben das Spiel. StealthDeck lässt es dort und öffnet es beim nächsten Mal wieder an dieser Stelle.

Um das MFD wieder dahin zu setzen, wo es herkam, klick oben in seinem Fenster auf **Zurück an seinen Platz**. Du kannst das Fenster auch zurückziehen:

- Es kam vom Deck auf deinem Computer: Zieh es über den leeren Platz, den es dort gelassen hat.
- Es kam von einem zweiten Bildschirm, zum Beispiel dem XENEON EDGE: Zieh es irgendwo auf diesen Bildschirm.

Der Platz leuchtet auf. Lass los, und das MFD ist wieder da. Unter Linux geht es nur mit dem Button.

Klick unten im Deck auf **Fenster und USB-Rahmen**. **MFDs in eigenen Fenstern** zeigt jedes davon:

- **Immer im Vordergrund** hält das Fenster über den anderen, auch über dem Spiel. Das ist am Anfang an.
- Wenn **Immer im Vordergrund** an ist, wähle, was ein Klick darauf tut:
  - **Buttons wirken, das Spiel behält den Fokus**: Seine Buttons wirken, während du spielst. Das Spiel behält Tastatur und Maus. Mit der Maus: Halte die Taste des Spiels für den Mauszeiger, klicke auf einen Button, lass die Taste los. Dann passiert es. Auf einem Touchscreen tippst du einfach.
  - **Nur anzeigen**: Klicks gehen hindurch, zum Spiel dahinter. Um das Fenster wieder zu verschieben, stell zurück auf **Buttons wirken**.
- **Zurückholen** setzt das MFD wieder dahin, wo es herkam. Das Schließen seines Fensters tut dasselbe.

Über dem Spiel erscheinen Fenster nur, wenn es **Borderless** (randlos) oder **Windowed** (im Fenster) läuft, in seinen Grafikeinstellungen. Bei **Fullscreen** (Vollbild) verdeckt das Spiel jedes Fenster. Auf einem Mac bleibt so ein Fenster über deinen anderen Programmen, auf jedem Schreibtisch und auch über Programmen im Vollbild, und ein Klick auf seine Buttons nimmt dem Programm, in dem du gerade bist, nie die Tastatur weg.

Unter Linux bleiben Fenster auf den meisten Desktops im Vordergrund. Wenn deiner das nicht erlaubt, sagt StealthDeck das über der Liste, und auch, was du installieren musst. Ein paar Desktops, die alle Fenster selbst anordnen, etwa Sway, können trotzdem anders entscheiden.

## Ein USB-MFD-Rahmen

Ein USB-MFD-Rahmen, etwa der Thrustmaster MFD Cougar, kann die Tasten eines MFDs im Deck drücken: Seine zwanzig Tasten am Rand drücken die zwanzig rund um das MFD.

1. Schließ den Rahmen an. Wähle im Deck **MFDs**, klick unten auf **Fenster und USB-Rahmen**, dann auf **MFD-Rahmen einrichten**.
2. Drück irgendeine Taste am Rahmen. StealthDeck findet heraus, welcher Rahmen es ist.
3. Wähle das MFD, das er bedient.
4. Drück die Taste oben links am Rahmen, dann die unten rechts, wie die Zeichnung es zeigt. Die meisten Rahmen nummerieren ihre Tasten auf die übliche Weise, dann kennt StealthDeck alle zwanzig. Wenn deiner das nicht tut, lässt StealthDeck jede Taste nacheinander leuchten: Drück sie, oder wähle **Hier keine Taste**.

Eine Taste neben einem MFD wechselt die Seite oder löst den Steuerbefehl aus, genau wie ein Klick darauf. Steuerbefehle löst sie nur aus, solange die Buttons im Deck an sind. Das Spiel behält Tastatur und Maus: Du kannst drücken, während du fliegst. Wenn die Tasten des Rahmens auch in der Steuerung des Spiels belegt sind, lösch die Belegung dort, sonst löst ein Druck zwei Dinge aus. (Steckt der Rahmen an einem anderen Computer als dem mit dem Spiel, etwa an einem Mac, gibt es nichts zu löschen: Das Spiel sieht ihn nicht.)

**Unter Linux** lassen einige Systeme Programme keine Gamecontroller lesen. Das .deb von StealthDeck kümmert sich darum. Reicht das nicht, zeigt der Assistent einen Befehl: Kopier ihn, füg ihn in ein Terminal ein, drück Enter und tipp dein Passwort ein. Von da an darf jeder, der an diesem Computer angemeldet ist, seine Gamecontroller lesen. Der Assistent macht von selbst weiter.

Neben jedem Rahmen wählt **Bedient** ein anderes MFD, **Neu anlernen** lernt seine Tasten noch einmal, und **Entfernen** vergisst ihn.

## Auf deinem Handy oder Tablet

1. Tipp in der StealthDeck-App oben auf **MFDs**.
2. Wähle, welches MFD erscheint. Ein Handy zeigt eines auf einmal; ein Tablet zeigt alle drei nebeneinander, wenn sie passen, sonst zwei.
3. Tipp auf die Buttons am unteren Rand eines MFDs, um die Seite zu wechseln. **MENU** zeigt alle.

Die Buttons neben jedem MFD zeigen den Zustand ihrer Funktion. Steuerbefehle im Spiel lösen sie nur aus, wenn die Buttons für dieses Handy oder Tablet an sind: Schalte sie in StealthDeck auf deinem Computer unter **Geräte** ein. (Ist das Handy [direkt mit dem Spiel](connect-without-the-pc.md) verbunden, schalte sie in den Einstellungen der App ein.) Einmal tippen, ein Steuerbefehl. Wenn die Buttons ein kleines Schloss haben, tipp auf einen davon: Er sagt dir, warum.

**MFDs auf diesem Gerät**, auf demselben Bildschirm, ändert dort ihren Look. Welche MFDs erscheinen, ihre Seiten und ihr Look bleiben auf diesem Handy oder Tablet, unabhängig vom Deck auf deinem Computer.
