---
lang: nl
guides: "StealthDeck-handleidingen"
unofficial: "StealthDeck is onofficieel en onafhankelijk. Het wordt niet onderschreven of ondersteund door Roberts Space Industries of Cloud Imperium Games."
website: https://stealthdeck.app/nl/
title: Als er iets misgaat
order: 3
summary: Wat je kunt doen als StealthDeck geen waarden toont, als een knop niets doet of als een melding zegt dat er iets mis is.
translated-from: 53f4bf16e4f068b8dc0b1fc29f002d5072d02edd
---

Zoek hieronder wat je ziet en wat je kunt doen. De meest voorkomende problemen staan bovenaan.

## StealthDeck toont niets uit het spel

- **Een balk bovenaan zegt dat er iets mis is.** Hij noemt het ene ding dat je moet doen en verdwijnt vanzelf zodra dat werkt. Je telefoons en tablets tonen dezelfde balk. Lees [Het spel instellen](set-up-the-game.md).
- **Er staat ‘Verbonden’, maar er verschijnen geen waarden.** Ga de spelwereld in en neem plaats in je schip: dan verschijnen je waarden. In het menu van het spel en op de laadschermen valt er nog niets te zien.
- **Het werkte tot het spel werd bijgewerkt.** Misschien kan deze versie van StealthDeck de nieuwe versie van het spel niet lezen. Zoek naar een nieuwe versie van StealthDeck: klik onder **Instellingen** op **Zoeken naar updates**. Is die er nog niet, kijk dan over een paar dagen opnieuw.
- **Mijn eigen tegels zijn er niet.** Ze staan bij **Op maat**. Kies dat boven aan het Deck, of in de app op je telefoon of tablet.

## Een knop doet niets

- **In het Deck op je computer.** In het begin staan de knoppen uit. Klik boven aan het Deck op **Zet knoppen aan**. Lees [Het Deck op je computer](the-deck.md).
- **Op een telefoon of tablet hebben de knoppen een slotje.** Tik er een aan en hij zegt waarom. Op een nieuwe telefoon of tablet staan de knoppen in het begin uit. Open in StealthDeck op je computer **Apparaten**, klik op de telefoon of tablet en zet **Het spel bedienen** aan. Verbindt het apparaat rechtstreeks met het spel, dan staat de schakelaar in de instellingen van de app zelf: lees [Je telefoon rechtstreeks met het spel verbinden](connect-without-the-pc.md).
- **De knoppen staan aan, maar er gebeurt niets in het spel.** Open in Star Citizen Options › Comms, FOIP, VR & Head Tracking en zet Game Telemetry Actions op Yes. Tot een druk heeft gewerkt, staat er onder Instellingen › Configuratiecontroles ‘Nog niet bevestigd’ bij de knoppen, en in de instellingen van de telefoon ook.
- **Op de knop staat VASTHOUDEN.** Houd hem anderhalve seconde ingedrukt. Een korte druk doet daar met opzet niets.

## Meldingen over een themabestand

Deze verschijnen als je een thema toevoegt met **Nieuw thema** › **Uit bestand toevoegen** of **Thema plakken**. Elke melding noemt eerst het thema en dan de plek in het bestand. De pijlen `→` laten de weg naar die plek zien: zo betekent `buttons → on → glow` ‘binnen buttons, binnen on, de waarde glow’.

### Een getal is te groot of te klein

`In ‘Arcade 84’, buttons → on → glow: 60. Het kan 0 tot 40 zijn.`

**Wat het betekent:** het getal valt buiten wat StealthDeck kan tekenen. **Wat je doet:** verander het in een getal binnen de genoemde grenzen. Getallen zijn hele getallen, zonder aanhalingstekens.

| Instelling | Van | Tot |
|---|---|---|
| `corners` | 0 (vierkant) | 40 (helemaal rond) |
| `edge` | 0 | 8 |
| `raised` | 0 (plat) | 10 |
| `shadow` | 0 | 40 |
| `glow` | 0 | 40 |
| `darken` | 0 | 90 |
| `blur` | 0 | 40 |

### Een kleur die StealthDeck niet kent

`In ‘Arcade 84’, colours → accent: "neon pink". Dat is geen kleur die StealthDeck kent. Schrijf hem zo: #FF3EA5.`

**Wat het betekent:** kleuren schrijf je met een code, of met een van de kleurnamen van het web. **Wat je doet:** schrijf een `#` en zes cijfers of letters van A tot F, zoals `#FF3EA5`. Engelse kleurnamen zoals `"hotpink"` of `"black"` werken ook. Lees [De kleuren veranderen](change-the-colours.md).

### Een webadres

`In ‘Arcade 84’, background → file: "https://…". StealthDeck downloadt nooit iets: zet de afbeelding in de map van het thema en schrijf de naam ervan, zoals "pictures/sunset.png".`

