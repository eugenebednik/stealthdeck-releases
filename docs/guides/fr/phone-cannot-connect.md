---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Si le téléphone ne se connecte pas
order: 18
summary: Six choses à vérifier, dans l'ordre, quand votre téléphone ou votre tablette ne trouve pas StealthDeck sur votre ordinateur ou n'arrive pas à le joindre.
translated-from: b551e6f171cc6464b7fd785233aff11753d7927c
---

Ce guide concerne un téléphone ou une tablette qui se connecte à StealthDeck sur votre ordinateur. Si vous ne l'avez pas encore associé, commencez par [Connecter un téléphone ou une tablette](connect-a-phone-or-tablet.md). Si le vôtre se connecte directement au jeu, voyez [Connecter votre téléphone directement au jeu](connect-without-the-pc.md).

Vérifiez-les dans l'ordre. Après chacune, réessayez sur le téléphone.

1. **Le même réseau.** Le téléphone et l'ordinateur doivent être sur le même réseau domestique : ni un Wi-Fi invité, ni les données mobiles. Certaines box séparent les appareils Wi-Fi les uns des autres. Elles appellent cela « isolation AP » ou « isolation des clients ». Désactivez-la dans les réglages de la box. Sur un iPhone ou un iPad, ouvrez aussi les réglages de l'appareil lui-même, cherchez StealthDeck et vérifiez que **Réseau local** est activé.
2. **Le partage est activé.** Dans StealthDeck, sur l'ordinateur, cliquez sur **Appareils**. Si la page affiche **Activer le partage**, cliquez dessus.
3. **L'ordinateur laisse entrer le téléphone.** Ce qu'il faut vérifier dépend de l'ordinateur où tourne StealthDeck :
   - **Windows** : la première fois que vous activez le partage, Windows demande si StealthDeck peut utiliser les réseaux. Autorisez-le sur les **réseaux privés**. Si vous avez fermé cette fenêtre : ouvrez Sécurité Windows › Pare-feu et protection du réseau › Autoriser une application via le pare-feu, trouvez StealthDeck et cochez **Privé**. Votre réseau doit être privé lui aussi, car Windows bloque plus de choses sur un réseau public : ouvrez Paramètres › Réseau et Internet › Wi-Fi (ou Ethernet) › votre réseau, et réglez le type de profil réseau sur **Réseau privé**.
   - **Mac** : ouvrez Réglages Système › Confidentialité et sécurité › **Réseau local** et activez StealthDeck. Si le coupe-feu du Mac est activé (Réglages Système › Réseau › Coupe-feu), autorisez-y StealthDeck à recevoir des connexions.
   - **Linux** : aucune question ne s'affiche. Si votre ordinateur a un pare-feu, ouvrez-y le port TCP 47820 et le port UDP 5353 pour votre réseau domestique.
4. **Plusieurs adresses.** Un ordinateur relié à la fois en Wi-Fi et par câble, avec un VPN ou une machine virtuelle, a plusieurs adresses. Le téléphone doit être sur le même réseau que l'une de celles que la page Appareils indique, sous **Si un téléphone ou une tablette ne se connecte pas**. Désactivez tout VPN sur l'ordinateur et sur le téléphone pendant l'association.
5. **Saisissez l'adresse vous-même.** Si vous êtes en train de l'associer : sur le téléphone, à l'étape **Trouvez votre ordinateur**, touchez **Saisir plutôt l'adresse de l'ordinateur**. Saisissez l'adresse que la page Appareils affiche sous **Si un téléphone ou une tablette ne se connecte pas**. Un téléphone déjà associé cherche tout seul une nouvelle adresse. S'il n'en trouve pas, ouvrez les Paramètres de l'application. Si l'**Adresse** indiquée n'est pas l'une de celles que la page Appareils affiche, touchez **Oublier GAMING-PC** (avec le nom de votre ordinateur) et refaites l'association.
6. **Un autre programme gêne.** StealthDeck utilise le port 47820, une porte numérotée de votre ordinateur pour le trafic réseau. Si un autre programme l'utilise déjà, StealthDeck ne peut pas démarrer le partage, et vous le dit. Fermez ce programme. Si le partage était déjà activé, il reprend tout seul ; sinon, activez-le.

## Toujours rien ?

Redémarrez l'ordinateur et le téléphone, puis réessayez encore une fois. Votre box a peut-être aussi besoin d'un redémarrage.
