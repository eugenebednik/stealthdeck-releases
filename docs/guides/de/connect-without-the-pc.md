---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Dein Handy direkt mit dem Spiel verbinden
order: 19
summary: Nutze die App auf Handy oder Tablet ohne StealthDeck auf deinem Computer, Schritt für Schritt, und sieh, was auf diesem Weg nicht geht.
translated-from: 746471d90d72f6b21d56268967b7dea6d2f763a0
---

Die App für Handys und Tablets kann sich auf zwei Wegen verbinden:

- **Über StealthDeck auf deinem Computer.** Alles funktioniert, die Verbindung ist verschlüsselt, und du gibst nur einen 6-stelligen Code ein. Diesen Weg empfehlen wir.
- **Direkt mit dem Spiel.** Du installierst nichts auf dem PC. Du änderst zwei Einstellungen im Spiel und gibst seine Passphrase in der App ein.

In dieser Anleitung geht es um den zweiten Weg. Du kannst jederzeit zwischen beiden wechseln.

## Bevor du anfängst

Setz dich mit dem Handy in der Hand an deinen Gaming-PC und starte Star Citizen. Handy und PC müssen im selben Heimnetz sein.

**Die Warnung des Spiels selbst.** Diese Verbindung ist nicht verschlüsselt. Ein anderes Gerät in deinem Netzwerk könnte die Passphrase und deine Telemetrie mitlesen und, wenn Game Telemetry Actions an ist, in deinem Spiel Steuerbefehle auslösen. Nutze sie nur in einem Netzwerk, dem du vertraust, etwa deinem WLAN zu Hause, und nie in einem öffentlichen WLAN.

**Ein Punkt ist offen.** Nach den Bedingungen des Spiels für Apps wie diese bleibt deine Telemetrie auf deinem eigenen Gerät und auf „connected local peripherals“ (verbundenen lokalen Geräten). Kein Dokument sagt, ob ein Handy oder Tablet in deinem Heimnetz dazugehört. Über StealthDeck auf deinem Computer spricht das Spiel nur mit diesem Computer.

## So richtest du es ein

Die App geht diese Schritte einzeln mit dir durch.

1. Tippe in der App auf **Direkt mit dem Spiel verbinden**. Lies die Warnung und tippe dann auf **Verstanden, weiter**.
2. Öffne im Spiel **Options › Comms, FOIP, VR & Head Tracking** (Optionen › Kommunikation, FOIP, VR und Kopfverfolgung) und scroll bis ans Ende der Liste. Stell **Game Telemetry** auf **Yes** (Ja). Um auch vom Handy aus Steuerbefehle auszulösen, stell zusätzlich **Game Telemetry Actions** auf **Yes**.
3. Stell in derselben Liste **Local Services Access** auf **External** (extern). Wenn Windows fragt, lass Star Citizen in **privaten** Netzwerken durch die Firewall.
4. Gib die Adresse des Gaming-PCs ein. So findest du sie auf dem PC: Öffne die Windows-Einstellungen › Netzwerk und Internet, klick unter dem Namen deines Netzwerks auf Eigenschaften und such IPv4-Adresse: vier Zahlen mit Punkten, zum Beispiel `192.168.1.20`. Tippe auf **Spiel suchen**. Wenn das Handy fragt, ob StealthDeck Geräte in deinem Netzwerk finden darf, erlaube es.
5. Klick im Spiel auf **Game Telemetry Passphrase**. Das kopiert sie. Füg sie auf dem PC im Editor ein, um sie zu lesen, und gib sie in der App ein. Die Augen-Taste verbirgt, was du eingegeben hast. Tippe auf **Verbinden**.
6. Tippe auf **Meine Bildschirme zeigen**.

Ab jetzt verbindet sich die App von selbst, sobald das Spiel läuft. Lade in die Spielwelt und setz dich in dein Schiff: Dann erscheinen deine Werte. Im Menü des Spiels gibt es noch nichts zu sehen.

## Buttons einschalten

Anfangs zeigt die App nur den Zustand deines Schiffs, und ihre Buttons haben ein kleines Schloss. Um auch Steuerbefehle auszulösen, tipp oben links auf das Menü. Es öffnet die Einstellungen der App. Tipp dort auf **Buttons einschalten**. Auch im Spiel muss **Game Telemetry Actions** auf **Yes** stehen. Einmal tippen löst dann den Steuerbefehl in deinem Spiel einmal aus. StealthDeck drückt nie etwas von selbst.

## Was nur StealthDeck auf deinem Computer kann

Die drei Decks gehen auch direkt mit dem Spiel: **Glaspanel**, **MFDs** und **Individuell**. Für diese Dinge brauchst du StealthDeck auf deinem Computer:

- Designs. Direkt mit dem Spiel hat die App immer das Aussehen Matte metal. Auch eigene Looks und Hintergründe brauchen StealthDeck auf deinem Computer.
- Neue Bildschirme und Buttons mit eigenen Wörtern und Symbolen. Auch direkt mit dem Spiel kannst du auf den Bildschirmen der App Kacheln hinzufügen, verschieben und in der Größe ändern.
- Bildschirme, die deine Geräte gemeinsam nutzen. Direkt mit dem Spiel behält jedes Gerät seine eigenen.
- Der XENEON EDGE und USB-MFD-Rahmen.

## Wenn es sich nicht verbindet

| Die App sagt | Was zu tun ist |
|---|---|
| Unter der Adresse antwortet nichts | Prüf, ob das Spiel läuft, ob Game Telemetry auf Yes und Local Services Access auf External steht und ob der PC noch diese Adresse hat: Sie kann sich von Tag zu Tag ändern. Das Handy darf nicht in einem Gast-WLAN sein. Windows muss Star Citizen in privaten Netzwerken durch die Firewall lassen. |
| Etwas antwortet, aber es ist nicht das Spiel | Ein anderes Programm nutzt diese Adresse. Prüf die vier Zahlen. Wenn du den Port im Spiel geändert hast, häng ihn an, wie in `192.168.1.20:3000`. |
| Das Spiel hat die Passphrase nicht angenommen | Vielleicht hat das Spiel eine neue erstellt. Klick im Spiel noch einmal auf **Game Telemetry Passphrase** und gib die neue ein. Die App versucht eine abgelehnte nie ein zweites Mal. |
| StealthDeck darf nicht in dein lokales Netzwerk | Tippe auf **Einstellungen öffnen**, erlaube es für StealthDeck und komm dann in die App zurück. |

## Ändern oder beenden

Öffne in der App die Einstellungen und geh zu **Wie sich dieses Gerät verbindet**:

- **Adresse ändern**, wenn der PC eine neue hat.
- **Neue Passphrase eingeben**, nachdem du im Spiel eine neue erstellt hast.
- **Stattdessen StealthDeck auf meinem Computer verwenden**. Das Gerät vergisst dann die Passphrase des Spiels.
- **Vom Spiel trennen**. Das Gerät vergisst die Adresse und die Passphrase. Deine Bildschirme bleiben. Du siehst das nur auf einem Gerät, das nicht mit einem Computer gekoppelt ist.

StealthDeck bewahrt die Passphrase im sicheren Speicher des Geräts auf und sendet sie nur an das Spiel. Eine Sicherung des Handys nimmt sie nie auf ein anderes Gerät mit.