**Wat het betekent:** een thema laat StealthDeck nooit iets van internet halen, dus een webadres kan niet werken. **Wat je doet:** download de afbeelding zelf (als je hem mag gebruiken), zet hem in de map `pictures` van het thema en schrijf de naam: `"pictures/sunset.png"`. Een naam mag ook niet beginnen met `/` of `C:`, en geen `..` bevatten.

### Een afbeelding die er nog niet is

`pictures/sunset-grid.png ontbreekt nog. Zonder dat bestand toont het thema in plaats daarvan het eigen sterrenveld of glas van StealthDeck.`

**Wat het betekent:** het thema noemt een afbeelding, maar die zat er niet bij. Dat is normaal bij een thema dat je uit een AI-chat hebt geplakt. **Wat je doet:** kies de afbeelding als StealthDeck erom vraagt. Heb je hem niet, vraag hem dan aan de maker van het thema, of kies een eigen afbeelding.

### Een woord dat StealthDeck niet kent

**Wat het betekent:** er staat een instelling in het bestand die niet bij een thema hoort, vaak door een spelfout. StealthDeck zegt welk woord het is. **Wat je doet:** vergelijk de spelling met [Het themabestand, volledig](../../themes.md). De bekendste: schrijf `colours` en `colour`, niet `colors` en `color`. StealthDeck geeft je die tip zelf ook.

### StealthDeck kan het bestand niet lezen

**Wat het betekent:** de tekst is niet geschreven zoals een thema hoort te zijn: vaak staat er een komma te veel of te weinig, of ontbreekt er een aanhalingsteken of accolade. **Wat je doet:** kijk bij de plek die StealthDeck noemt. Zet een `,` tussen twee instellingen, maar niet na de laatste in een groep. Gebruik rechte aanhalingstekens `"`. Lees [Zelf een thema schrijven](write-a-theme-by-hand.md).

### StealthDeck vond geen thema in de geplakte tekst

**Wat het betekent:** er staat geen thema in de geplakte tekst. **Wat je doet:** kopieer het hele antwoord van de AI-chat opnieuw, met het codeblok erbij. Lees [Een thema maken met een AI-chat](make-a-theme-with-an-ai-chat.md).

## Afbeeldingen, video's en lettertypen

| Probleem | Wat je doet |
|---|---|
| StealthDeck zegt dat het een iPhone-foto (HEIC) niet kan lezen. | Sla de foto eerst op als JPEG. Lees ‘Foto's van een iPhone (HEIC)’ in [Je eigen afbeelding of video als achtergrond](background-picture-or-video.md). |
| De afbeelding is te groot. | Gebruik er een van hoogstens 40 MB en 8192 × 8192 beeldpunten. |
| De video is te groot of te lang. | Gebruik een MP4-video van hoogstens 100 MB en 60 seconden. |
| De video wordt niet aangenomen. | Hij moet MP4 zijn (H.264 of HEVC). Veel video-apps kunnen opslaan als MP4. |
| Het lettertype wordt niet aangenomen. | Het moet een `.ttf`- of `.otf`-bestand van hoogstens 30 MB zijn. `.woff`-bestanden werken niet. |
| StealthDeck verwijdert een afbeelding, video of lettertype niet. | Een thema of indeling gebruikt het nog; StealthDeck zegt welke. Kies daar eerst iets anders en verwijder het dan. |
| Getallen tonen vreemde vormen. | DSEG7 heeft alleen cijfers. Gebruik het voor **Getallen**, niet voor **Woorden**. |

## Grenzen

StealthDeck houdt alles op een maat die een telefoon goed kan tonen.

| Wat | Grens |
|---|---|
| De naam van een thema of indeling | 1 tot 40 tekens |
| Wie een thema maakte (`author`) | tot 60 tekens |
| De ene zin van een thema over zichzelf (`about`) | tot 200 tekens |
| De eigen naam van een knop | tot 24 tekens |
| De eigen woorden van een knop (Aan, Uit, Beweegt) | elk tot 12 tekens |
| Stijlen met een naam in een thema | tot 32; een naam is 1 tot 24 kleine letters, cijfers en `-` |
| Tegels in een indeling | tot 48 |
| Indelingen (tabbladen) op een telefoon | 1 tot 5 |
| Indelingen (tabbladen) op een tablet | 1 tot 6 |
| Telefoons en tablets die aan één computer zijn gekoppeld | tot 8. Wil je er nog een koppelen, verwijder er dan een onder Apparaten. |
| Een `.stealthdeck`-bestand | tot 16 thema's, 16 indelingen, 100 afbeeldingen, video's en lettertypen, en 200 MB in totaal |

## Als je het venster sluit

In Windows, en in Linux als StealthDeck een pictogram naast de klok heeft, blijft het draaien voor je telefoons en tablets nadat je het venster hebt gesloten. Om het te stoppen, klik je met rechts op dat pictogram (in Windows staat het misschien achter het pijltje daar) en kies je **Stop StealthDeck**.

