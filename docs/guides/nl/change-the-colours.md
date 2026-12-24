---
lang: nl
guides: "StealthDeck-handleidingen"
unofficial: "StealthDeck is onofficieel en onafhankelijk. Het wordt niet onderschreven of ondersteund door Roberts Space Industries of Cloud Imperium Games."
website: https://stealthdeck.app/nl/
title: De kleuren veranderen
order: 4
summary: Kies je eigen kleuren voor knoppen die aan zijn, voor de woorden en voor het scherm erachter.
translated-from: ece5cb6e599dcd94bbdfb96649e153beef6d2898
---

Een thema heeft negen kleuren. Elke kleur heeft een eigen taak, zoals ‘knoppen die aan zijn’ of ‘de woorden’. Deze handleiding laat zien hoe je ze verandert.

Een thema verandert je eigen tegels: kies boven aan het Deck, of in de app, **Op maat** om ze te zien. Het Glaspaneel en de MFD’s houden hun eigen look.

## Een kleur veranderen

1. Klik links op **Thema's** (op het Deck onder **Menu**).
2. Klik in de lijst op je thema. Staat er **Hoort bij StealthDeck**, dan gaat je eerste wijziging naar je eigen kopie ervan, en opent StealthDeck de kopie.
3. Zoek **Kleuren**. Het is het eerste deel van de thema-editor. Je ziet de negen kleuren. Bij elke kleur staat waar hij voor is.
4. Klik op de kleur die je wilt veranderen. Er gaat een kleurkiezer open.
5. Kies een nieuwe kleur. Of typ, zonder de kleurkiezer, een kleurcode zoals `#FF3EA5` in het vak naast de kleur. Het voorbeeld van de telefoon op de pagina verandert meteen.
6. Verander andere kleuren op dezelfde manier. StealthDeck slaat elke wijziging meteen op.

![Het deel Kleuren van de thema-editor, met negen kleuren en waar elke kleur voor is](../images/theme-editor-colours.png)

## De negen kleuren

| In StealthDeck | Wat hij kleurt | In een themabestand | In Deep Space |
|---|---|---|---|
| **Accenten** | Het gekozen tabblad, het hologram en de balk van een waarde zonder grenzen | `accent` | `#62E3FF` cyaan |
| **Dingen die aan zijn** | Knoppen die aan zijn, en waarden binnen hun grenzen (op metaal hebben ze de kleur **Tekst**) | `on` | `#5BD98F` groen |
| **Dingen die uit zijn** | Het woord en het lampje van iets wat uit is | `off` | `#EE7480` zachtrood |
| **Dingen die veranderen** | Iets wat bezig is, zoals het landingsgestel dat omlaag gaat, of een kwantumreis | `moving` | `#7CC4FF` lichtblauw |
| **Waarden om op te letten** | Een waarde voorbij zijn waarschuwingsgrens, zoals brandstof onder de helft | `caution` | `#FFC15A` oranje |
| **Problemen en gevaar** | Een waarde voorbij zijn gevarengrens, en problemen zoals ‘geen verbinding’ | `warning` | `#FF5C6C` rood |
| **Tekst** | De belangrijkste woorden, en waarden zonder grenzen | `text` | `#EEF3FF` wit |
| **Namen en eenheden** | Tegelnamen, eenheden en tips | `dim` | `#9AA6C0` grijsblauw |
| **Achter alles** | De kleur achter alles | `ground` | `#03050C` bijna zwart |

De namen in de derde kolom heb je alleen nodig als je een thema als tekst schrijft. Als je klikt, toont StealthDeck in plaats daarvan gewone woorden.

## Wat de kleuren je vertellen

In Deep Space, en in elk thema dat deze kleuren houdt:

- **Groen**: aan, of in orde.
- **Rood**: uit, of in gevaar. Doe nu iets.
- **Oranje**: iets om op te letten, zoals brandstof onder de helft.
- **Lichtblauw**: er is iets bezig, zoals het landingsgestel dat omlaag gaat of een kwantumsprong.
- **Wit**: een gewone waarde, zoals je snelheid. Op metaal ook een getal binnen zijn grenzen.

Een waarde wordt oranje bij zijn waarschuwingsgrens en rood bij zijn gevarengrens. Naast de naam verschijnt dan het woord **LAAG** of **HOOG**, zodat je het ook zonder de kleur ziet. De grenzen komen uit het spel van CIG (brandstof: oranje bij 50%, rood bij 20%), van StealthDeck voor de romp en de schilden (oranje bij 50%, rood bij 25%), of van jou: lees [Een knop ontwerpen](design-a-button.md) om grenzen voor één tegel in te stellen, zoals een snelheid die je niet wilt overschrijden.

Zolang de energie van je schip uit is, waarschuwt StealthDeck niet voor 0% brandstof of schilden, en ook niet voor schilden die je in de NAV-modus hebt uitgezet.

## Wat is een kleurcode?

Een kleurcode is een `#` en zes cijfers en letters, zoals `#FF3EA5` (felroze).

- De eerste twee zeggen hoeveel rood, de volgende twee hoeveel groen, de laatste twee hoeveel blauw.
- `00` betekent niets en `FF` betekent het meeste. Dus `#000000` is zwart en `#FFFFFF` is wit.

Je hoeft ze niet uit te rekenen. Kies een kleur in de kleurkiezer van StealthDeck, of zoek op het web naar ‘kleurkiezer’ en kopieer de code die je daar ziet.

## Tips voor kleuren die werken

- **Woorden moeten goed leesbaar zijn.** Gebruik lichte woorden op een donker scherm, of donkere woorden op een licht scherm. Houd je telefoon op armlengte: kun je de kleinste woorden nog lezen?
- **‘Aan’, ‘uit’ en ‘verandert’ moeten er anders uitzien, en ‘opletten’ en ‘gevaar’ ook.** Lijken er twee op elkaar, dan zie je het verschil niet in één oogopslag. StealthDeck zegt het je als twee kleuren te veel op elkaar lijken.
- **Kijk ook in het donker.** Veel mensen spelen in een donkere kamer. Heel felle kleuren kunnen verblinden.
- **Heb je een afbeelding?** StealthDeck kan voor jou kleuren uit je achtergrondafbeelding kiezen. Het laat groen, rood, oranje en lichtblauw zoals ze zijn, zodat ze hetzelfde blijven betekenen. Lees [Je eigen afbeelding of video als achtergrond](background-picture-or-video.md).

## Kleuren voor één knop

Een losse knop kan eigen kleuren hebben, zoals een grote rode knop voor het landingsgestel. Lees [Een knop ontwerpen](design-a-button.md).

## Als er iets misgaat

- **Mijn wijziging ging naar een kopie.** Het thema hoort bij StealthDeck, dus het blijft zoals het is. Je wijziging staat in je eigen kopie, die StealthDeck heeft geopend. Wil je die een naam geven, klik dan op het potlood naast de naam.
- **StealthDeck neemt mijn kleurcode niet aan.** Schrijf `#` en dan zes cijfers of letters van A tot F, zoals `#62E3FF`. Geen spaties.
- **De woorden zijn moeilijk te lezen.** Maak de kleur `text` lichter op een donker scherm, of donkerder op een licht scherm. Heb je een afbeelding achter de tegels, schuif **Verdonkeren** dan naar rechts.
- **Mijn telefoon toont nog de oude kleuren.** Open **Apparaten**, klik op je telefoon en controleer of dit thema is gekozen onder **Thema**. Kies op de telefoon bovenaan **Op maat**.
