---
lang: nl
guides: "StealthDeck-handleidingen"
unofficial: "StealthDeck is onofficieel en onafhankelijk. Het wordt niet onderschreven of ondersteund door Roberts Space Industries of Cloud Imperium Games."
website: https://stealthdeck.app/nl/
title: Een knop ontwerpen
order: 8
summary: Geef één knop een eigen naam, woorden, pictogram en kleuren, een tweede waarde, en kies wat hij verstuurt.
translated-from: 20af81502884d03df8f7297d5c6a49baf311fac8
---

Elke knop van je eigen tegels, bij **Op maat**, kan een eigen look hebben. De knop voor het landingsgestel kan DOWN en UP zeggen, een klein landingsgestel laten zien, rood gloeien, en ook tonen hoe hoog je boven de grond bent.

De look van een knop hoort bij een **indeling**, niet bij een thema. Je ontwerpt knoppen dus op de pagina Indelingen.

## De look van een knop openen

1. Klik links op **Indelingen** (op het Deck: **Op maat**, dan **Tegels toevoegen of weghalen**, dan **Alle indelingen**).
2. Klik op een indeling. Hoort die bij StealthDeck, dan gaat je eerste wijziging naar je eigen kopie ervan, en opent StealthDeck de kopie.
3. Klik op het scherm in het midden van de pagina op de knop die je wilt ontwerpen. Er gaat een paneel open met de naam **Deze knop ontwerpen**.

![Het paneel Deze knop ontwerpen, met de knop voor het landingsgestel gekozen](../images/design-this-button.png)

## Wat je kunt veranderen

Verander alleen wat je wilt. Alles wat je met rust laat, blijft zoals het was.

### Naam

**Naam** is de eigen naam van de knop, zoals ‘Gestel’. Hij mag tot 24 letters lang zijn. Laat hem leeg om de naam van StealthDeck te gebruiken.

### Woorden

**Woorden** is wat de knop in elke stand zegt:

- **Aan**, zoals DOWN voor het landingsgestel.
- **Uit**, zoals UP.
- **Beweegt**, terwijl hij verandert, zoals WAIT.

Elk woord mag tot 12 letters lang zijn. Laat er een leeg om het eigen woord van StealthDeck te houden.

### Pictogram

Een pictogram is een kleine afbeelding op de knop.

- Klik op **Pictogram kiezen** en klik op een van de pictogrammen van StealthDeck, zoals het landingsgestel.
- Of klik op **Mijn eigen afbeelding gebruiken…** en kies een kleine eigen afbeelding. Een eenvoudige vorm op een doorzichtige achtergrond ziet er het best uit, bijvoorbeeld een PNG- of SVG-bestand.

### Tweede waarde

**Tweede waarde** zet een tweede, kleinere waarde op de knop. De knop voor het landingsgestel kan bijvoorbeeld ook je radarhoogte tonen: hoe hoog je boven de grond bent. Klik erop en kies een waarde uit de lijst.

### Stijl

**Stijl** geeft de knop een look met een naam uit het thema van de telefoon, zoals de ronde knop ‘big-red’ in het thema Arcade 84. Heeft het thema van de telefoon geen stijl met die naam, dan ziet de knop er gewoon uit als de andere.

### Eigen kleuren

**Eigen kleuren** geeft deze ene knop zijn eigen kleuren, bijvoorbeeld geel als de verlichting aan is. Deze kleuren gaan voor die van het thema.

### Kleuren bij grenzen

Bij een waarde die een getal is, zoals snelheid, brandstof of romp, zegt **Kleuren bij grenzen** wanneer de tegel oranje wordt en wanneer rood. Typ de grenzen in de eenheid van de waarde zelf, zoals m/s of %:

- **Te laag**: oranje bij of onder een getal, rood bij of onder een lager getal. Voor brandstof of de romp.
- **Te hoog**: oranje bij of boven een getal, rood bij of boven een hoger getal. Voor snelheid of temperatuur.

Laat een vak leeg voor geen grens daar. De tegel toont ook **LAAG** of **HOOG** naast zijn naam, zodat je het zonder de kleur kunt zien.

