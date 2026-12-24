---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Préparer le jeu
order: 1
summary: Activez dans le jeu les options dont StealthDeck a besoin, qu'il tourne sur votre PC de jeu ou sur un autre ordinateur.
translated-from: 310b4504c904b2d7ca988887b50e032a2bf2a842
---

StealthDeck lit ce que Star Citizen lui dit de votre vaisseau et de votre personnage, et actionne des commandes du jeu quand vous appuyez sur un bouton. Le jeu ne le fait que si vous l'activez. Toutes ces options se trouvent au même endroit dans le jeu.

Au premier démarrage de StealthDeck, un assistant de configuration parcourt ces étapes une par une et vérifie chacune. Il demande aussi si StealthDeck peut vous alerter à voix haute : voyez [Alertes vocales](voice-warnings.md). Dans l'assistant, puis dans les Paramètres, **Essayer sans le jeu** montre StealthDeck avec des valeurs fictives, et rien n'est envoyé à un jeu. Pour refaire la configuration : **Paramètres › Vérifications de configuration › Refaire la configuration**.

## Les options du jeu

Sur le PC de jeu, lancez Star Citizen et ouvrez **Options › Comms, FOIP, VR & Head Tracking** (Options › Communications, FOIP, VR et suivi de la tête). Faites défiler jusqu'à la fin de la liste.

1. **Game Telemetry: Yes** (télémétrie du jeu : oui). StealthDeck en a besoin pour tout. Le jeu crée alors une phrase secrète, que StealthDeck trouve tout seul sur le même PC.
2. **Game Telemetry Actions: Yes** (actions par télémétrie : oui). Nécessaire pour les boutons qui actionnent des commandes, comme le train d'atterrissage ou les lumières. C'est désactivé au départ. Sans cela, StealthDeck affiche quand même vos valeurs, mais ses boutons ne peuvent rien actionner.
3. **Local Services Access: External** (accès aux services locaux : externe). Seulement quand StealthDeck tourne sur un autre ordinateur, comme un Mac ou un portable, ou quand vous [connectez votre téléphone directement au jeu](connect-without-the-pc.md). Sinon, laissez-le sur Local Only (local uniquement).

Entrez ensuite dans le monde du jeu et prenez place dans votre vaisseau : vos valeurs s'affichent alors. Dans le menu du jeu et sur ses écrans de chargement, il n'y a encore rien à afficher.

## StealthDeck les vérifie en permanence

Paramètres › Vérifications de configuration montre chaque vérification, et une barre en haut de la fenêtre signale quand l'une d'elles échoue, avec la seule chose à faire. Quand StealthDeck est en arrière-plan, il vous prévient une fois par une notification du système (à désactiver sous Paramètres › Notifications). Un jeu fermé n'en est pas une raison : seule la barre l'indique.

Vos téléphones et tablettes affichent la même alerte en haut de leur écran. Elle disparaît toute seule dès que la vérification réussit. Un petit cadenas sur leurs boutons veut dire qu'ils n'actionnent encore rien : touchez-en un, il dit pourquoi.

Tant qu'une vérification échoue, son titre le dit, par exemple « Le jeu ne répond pas ».

| Vérification | Quand elle échoue |
|---|---|
| Le jeu répond | Le jeu n'est pas lancé, Game Telemetry est désactivé, ou (depuis un autre ordinateur) Local Services Access est sur Local Only ou le pare-feu le bloque. |
| Le jeu accepte la phrase secrète | La phrase secrète a changé, par exemple après Regenerate (régénérer) dans le jeu. Sur le PC de jeu, StealthDeck prend la nouvelle tout seul ; sur un autre ordinateur, saisissez-la à nouveau. |
| Les boutons peuvent actionner les commandes du jeu | Affiche « Pas encore confirmé » jusqu'à votre premier appui sur un bouton : le jeu n'indique pas si Game Telemetry Actions est activé. C'est bon dès que le jeu exécute un appui. |
| Les téléphones et tablettes peuvent se connecter | Le partage est désactivé alors que des téléphones ou des tablettes sont associés : activez-le dans Appareils. Ou cet ordinateur n'a pas de réseau domestique, ou un autre programme utilise le port de StealthDeck : lisez [Si le téléphone ne se connecte pas](phone-cannot-connect.md). |

