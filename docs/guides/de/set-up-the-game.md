---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Das Spiel einrichten
order: 1
summary: Schalte im Spiel ein, was StealthDeck braucht, egal ob es auf deinem Gaming-PC oder auf einem anderen Computer läuft.
translated-from: 310b4504c904b2d7ca988887b50e032a2bf2a842
---

StealthDeck liest, was Star Citizen ihm über dein Schiff und deine Figur sagt, und löst Steuerbefehle im Spiel aus, wenn du einen Button drückst. Das Spiel tut das nur, wenn du es einschaltest. Alle Einstellungen dafür sind an einer Stelle im Spiel.

Beim ersten Start von StealthDeck geht ein Einrichtungsassistent diese Schritte einzeln mit dir durch und prüft jeden. Er fragt auch, ob StealthDeck dich laut warnen darf: siehe [Sprachwarnungen](voice-warnings.md). Im Assistenten und später in den Einstellungen zeigt **Ohne das Spiel ausprobieren** StealthDeck mit erfundenen Werten; an ein Spiel wird nichts gesendet. Um den Assistenten noch einmal zu durchlaufen: **Einstellungen › Einrichtungsprüfungen › Einrichtung wiederholen**.

## Die Einstellungen im Spiel

Starte auf dem Gaming-PC Star Citizen und öffne **Options › Comms, FOIP, VR & Head Tracking** (Optionen › Kommunikation, FOIP, VR und Kopfverfolgung). Scroll bis ans Ende der Liste.

1. **Game Telemetry: Yes** (Telemetrie des Spiels: Ja). Das braucht StealthDeck für alles. Das Spiel erstellt dann eine Passphrase, die StealthDeck auf demselben PC von selbst findet.
2. **Game Telemetry Actions: Yes** (Aktionen über die Telemetrie: Ja). Nötig für Buttons, die etwas im Spiel auslösen, etwa das Fahrwerk oder die Lichter. Anfangs ist es aus. Ohne diese Einstellung zeigt StealthDeck trotzdem deine Werte, aber seine Buttons können nichts auslösen.
3. **Local Services Access: External** (Zugriff auf lokale Dienste: extern). Nur, wenn StealthDeck auf einem anderen Computer läuft, etwa einem Mac oder einem Laptop, oder wenn du [dein Handy direkt mit dem Spiel verbindest](connect-without-the-pc.md). Sonst lass es auf Local Only (nur lokal).

Lade dann in die Spielwelt und setz dich in dein Schiff: Dann erscheinen deine Werte. Im Menü des Spiels und auf seinen Ladebildschirmen gibt es noch nichts zu sehen.

## StealthDeck prüft alles ständig

Einstellungen › Einrichtungsprüfungen zeigt jede Prüfung, und eine Leiste oben im Fenster sagt dir, wenn eine fehlschlägt, und nennt das Eine, was zu tun ist. Wenn StealthDeck im Hintergrund läuft, sagt es dir das einmal mit einer Systembenachrichtigung (abschalten kannst du das unter Einstellungen › Benachrichtigungen). Ein geschlossenes Spiel ist kein Grund dafür: Das zeigt nur die Leiste.

Deine Handys und Tablets zeigen dieselbe Warnung oben auf ihrem Bildschirm. Sie verschwindet von selbst, sobald die Prüfung klappt. Ein kleines Schloss auf ihren Buttons heißt, dass sie noch nichts auslösen: Tipp auf einen davon, dann erfährst du, warum.

Solange eine Prüfung fehlschlägt, sagt das auch ihr Titel, zum Beispiel „Das Spiel antwortet nicht“.

| Prüfung | Wenn sie fehlschlägt |
|---|---|
| Das Spiel antwortet | Das Spiel läuft nicht, Game Telemetry ist aus, oder (von einem anderen Computer aus) Local Services Access steht auf Local Only oder die Firewall blockiert es. |
| Das Spiel nimmt die Passphrase an | Die Passphrase hat sich geändert, zum Beispiel nach Regenerate (neu erzeugen) im Spiel. Auf dem Gaming-PC übernimmt StealthDeck die neue von selbst; auf einem anderen Computer gib sie neu ein. |
| Buttons können Steuerbefehle auslösen | Zeigt „Noch nicht bestätigt“, bis du zum ersten Mal einen Button drückst: Das Spiel sagt nicht, ob Game Telemetry Actions an ist. Es funktioniert, sobald das Spiel einen Steuerbefehl ausführt. |
| Handys und Tablets können sich verbinden | Das Teilen ist aus, obwohl Handys oder Tablets gekoppelt sind: Schalte es unter Geräte ein. Oder dieser Computer hat kein Heimnetz, oder ein anderes Programm nutzt den Port von StealthDeck: Lies [Wenn sich das Handy nicht verbinden kann](phone-cannot-connect.md). |

