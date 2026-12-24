---
lang: nl
guides: "StealthDeck-handleidingen"
unofficial: "StealthDeck is onofficieel en onafhankelijk. Het wordt niet onderschreven of ondersteund door Roberts Space Industries of Cloud Imperium Games."
website: https://stealthdeck.app/nl/
title: Als de telefoon geen verbinding kan maken
order: 18
summary: Zes dingen om op volgorde na te kijken als je telefoon of tablet StealthDeck op je computer niet kan vinden of bereiken.
translated-from: b551e6f171cc6464b7fd785233aff11753d7927c
---

Deze uitleg is voor een telefoon of tablet die met StealthDeck op je computer verbindt. Nog niet gekoppeld? Begin dan met [Een telefoon of tablet verbinden](connect-a-phone-or-tablet.md). Verbindt die van jou rechtstreeks met het spel? Lees dan [Je telefoon rechtstreeks met het spel verbinden](connect-without-the-pc.md).

Kijk ze op volgorde na. Probeer het na elk punt opnieuw op de telefoon.

1. **Hetzelfde netwerk.** De telefoon en de computer moeten op hetzelfde thuisnetwerk zitten: geen gastennetwerk en geen mobiele data. Sommige routers houden Wi-Fi-apparaten van elkaar gescheiden. De router noemt dat ‘AP-isolatie’ of ‘clientisolatie’. Zet het uit in de instellingen van de router. Open op een iPhone of iPad ook de Instellingen van het apparaat zelf, zoek StealthDeck en kijk of **Lokaal netwerk** aanstaat.
2. **Delen staat aan.** Klik in StealthDeck op de computer op **Apparaten**. Staat er **Delen aanzetten**, klik daar dan op.
3. **De computer laat de telefoon binnen.** Wat je moet nakijken, hangt af van de computer waarop StealthDeck draait:
   - **Windows**: de eerste keer dat je delen aanzet, vraagt Windows of StealthDeck netwerken mag gebruiken. Sta het toe op **privénetwerken**. Heb je dat venster gesloten: open Windows-beveiliging › Firewall- en netwerkbeveiliging › Een app via de firewall toestaan, zoek StealthDeck en vink **Privé** aan. Je netwerk moet ook privé zijn, want op een openbaar netwerk blokkeert Windows meer: open Instellingen › Netwerk en internet › Wi-Fi (of Ethernet) › je netwerk, en zet het type netwerkprofiel op **Privénetwerk**.
   - **Mac**: open Systeeminstellingen › Privacy en beveiliging › **Lokaal netwerk** en zet StealthDeck aan. Staat de firewall van de Mac zelf aan (Systeeminstellingen › Netwerk › Firewall), laat StealthDeck daar dan verbindingen ontvangen.
   - **Linux**: je krijgt hier geen vraag. Heeft je computer een firewall, open daarin dan TCP-poort 47820 en UDP-poort 5353 voor je thuisnetwerk.
4. **Meer dan één adres.** Een computer met zowel Wi-Fi als een kabel, een VPN of een virtuele machine heeft meerdere adressen. De telefoon moet op hetzelfde netwerk zitten als een van de adressen op de pagina Apparaten, onder **Als een telefoon of tablet geen verbinding kan maken**. Zet elke VPN op de computer en de telefoon uit terwijl je koppelt.
5. **Typ het adres zelf.** Ben je aan het koppelen? Tik dan op de telefoon bij de stap **Zoek je computer** op **Liever het adres van de computer typen**. Typ het adres dat op de pagina Apparaten staat, onder **Als een telefoon of tablet geen verbinding kan maken**. Een telefoon die al gekoppeld is, zoekt zelf naar een nieuw adres. Vindt hij er geen, open dan in de app de instellingen. Staat daar bij **Adres** geen adres dat ook op de pagina Apparaten staat, tik dan op **GAMING-PC vergeten** (met de naam van je computer) en koppel opnieuw.
6. **Een ander programma zit in de weg.** StealthDeck gebruikt poort 47820, een genummerde deur in je computer voor netwerkverkeer. Gebruikt een ander programma die al, dan kan StealthDeck niet beginnen met delen, en dat zegt het dan. Sluit dat programma. Stond delen al aan, dan gaat het vanzelf verder; zo niet, zet het dan aan.

## Lukt het nog niet?

Start de computer en de telefoon opnieuw op en probeer het nog een keer. Misschien moet je router ook opnieuw worden gestart.
