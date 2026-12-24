---
lang: nl
guides: "StealthDeck-handleidingen"
unofficial: "StealthDeck is onofficieel en onafhankelijk. Het wordt niet onderschreven of ondersteund door Roberts Space Industries of Cloud Imperium Games."
website: https://stealthdeck.app/nl/
title: Het spel instellen
order: 1
summary: Zet in het spel de instellingen aan die StealthDeck nodig heeft, of het nu op je gaming-pc of op een andere computer draait.
translated-from: 310b4504c904b2d7ca988887b50e032a2bf2a842
---

StealthDeck leest wat Star Citizen vertelt over je schip en je personage, en bedient het spel als je op een knop drukt. Het spel doet dat alleen als je het aanzet. Al die instellingen staan op één plek in het spel.

De eerste keer dat StealthDeck start, loopt een configuratiewizard deze stappen een voor een door en controleert elke stap. Hij vraagt ook of StealthDeck je hardop mag waarschuwen: zie [Gesproken waarschuwingen](voice-warnings.md). In de wizard, en later bij Instellingen, toont **Proberen zonder het spel** StealthDeck met verzonnen waarden; er wordt niets naar een spel gestuurd. De wizard nog een keer doorlopen: **Instellingen › Configuratiecontroles › Configuratie opnieuw doorlopen**.

## De instellingen van het spel

Start op de gaming-pc Star Citizen en open **Options › Comms, FOIP, VR & Head Tracking** (Opties › Communicatie, FOIP, VR en hoofdtracking). Scrol naar het einde van de lijst.

1. **Game Telemetry: Yes** (speltelemetrie: ja). StealthDeck heeft dit voor alles nodig. Het spel maakt dan een wachtwoordzin, die StealthDeck op dezelfde pc zelf vindt.
2. **Game Telemetry Actions: Yes** (acties via telemetrie: ja). Nodig voor knoppen die het spel bedienen, zoals het landingsgestel of de verlichting. Eerst staat dit uit. Zonder deze instelling toont StealthDeck je waarden nog wel, maar kunnen de knoppen niets bedienen.
3. **Local Services Access: External** (toegang tot lokale diensten: extern). Alleen als StealthDeck op een andere computer draait, zoals een Mac of een laptop, of als je [je telefoon rechtstreeks met het spel verbindt](connect-without-the-pc.md). Laat dit anders op Local Only (alleen lokaal) staan.

Ga daarna de spelwereld in en neem plaats in je schip: dan verschijnen je waarden. In het menu van het spel en op de laadschermen valt er nog niets te zien.

## StealthDeck controleert ze de hele tijd

Onder Instellingen › Configuratiecontroles staat elke controle, en een balk boven aan het venster vertelt het je als er een mislukt, met het ene ding dat je moet doen. Draait StealthDeck op de achtergrond, dan vertelt het je dat één keer met een systeemmelding (uit te zetten onder Instellingen › Meldingen). Een gesloten spel is daar geen reden voor: dat toont alleen de balk.

Je telefoons en tablets tonen dezelfde waarschuwing boven aan hun scherm. Die verdwijnt vanzelf zodra de controle lukt. Een slotje op hun knoppen betekent dat ze nog niets doen: tik er een aan en hij zegt waarom.

Zolang een controle mislukt, zegt de titel dat ook, bijvoorbeeld ‘Het spel antwoordt niet’.

| Controle | Wanneer hij mislukt |
|---|---|
| Het spel antwoordt | Het spel draait niet, Game Telemetry staat uit, of (vanaf een andere computer) Local Services Access staat op Local Only of de firewall blokkeert het. |
| Het spel accepteert de wachtwoordzin | De wachtwoordzin is veranderd, bijvoorbeeld na Regenerate (opnieuw maken) in het spel. Op de gaming-pc haalt StealthDeck de nieuwe zelf op; op een andere computer typ je hem opnieuw. |
| Knoppen kunnen het spel bedienen | Toont ‘Nog niet bevestigd’ tot je voor het eerst op een knop drukt: het spel zegt niet of Game Telemetry Actions aan staat. Het is in orde zodra het spel een druk uitvoert. |
| Telefoons en tablets kunnen verbinden | Delen staat uit terwijl er telefoons of tablets gekoppeld zijn: zet het aan onder Apparaten. Of deze computer heeft geen thuisnetwerk, of een ander programma gebruikt de poort van StealthDeck: lees [Als de telefoon geen verbinding kan maken](phone-cannot-connect.md). |