StealthDeck drückt nie etwas, um das herauszufinden: Es schaut nur auf das, was das Spiel ohnehin schon sagt.

## StealthDeck auf einem anderen Computer

StealthDeck kann auf einem anderen Computer in deinem Heimnetz laufen, etwa einem Mac, einem Linux-PC oder einem Laptop, und das Spiel auf dem Gaming-PC lesen.

1. Stell auf dem Gaming-PC die drei Einstellungen oben ein, mit **Local Services Access: External**.
2. Wenn Windows fragt, lass Star Citizen in **privaten** Netzwerken durch die Firewall. Falls du die Frage verpasst hast: Windows-Sicherheit › Firewall- & Netzwerkschutz › Zugriff von App durch Firewall zulassen › Star Citizen › Privat.
3. Öffne in StealthDeck auf dem anderen Computer **Einstellungen › Wo das Spiel läuft**. Wenn es fragt, wähle **Auf einem anderen Computer in meinem Heimnetz** (ein Mac fragt nicht: Dort kann das Spiel nicht laufen). Gib den Namen oder die Adresse des Gaming-PCs ein (etwa `GAMING-PC` oder `192.168.1.20`) und klick auf **Diese Adresse verwenden**. So findest du die Adresse auf dem Gaming-PC: Öffne die Windows-Einstellungen › Netzwerk und Internet, klick unter dem Namen deines Netzwerks auf Eigenschaften und such IPv4-Adresse: vier Zahlen mit Punkten. Der Port ist 2942, außer du hast ihn im Spiel geändert; dann häng ihn an, wie in `192.168.1.20:3000`. StealthDeck prüft sofort, ob der Gaming-PC dort antwortet.
4. Gib die Passphrase des Spiels einmal ein: Im Spiel kopiert der Button **Game Telemetry Passphrase** sie, aber nur auf dem Gaming-PC. Um sie zu lesen, füge sie dort in den Editor ein (Speichern ist nicht nötig) und tipp sie dann in StealthDeck ein. Der Augen-Button neben dem Feld zeigt, was du eingegeben hast. StealthDeck bewahrt sie im Schlüsselspeicher dieses Computers auf (auf einem Mac im Schlüsselbund).

**Auf einem Mac** fragt macOS einmal, ob StealthDeck nach Geräten in lokalen Netzwerken suchen darf. Klick auf **Erlauben**: So erreicht StealthDeck den Gaming-PC und deine Handys und Tablets. Falls du auf „Nicht erlauben“ geklickt hast, öffne **Systemeinstellungen › Datenschutz & Sicherheit › Lokales Netzwerk** und schalte StealthDeck ein.

StealthDeck liest nur ein Spiel in deinem eigenen Netzwerk: Eine Adresse im Internet lehnt es ab.

**Die Warnung des Spiels selbst.** Die Verbindung zwischen den beiden Computern ist nicht verschlüsselt. Ein anderes Gerät in deinem Netzwerk könnte die Passphrase und deine Telemetrie mitlesen und, wenn Game Telemetry Actions an ist, Steuerbefehle in deinem Spiel auslösen. Nutze das nur in einem Netzwerk, dem du vertraust, etwa deinem WLAN zu Hause, und nie in einem öffentlichen WLAN.

## Unter Linux

Star Citizen ist für Windows gemacht. Manche spielen es unter Linux mit Wine oder Proton. Der Hersteller des Spiels sagt zu beiden nichts. Eine neue Version des Spiels kann also ändern, wie gut das klappt.

**Das Spiel läuft auf diesem Linux-Computer.** Wähle **Auf diesem Computer** und lass **Local Services Access** auf Local Only. Starte das Spiel: StealthDeck findet es, während es läuft, und liest die Passphrase aus den Einstellungen des Spiels.

**Das Spiel läuft auf einem anderen Computer.** Folge „StealthDeck auf einem anderen Computer“ weiter oben. Wenn auf dem Computer mit dem Spiel auch Linux läuft und er eine Firewall hat, gib dort den TCP-Port 2942 für dein Heimnetz frei.

**Wo die Passphrase bleibt.** Wenn du die Passphrase eingibst, bewahrt StealthDeck sie im Schlüsselbund deines Systems auf, etwa GNOME Keyring oder KWallet. Gibt es keinen oder bleibt er gesperrt, sagt StealthDeck das und fragt bei jedem Start nach der Passphrase. In eine Datei schreibt es sie nie.