Op een Mac blijft het ook draaien. Om het venster weer te zien, klik je in het Dock op StealthDeck. Om het te stoppen, klik je op het pictogram in de menubalk boven aan het scherm en kies je **Stop StealthDeck**.

In Linux zonder dat pictogram vraagt StealthDeck het elke keer dat je het venster sluit: **Laten draaien** of **Afsluiten**. Om het venster weer te zien als het nog draait, start je StealthDeck opnieuw.

## In de thema-editor

- **Mijn wijziging ging naar een kopie.** Het thema hoort bij StealthDeck, dus het blijft zoals het is. Je wijziging staat in je eigen kopie, die StealthDeck heeft geopend.
- **StealthDeck zegt dat ‘aan’ en ‘verandert’ te veel op elkaar lijken.** Kies voor dingen die veranderen een kleur die meer verschilt van de kleur voor aan.
- **De woorden zijn moeilijk te lezen.** Maak de woorden lichter op een donker scherm, of donkerder op een licht scherm. Zit er een afbeelding achter, schuif **Verdonkeren** dan naar rechts.
- **Een thema dat ik toevoegde, heet ‘Arcade 84 2’.** Er was al een thema met die naam. Er is niets vervangen. Geef een van de twee een andere naam, of verwijder het thema dat je niet wilt.
- **Een thema wordt niet wat je wilt.** Begin opnieuw met een thema dat werkt. Klik op een thema dat bij StealthDeck hoort, klik op **Kopie maken** en verander één ding tegelijk. Zo zie je meteen welke wijziging het probleem veroorzaakt.

## Op de pagina Indelingen

- **Bij een knop staat een waarschuwing.** Hij verstuurt iets anders dan hij toont. Was dat niet de bedoeling, open dan **Deze knop ontwerpen** en zet **Wat hij verstuurt** op **Eigen actie**.

## Op de telefoon

Dit deel is voor een telefoon of tablet die aan StealthDeck op je computer is gekoppeld. Verbindt die van jou rechtstreeks met het spel? Lees dan [Je telefoon rechtstreeks met het spel verbinden](connect-without-the-pc.md).

- **De telefoon toont nog de oude look.** Open **Apparaten**, klik op de telefoon en kijk bij **Thema**. Controleer of de telefoon verbonden is.
- **De achtergrond beweegt niet.** Open in StealthDeck op je computer **Thema's**, klik op het thema dat de telefoon gebruikt en zet onder **Achtergrond** de schakelaar **Bewegende achtergrond** aan. Hoort het thema bij StealthDeck, dan gaat de wijziging naar je eigen kopie: open **Apparaten**, klik op de telefoon en kies de kopie als **Thema**. Een telefoon die is ingesteld op minder beweging, houdt de achtergrond stil.
- **De batterij loopt snel leeg.** Zet op dezelfde plek **Bewegende achtergrond** uit.
- **Een knop heeft een slotje of doet niets.** Lees ‘Een knop doet niets’ boven aan deze pagina.
- **De app praat een andere taal dan ik wil.** De app praat de taal van StealthDeck op je computer. Wil je alleen voor deze telefoon een andere, tik dan linksboven op het menu. Dat opent de instellingen. Tik daar onder **Taal** op **Taal wijzigen**.
- **De stijl van een knop is niet te zien.** Het thema van de telefoon heeft geen stijl met die naam. De knop ziet er dan uit als de andere.
- **De telefoon kan helemaal geen verbinding maken.** Lees [Als de telefoon geen verbinding kan maken](phone-cannot-connect.md).

## Gesproken waarschuwingen

- **Ik hoor niets.** Lees ‘Hoor je niets?’ in [Gesproken waarschuwingen](voice-warnings.md).
- **Ik hoor de verkeerde taal.** De F/A-18-stijl en de F-16-stijl praten altijd Engels: kies een andere onder **Hoe het praat**. De rest praat de taal die je voor StealthDeck hebt gekozen.
- **Ik hoor elke waarschuwing twee keer.** Je computer en een telefoon praten allebei. Zet het op een van de twee uit, onder **Instellingen › Gesproken waarschuwingen** op dat apparaat.

## Het probleembestand

Als er in StealthDeck iets misgaat, schrijft het daar een regel over in een klein tekstbestand, `stealthdeck-problems.txt`. Om het bestand te zien, open je deze pagina in StealthDeck, onder **Help**, en klik je onderaan op **Probleembestand tonen**. De map met het bestand gaat open.

- **Wat erin staat.** Wanneer er iets misging, en in welk deel van StealthDeck. Er komt niets uit het spel in, niets wat je hebt getypt, en ook geen wachtwoordzin, namen of adressen.
- **Wie het ziet.** Alleen jij. Het bestand blijft op je computer en StealthDeck verstuurt het nooit. Als iemand je met een probleem helpt, kun je het laten zien als je dat wilt.
- **Hoe groot het wordt.** Het blijft klein: de oudste regels verdwijnen vanzelf. Je kunt het bestand ook altijd verwijderen.
