---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Connecter votre téléphone directement au jeu
order: 19
summary: Utilisez l'application sur téléphone ou tablette sans StealthDeck sur votre ordinateur, étape par étape, et voyez ce qui n'est pas possible ainsi.
translated-from: 746471d90d72f6b21d56268967b7dea6d2f763a0
---

L'application pour téléphones et tablettes peut se connecter de deux façons :

- **Par StealthDeck sur votre ordinateur.** Tout fonctionne, la connexion est chiffrée, et vous ne saisissez qu'un code à 6 chiffres. C'est la façon que nous recommandons.
- **Directement au jeu.** Vous n'installez rien sur le PC. Vous changez deux réglages dans le jeu et saisissez sa phrase secrète dans l'application.

Ce guide présente la deuxième façon. Vous pouvez passer de l'une à l'autre à tout moment.

## Avant de commencer

Installez-vous devant votre PC de jeu, le téléphone à la main, et lancez Star Citizen. Le téléphone et le PC doivent être sur le même réseau domestique.

**L'avertissement du jeu lui-même.** Cette connexion n'est pas chiffrée. Un autre appareil de votre réseau pourrait lire la phrase secrète et votre télémétrie et, si Game Telemetry Actions est activé, actionner des commandes dans votre jeu. Utilisez-la uniquement sur un réseau de confiance, comme le Wi-Fi de votre domicile, et jamais sur un Wi-Fi public.

**Un point reste ouvert.** Selon les conditions du jeu pour les applications comme celle-ci, votre télémétrie reste sur votre propre appareil et sur les « connected local peripherals » (périphériques locaux connectés). Aucun document ne dit si un téléphone ou une tablette de votre réseau domestique en fait partie. Par StealthDeck sur votre ordinateur, le jeu ne parle qu'à cet ordinateur.

## La mise en place

L'application vous guide à travers ces étapes, une à la fois.

1. Dans l'application, touchez **Se connecter directement au jeu**. Lisez l'avertissement, puis touchez **J'ai compris, continuer**.
2. Dans le jeu, ouvrez **Options › Comms, FOIP, VR & Head Tracking** (Options › Communications, FOIP, VR et suivi de la tête) et faites défiler jusqu'à la fin de la liste. Réglez **Game Telemetry** sur **Yes** (Oui). Pour actionner aussi des commandes depuis le téléphone, réglez également **Game Telemetry Actions** sur **Yes**.
3. Dans la même liste, réglez **Local Services Access** sur **External** (externe). Quand Windows le demande, autorisez Star Citizen dans le pare-feu sur les réseaux **privés**.
4. Saisissez l'adresse du PC de jeu. Pour la trouver sur le PC, ouvrez les Paramètres de Windows › Réseau et Internet, cliquez sur Propriétés sous le nom de votre réseau et cherchez Adresse IPv4 : quatre nombres séparés par des points, comme `192.168.1.20`. Touchez **Chercher le jeu**. Si le téléphone demande si StealthDeck peut trouver les appareils de votre réseau, autorisez-le.
5. Dans le jeu, cliquez sur **Game Telemetry Passphrase**. Cela la copie. Collez-la dans le Bloc-notes du PC pour la lire, puis saisissez-la dans l'application. Le bouton en forme d'œil masque ce que vous avez saisi. Touchez **Se connecter**.
6. Touchez **Afficher mes écrans**.

L'application se connecte désormais toute seule dès que le jeu tourne. Entrez dans le monde du jeu et prenez place dans votre vaisseau : vos valeurs s'affichent alors. Dans le menu du jeu, il n'y a encore rien à afficher.

## Activer les boutons

Au début, l'application montre seulement l'état de votre vaisseau, et ses boutons ont un petit cadenas. Pour actionner aussi des commandes, touchez le menu en haut à gauche. Il ouvre les Paramètres de l'application. Touchez alors **Activer les boutons**. Dans le jeu, **Game Telemetry Actions** doit aussi être sur **Yes**. Un appui actionne alors la commande une fois dans votre jeu. StealthDeck n'actionne jamais rien de lui-même.

## Ce que seul StealthDeck sur votre ordinateur peut faire

Les trois affichages marchent aussi directement avec le jeu : **Panneau de verre**, **MFD** et **Sur mesure**. Pour ce qui suit, il faut StealthDeck sur votre ordinateur :

- Des thèmes. Avec la connexion directe au jeu, l'application a toujours l'apparence Matte metal. Vos propres styles et arrière-plans ont aussi besoin de StealthDeck sur votre ordinateur.
- De nouveaux écrans, et des boutons avec vos propres mots et icônes. Avec la connexion directe au jeu, vous pouvez quand même ajouter des tuiles aux écrans de l'application, les déplacer et changer leur taille.
- Des écrans partagés entre vos appareils. Avec la connexion directe au jeu, chaque appareil garde les siens.
- Le XENEON EDGE et les cadres MFD USB.

## Si la connexion échoue

| L'application dit | Que faire |
|---|---|
| Rien ne répond à cette adresse | Vérifiez que le jeu est lancé, que Game Telemetry est sur Yes et Local Services Access sur External, et que le PC a toujours cette adresse : elle peut changer d'un jour à l'autre. Le téléphone ne doit pas être sur un Wi-Fi invité. Windows doit laisser passer Star Citizen dans son pare-feu sur les réseaux privés. |
| Quelque chose répond, mais ce n'est pas le jeu | Un autre programme utilise cette adresse. Vérifiez les quatre nombres. Si vous avez changé le port dans le jeu, ajoutez-le, comme dans `192.168.1.20:3000`. |
| Le jeu n'a pas accepté la phrase secrète | Le jeu en a peut-être créé une nouvelle. Cliquez à nouveau sur **Game Telemetry Passphrase** dans le jeu et saisissez la nouvelle. L'application n'essaie jamais deux fois une phrase refusée. |
| StealthDeck n'a pas accès à votre réseau local | Touchez **Ouvrir les réglages**, autorisez-le pour StealthDeck, puis revenez dans l'application. |

## Changer ou arrêter

Ouvrez les Paramètres de l'application et allez à **Comment cet appareil se connecte** :

- **Changer l'adresse**, quand le PC en a une nouvelle.
- **Saisir une nouvelle phrase secrète**, après en avoir créé une nouvelle dans le jeu.
- **Utiliser plutôt StealthDeck sur mon ordinateur**. L'appareil oublie alors la phrase secrète du jeu.
- **Se déconnecter du jeu**. L'appareil oublie l'adresse et la phrase secrète. Vos écrans restent. Vous ne voyez cela que sur un appareil qui n'est pas associé à un ordinateur.

StealthDeck garde la phrase secrète dans le stockage sécurisé de l'appareil et ne l'envoie qu'au jeu. Une sauvegarde du téléphone ne l'emporte jamais sur un autre appareil.
