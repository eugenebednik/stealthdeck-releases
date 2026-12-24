---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Wenn sich das Handy nicht verbinden kann
order: 18
summary: Sechs Dinge, die du der Reihe nach prüfst, wenn dein Handy oder Tablet StealthDeck auf deinem Computer nicht findet oder nicht erreicht.
translated-from: b551e6f171cc6464b7fd785233aff11753d7927c
---

Diese Anleitung ist für ein Handy oder Tablet, das sich mit StealthDeck auf deinem Computer verbindet. Wenn du es noch nicht gekoppelt hast, fang an mit [Ein Handy oder Tablet verbinden](connect-a-phone-or-tablet.md). Wenn deins direkt mit dem Spiel verbunden ist, lies [Dein Handy direkt mit dem Spiel verbinden](connect-without-the-pc.md).

Geh sie der Reihe nach durch. Probier es nach jedem Punkt noch einmal auf dem Handy.

1. **Dasselbe Netzwerk.** Handy und Computer müssen im selben Heimnetz sein: nicht in einem Gäste-WLAN und nicht über mobile Daten. Manche Router halten WLAN-Geräte voneinander getrennt. Beim Router heißt das „AP-Isolation“ oder „Client-Isolation“. Schalte es in den Einstellungen des Routers aus. Öffne auf einem iPhone oder iPad auch dessen eigene Einstellungen, such StealthDeck und schau nach, ob **Lokales Netzwerk** an ist.
2. **Teilen ist an.** Klick in StealthDeck auf dem Computer auf **Geräte**. Wenn dort **Teilen einschalten** steht, klick darauf.
3. **Der Computer lässt das Handy herein.** Was du prüfen musst, hängt davon ab, auf welchem Computer StealthDeck läuft:
   - **Windows**: Wenn du das Teilen zum ersten Mal einschaltest, fragt Windows, ob StealthDeck Netzwerke nutzen darf. Erlaub es für **private Netzwerke**. Falls du das Fenster geschlossen hast: Öffne Windows-Sicherheit › Firewall- & Netzwerkschutz › Zugriff von App durch Firewall zulassen, such StealthDeck und setz das Häkchen bei **Privat**. Auch dein Netzwerk muss privat sein, denn in einem öffentlichen blockiert Windows mehr: Öffne Einstellungen › Netzwerk und Internet › WLAN (oder Ethernet) › dein Netzwerk und stell den Netzwerkprofiltyp auf **Privates Netzwerk**.
   - **Mac**: Öffne Systemeinstellungen › Datenschutz & Sicherheit › **Lokales Netzwerk** und schalte StealthDeck ein. Wenn die Firewall des Macs an ist (Systemeinstellungen › Netzwerk › Firewall), erlaub StealthDeck dort eingehende Verbindungen.
   - **Linux**: Hier kommt keine Frage. Wenn dein Computer eine Firewall hat, gib darin den TCP-Port 47820 und den UDP-Port 5353 für dein Heimnetz frei.
4. **Mehr als eine Adresse.** Ein Computer mit WLAN und Kabel, einem VPN oder einer virtuellen Maschine hat mehrere Adressen. Das Handy muss im selben Netzwerk sein wie eine der Adressen, die auf der Seite Geräte unter **Wenn sich ein Handy oder Tablet nicht verbinden kann** stehen. Schalte beim Koppeln jedes VPN aus, am Computer und am Handy.
5. **Gib die Adresse selbst ein.** Wenn du gerade koppelst: Tipp auf dem Handy beim Schritt **Finde deinen Computer** auf **Stattdessen die Adresse des Computers eingeben**. Gib die Adresse ein, die auf der Seite Geräte unter **Wenn sich ein Handy oder Tablet nicht verbinden kann** steht. Ein Handy, das schon gekoppelt ist, sucht eine neue Adresse von selbst. Findet es keine, öffne in der App die Einstellungen. Steht dort unter **Adresse** keine, die auch die Seite Geräte zeigt, tipp auf **GAMING-PC vergessen** (mit dem Namen deines Computers) und kopple neu.
6. **Ein anderes Programm ist im Weg.** StealthDeck nutzt Port 47820, eine nummerierte Tür an deinem Computer für Netzwerkverkehr. Wenn ein anderes Programm ihn schon nutzt, kann StealthDeck das Teilen nicht starten, und sagt dir das. Schließ dieses Programm. War das Teilen schon an, geht es von selbst weiter; wenn nicht, schalte es ein.

## Klappt es immer noch nicht?

Starte den Computer und das Handy neu und versuch es noch einmal. Vielleicht braucht auch dein Router einen Neustart.
