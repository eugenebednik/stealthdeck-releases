---
lang: nl
guides: "StealthDeck-handleidingen"
unofficial: "StealthDeck is onofficieel en onafhankelijk. Het wordt niet onderschreven of ondersteund door Roberts Space Industries of Cloud Imperium Games."
website: https://stealthdeck.app/nl/
title: Je telefoon rechtstreeks met het spel verbinden
order: 19
summary: Gebruik de app op een telefoon of tablet zonder StealthDeck op je computer, stap voor stap, en zie wat zo niet kan.
translated-from: 746471d90d72f6b21d56268967b7dea6d2f763a0
---

De app voor telefoons en tablets kan op twee manieren verbinden:

- **Via StealthDeck op je computer.** Alles werkt, de verbinding is versleuteld, en je typt alleen een code van 6 cijfers. Deze manier raden we aan.
- **Rechtstreeks met het spel.** Je installeert niets op de pc. Je verandert twee instellingen in het spel en typt de wachtwoordzin ervan in de app.

Deze uitleg gaat over de tweede manier. Je kunt altijd van de ene naar de andere wisselen.

## Voordat je begint

Ga met de telefoon in je hand achter je gaming-pc zitten en start Star Citizen. De telefoon en de pc moeten op hetzelfde thuisnetwerk zitten.

**De eigen waarschuwing van het spel.** Deze verbinding is niet versleuteld. Een ander apparaat op je netwerk kan de wachtwoordzin en je telemetrie meelezen en, als Game Telemetry Actions aanstaat, je spel bedienen. Gebruik haar alleen op een netwerk dat je vertrouwt, zoals je Wi-Fi thuis, en nooit op openbare Wi-Fi.

**Eén punt staat nog open.** Volgens de voorwaarden van het spel voor apps als deze blijft je telemetrie op je eigen apparaat en op ‘connected local peripherals’ (verbonden lokale randapparaten). Geen enkel document zegt of een telefoon of tablet op je thuisnetwerk daarbij hoort. Via StealthDeck op je computer praat het spel alleen met die computer.

## Zo stel je het in

De app loopt deze stappen een voor een met je door.

1. Tik in de app op **Rechtstreeks met het spel verbinden**. Lees de waarschuwing en tik dan op **Ik begrijp het, ga verder**.
2. Open in het spel **Options › Comms, FOIP, VR & Head Tracking** (Opties › Communicatie, FOIP, VR en hoofdtracking) en scrol naar het einde van de lijst. Zet **Game Telemetry** op **Yes** (Ja). Wil je ook vanaf de telefoon je spel bedienen? Zet dan ook **Game Telemetry Actions** op **Yes**.
3. Zet in dezelfde lijst **Local Services Access** op **External** (extern). Als Windows het vraagt, laat Star Citizen door de firewall op **privénetwerken**.
4. Typ het adres van de gaming-pc. Zo vind je het op de pc: open Windows-instellingen › Netwerk en internet, klik onder de naam van je netwerk op Eigenschappen en zoek IPv4-adres: vier getallen met punten, zoals `192.168.1.20`. Tik op **Zoek het spel**. Vraagt de telefoon of StealthDeck apparaten in je netwerk mag zoeken, sta dat dan toe.
5. Klik in het spel op **Game Telemetry Passphrase**. Zo kopieer je hem. Plak hem in Kladblok op de pc om hem te lezen en typ hem in de app. De oogknop verbergt wat je typte. Tik op **Verbinden**.
6. Tik op **Toon mijn schermen**.

Vanaf nu verbindt de app vanzelf zodra het spel draait. Ga de spelwereld in en neem plaats in je schip: dan verschijnen je waarden. In het menu van het spel valt er nog niets te zien.

## Zet de knoppen aan

In het begin laat de app alleen de staat van je schip zien, en de knoppen hebben een slotje. Wil je ook je spel bedienen? Tik dan linksboven op het menu. Dat opent de instellingen van de app. Tik daar op **Zet knoppen aan**. Ook in het spel moet **Game Telemetry Actions** op **Yes** staan. Eén tik stuurt het commando dan één keer naar je spel. StealthDeck drukt nooit vanzelf ergens op.

## Wat alleen StealthDeck op je computer kan

De drie weergaven werken ook rechtstreeks met het spel: **Glaspaneel**, **MFD’s** en **Op maat**. Voor deze dingen heb je StealthDeck op je computer nodig:

- Thema's. Rechtstreeks met het spel heeft de app altijd het uiterlijk Matte metal. Ook je eigen looks en achtergronden hebben StealthDeck op je computer nodig.
- Nieuwe schermen, en knoppen met je eigen woorden en pictogrammen. Ook rechtstreeks met het spel kun je op de schermen van de app tegels toevoegen, verplaatsen en groter of kleiner maken.
- Schermen die je apparaten delen. Rechtstreeks met het spel houdt elk apparaat zijn eigen schermen.
- De XENEON EDGE en USB-MFD-frames.

## Als het niet verbindt

| De app zegt | Wat je doet |
|---|---|
| Niets antwoordt op het adres | Controleer of het spel draait, of Game Telemetry op Yes en Local Services Access op External staat, en of de pc dit adres nog heeft: het kan van dag tot dag veranderen. De telefoon mag niet op een gastnetwerk zitten. Windows moet Star Citizen op privénetwerken door de firewall laten. |
| Er antwoordt iets, maar het is niet het spel | Een ander programma gebruikt dat adres. Controleer de vier getallen. Heb je de poort in het spel veranderd? Voeg hem dan toe, zoals in `192.168.1.20:3000`. |
| Het spel heeft de wachtwoordzin niet aangenomen | Misschien heeft het spel een nieuwe gemaakt. Klik in het spel opnieuw op **Game Telemetry Passphrase** en typ de nieuwe. De app probeert een geweigerde nooit twee keer. |
| StealthDeck mag niet op je lokale netwerk | Tik op **Open Instellingen**, sta het toe voor StealthDeck en kom dan terug naar de app. |

## Veranderen of stoppen

Open in de app de instellingen en ga naar **Hoe dit apparaat verbindt**:

- **Verander het adres**, als de pc een nieuw adres heeft.
- **Typ een nieuwe wachtwoordzin**, nadat je in het spel een nieuwe hebt gemaakt.
- **Liever StealthDeck op mijn computer gebruiken**. Het apparaat vergeet dan de wachtwoordzin van het spel.
- **Verbinding met het spel verbreken**. Het apparaat vergeet het adres en de wachtwoordzin. Je schermen blijven. Je ziet dit alleen op een apparaat dat niet aan een computer is gekoppeld.

StealthDeck bewaart de wachtwoordzin in de beveiligde opslag van het apparaat en stuurt hem alleen naar het spel. Een reservekopie van de telefoon neemt hem nooit mee naar een ander apparaat.