StealthDeck drukt nooit iets in om dit uit te zoeken: het kijkt alleen naar wat het spel al zegt.

## StealthDeck op een andere computer

StealthDeck kan op een andere computer in je thuisnetwerk draaien, zoals een Mac, een Linux-pc of een laptop, en het spel van de gaming-pc lezen.

1. Zet op de gaming-pc de drie instellingen hierboven goed, met **Local Services Access: External**.
2. Als Windows het vraagt, laat Star Citizen dan door de firewall op **privénetwerken**. Heb je de vraag gemist: Windows-beveiliging › Firewall- en netwerkbeveiliging › Een app via de firewall toestaan › Star Citizen › Privé.
3. Open in StealthDeck op de andere computer **Instellingen › Waar het spel draait**. Als het ernaar vraagt, kies je **Op een andere computer in mijn thuisnetwerk** (een Mac vraagt het niet: daar kan het spel niet draaien). Typ de naam of het adres van de gaming-pc (zoals `GAMING-PC` of `192.168.1.20`) en klik op **Dit adres gebruiken**. Zo vind je het adres op de gaming-pc: open Windows-instellingen › Netwerk en internet, klik onder de naam van je netwerk op Eigenschappen en zoek IPv4-adres: vier getallen met punten. De poort is 2942, tenzij je die in het spel hebt veranderd; voeg hem dan toe, zoals in `192.168.1.20:3000`. StealthDeck controleert meteen of de gaming-pc daar antwoordt.
4. Typ één keer de wachtwoordzin van het spel: in het spel kopieert de knop **Game Telemetry Passphrase** hem, maar alleen op de gaming-pc. Plak hem daar in Kladblok om hem te lezen (opslaan hoeft niet) en typ hem dan in StealthDeck. De oogknop naast het veld laat zien wat je typte. StealthDeck bewaart hem in de sleutelopslag van die computer (op een Mac de Sleutelhanger).

**Op een Mac** vraagt macOS één keer of StealthDeck apparaten mag zoeken op lokale netwerken. Klik op **Sta toe**: zo bereikt het de gaming-pc, en je telefoons en tablets. Klikte je op ‘Sta niet toe’, open dan **Systeeminstellingen › Privacy en beveiliging › Lokaal netwerk** en zet StealthDeck aan.

StealthDeck leest alleen een spel in je eigen netwerk: een adres op internet wordt geweigerd.

**De eigen waarschuwing van het spel.** De verbinding tussen de twee computers is niet versleuteld. Een ander apparaat op je netwerk kan de wachtwoordzin en je telemetrie meelezen en, als Game Telemetry Actions aanstaat, je spel bedienen. Gebruik dit alleen op een netwerk dat je vertrouwt, zoals je Wi-Fi thuis, en nooit op openbare Wi-Fi.

## Op Linux

Star Citizen is gemaakt voor Windows. Sommige spelers draaien het op Linux met Wine of Proton. De maker van het spel zegt over geen van beide iets, dus een nieuwe versie van het spel kan veranderen hoe goed dit werkt.

**Het spel draait op deze Linux-computer.** Kies **Op deze computer** en laat **Local Services Access** op Local Only staan. Start het spel: StealthDeck vindt het terwijl het draait en leest de wachtwoordzin uit de eigen instellingen van het spel.

**Het spel draait op een andere computer.** Volg ‘StealthDeck op een andere computer’ hierboven. Draait de computer met het spel ook op Linux en heeft hij een firewall, open daarin dan TCP-poort 2942 voor je thuisnetwerk.

**Waar de wachtwoordzin blijft.** Als je de wachtwoordzin typt, bewaart StealthDeck hem in de sleutelbos van je systeem, zoals GNOME Keyring of KWallet. Is er geen, of blijft hij vergrendeld, dan zegt StealthDeck dat en vraagt het bij elke start om de wachtwoordzin. Het schrijft hem nooit in een bestand.