StealthDeck n'appuie jamais sur rien pour le savoir : il regarde seulement ce que le jeu dit déjà.

## StealthDeck sur un autre ordinateur

StealthDeck peut tourner sur un autre ordinateur de votre réseau domestique, comme un Mac, un PC sous Linux ou un portable, et lire le jeu sur le PC de jeu.

1. Sur le PC de jeu, réglez les trois options ci-dessus, avec **Local Services Access: External**.
2. Quand Windows le demande, autorisez Star Citizen dans le pare-feu sur les réseaux **privés**. Si vous avez manqué la question : Sécurité Windows › Pare-feu et protection du réseau › Autoriser une application via le pare-feu › Star Citizen › Privé.
3. Dans StealthDeck, sur l'autre ordinateur, ouvrez **Paramètres › Où le jeu tourne**. S'il le demande, choisissez **Sur un autre ordinateur de mon réseau domestique** (un Mac ne le demande pas : le jeu ne peut pas y tourner). Saisissez le nom ou l'adresse du PC de jeu (comme `GAMING-PC` ou `192.168.1.20`) et cliquez sur **Utiliser cette adresse**. Pour trouver l'adresse sur le PC de jeu, ouvrez les Paramètres de Windows › Réseau et Internet, cliquez sur Propriétés sous le nom de votre réseau et cherchez Adresse IPv4 : quatre nombres séparés par des points. Le port est 2942, sauf si vous l'avez changé dans le jeu ; dans ce cas, ajoutez-le, comme dans `192.168.1.20:3000`. StealthDeck vérifie aussitôt si le PC de jeu y répond.
4. Saisissez une fois la phrase secrète du jeu : dans le jeu, le bouton **Game Telemetry Passphrase** la copie, mais seulement sur le PC de jeu. Pour la lire, collez-la là-bas dans le Bloc-notes (inutile d'enregistrer), puis saisissez-la dans StealthDeck. Le bouton en forme d'œil, à côté du champ, montre ce que vous avez saisi. StealthDeck la garde dans le coffre de clés de cet ordinateur (sur un Mac, le Trousseau).

**Sur un Mac**, macOS demande une fois si StealthDeck peut rechercher des appareils sur les réseaux locaux. Cliquez sur **Autoriser** : c'est ainsi qu'il joint le PC de jeu, ainsi que vos téléphones et tablettes. Si vous avez refusé, ouvrez **Réglages Système › Confidentialité et sécurité › Réseau local** et activez StealthDeck.

StealthDeck ne lit qu'un jeu situé sur votre propre réseau : une adresse sur internet est refusée.

**L'avertissement du jeu lui-même.** La connexion entre les deux ordinateurs n'est pas chiffrée. Un autre appareil de votre réseau pourrait lire la phrase secrète et votre télémétrie et, si Game Telemetry Actions est activé, actionner des commandes dans votre jeu. Utilisez-la uniquement sur un réseau de confiance, comme le Wi-Fi de votre domicile, et jamais sur un Wi-Fi public.

## Sous Linux

Star Citizen est fait pour Windows. Certains joueurs le lancent sous Linux avec Wine ou Proton. L'éditeur du jeu ne dit rien de l'un ni de l'autre : une nouvelle version du jeu peut donc changer la façon dont cela marche.

**Le jeu tourne sur cet ordinateur Linux.** Choisissez **Sur cet ordinateur**, et laissez **Local Services Access** sur Local Only. Lancez le jeu : StealthDeck le trouve pendant qu'il tourne, et lit la phrase secrète dans les réglages du jeu lui-même.

**Le jeu tourne sur un autre ordinateur.** Suivez « StealthDeck sur un autre ordinateur », plus haut. Si l'ordinateur du jeu est lui aussi sous Linux et qu'il a un pare-feu, ouvrez-y le port TCP 2942 pour votre réseau domestique.

**Où la phrase secrète est gardée.** Quand vous saisissez la phrase secrète, StealthDeck la garde dans le trousseau de clés de votre système, comme GNOME Keyring ou KWallet. S'il n'y en a pas, ou s'il reste verrouillé, StealthDeck le dit et demande la phrase secrète à chaque démarrage. Il ne l'écrit jamais dans un fichier.