Een paar waarden hebben al grenzen: die van CIG voor brandstof, gezondheid en zuurstof, en die van StealthDeck voor de romp en de schilden. De vakken tonen ze. Verander ze voor deze ene tegel, of klik op **De grenzen van StealthDeck gebruiken** om terug te gaan. Snelheid en hoogte hebben er geen: die blijven gewoon wit tot je er een typt, want schepen verschillen te veel om één getal voor allemaal te laten passen.

StealthDeck controleert elk vak terwijl je typt. Het vertelt je als iets geen getal is, of als rood vóór oranje zou komen.

### Wat hij verstuurt

**Wat hij verstuurt** is wat er in het spel gebeurt als je op de knop drukt.

- **Eigen actie** is het gewone. De knop doet wat hij toont: die voor het landingsgestel beweegt het landingsgestel.
- Je kunt ook elke andere actie van het spel uit de lijst kiezen, op naam. Dat werkt ook voor acties waar StealthDeck geen waarde voor heeft.
- **Niets (toont alleen)** laat de knop zijn waarde tonen en niets versturen.

De lijst met acties komt uit het spel. Is hij leeg, start dan Star Citizen en laat StealthDeck ermee verbinden.

## Je knoppen zijn veilig

- **Eén druk verstuurt één actie, één keer.** StealthDeck drukt nooit iets vanzelf in: niet na een bepaalde tijd, en niet omdat een waarde verandert.
- **Knoppen staan uit tot jij ze aanzet.** Elke nieuwe telefoon of tablet kan alleen waarden tonen. Wil je dat hij knoppen mag indrukken, klik dan op **Apparaten**, klik op de telefoon en zet **Het spel bedienen** aan.
- **Het spel moet het ook toestaan.** Open in Star Citizen Options › Comms, FOIP, VR & Head Tracking en zet Game Telemetry Actions op Yes.
- **StealthDeck waarschuwt je als een knop iets anders verstuurt dan hij toont.** Bijvoorbeeld: ‘Toont Landingsgestel, verstuurt Buitenverlichting’. Je ziet dat op de knop in de editor, en voordat je een indeling uit een bestand toevoegt. Is dat de bedoeling, dan is het goed. Zo niet, zet **Wat hij verstuurt** dan terug op **Eigen actie**.
- **Een thema kan nooit veranderen wat een knop verstuurt.** Alleen jij kunt dat, hier.
- **Voor knoppen die je niet per ongeluk wilt indrukken,** zet je **Ingedrukt houden om te versturen** aan. De telefoon verstuurt de actie dan pas als je de knop anderhalve seconde ingedrukt houdt. Bij een nieuwe knop die je uit het schip schiet, het schip in nood verlaat, het opblaast of zijn lading loost, staat dit meteen aan.

## Als er iets misgaat

- **Mijn wijziging ging naar een kopie.** De indeling hoort bij StealthDeck, dus die blijft zoals hij is. Je wijziging staat in je eigen kopie, die StealthDeck heeft geopend.
- **Mijn woorden worden afgekapt.** Gebruik kortere woorden, of maak de tegel twee kolommen breed.
- **De knop heeft op mijn telefoon een slotje en doet niets.** De knoppen staan uit voor die telefoon. Klik op **Apparaten**, klik op de telefoon en zet **Het spel bedienen** aan.
- **Ik druk, maar er gebeurt niets in het spel.** Controleer de instelling van het spel: Options › Comms, FOIP, VR & Head Tracking › Game Telemetry Actions: Yes.
- **De stijl is niet te zien.** Het thema van de telefoon heeft geen stijl met die naam. Kies een ander thema voor de telefoon, of voeg de stijl aan zijn thema toe.
- **De lijst van ‘Wat hij verstuurt’ is leeg.** StealthDeck is niet met het spel verbonden. Start Star Citizen en wacht even.
- **Bij een knop staat een waarschuwing.** Hij verstuurt iets anders dan hij toont. Zet **Wat hij verstuurt** op **Eigen actie** als dat niet de bedoeling is.
