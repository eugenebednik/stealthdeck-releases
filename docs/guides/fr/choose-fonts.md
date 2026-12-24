---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Choisir les polices
order: 6
summary: Choisissez les lettres que StealthDeck utilise pour les mots, les nombres et les titres, ou ajoutez une police à vous.
translated-from: 08080b2908eb3b514478435cd8297b5ac5833239
---

Une police est un style de lettres. Des lettres en pixels font ressembler StealthDeck à un jeu d'arcade des années 80. Des lettres au pochoir lui donnent un air de matériel militaire. Ce guide vous montre comment les choisir.

Un thème change vos propres tuiles : choisissez **Sur mesure** en haut du tableau de bord, ou de l'application, pour les voir. Le Panneau de verre et les MFD gardent leur propre look.

## Choisir une police

1. Cliquez sur **Thèmes**, à gauche (sur le tableau de bord, sous **Menu**), puis sur votre thème. S'il porte la mention **Fourni avec StealthDeck**, votre première modification va dans votre propre copie, et StealthDeck ouvre la copie.
2. Cherchez **Polices**. Vous voyez trois choix :
   - **Mots** : les noms des tuiles, des mots comme MARCHE et ARRÊT, et tout ce qui n'est pas un nombre.
   - **Nombres** : les valeurs comme la vitesse et le carburant.
   - **Titres** : le nom de la mise en page, en haut de l'écran.
3. Cliquez sur la liste à côté de **Mots**, puis sur une police. L'aperçu du téléphone montre les nouvelles lettres tout de suite.
4. Faites de même pour **Nombres** et **Titres**, si vous voulez.
5. Si vous voulez les noms des tuiles en majuscules, activez **Écrire les noms en MAJUSCULES**.

![La partie Polices de l'éditeur de thèmes, avec Mots, Nombres et Titres](../images/theme-editor-fonts.png)

## Les polices fournies avec StealthDeck

Toutes sont gratuites à utiliser et gratuites à partager.

| Police | À quoi elle ressemble | Bonne pour |
|---|---|---|
| Inter | Nette et moderne. | Les mots. StealthDeck l'utilise au départ. |
| Space Grotesk | Moderne, avec un peu de caractère. | Les titres. StealthDeck l'utilise au départ. |
| JetBrains Mono | Tous les chiffres ont la même largeur, comme dans un éditeur de code. | Les nombres. StealthDeck l'utilise au départ. |
| Nunito | Douce et arrondie. | Un look accueillant et facile à lire. |
| Orbitron | Larges capitales de science-fiction. | Les titres et les mots courts. |
| Press Start 2P | Des pixels carrés, comme une borne d'arcade des années 80. | Les mots dans un look années 80. |
| VT323 | Un vieux terminal informatique. | Tout, dans un look terminal. |
| DSEG7 | Les chiffres d'une horloge LCD. | **Les nombres seulement.** Elle a des chiffres et quelques lettres, rien d'autre. |
| Big Shoulders Stencil | Marquages militaires au pochoir. | Les mots et les titres dans un look matériel. |

**Astuce :** les polices en pixels comme Press Start 2P sont larges. Elles rendent mieux avec une petite taille de texte.

## Ajouter une police à vous

Vous pouvez aussi utiliser un fichier de police présent sur votre ordinateur.

1. Dans **Polices**, cliquez sur **Ajouter une police…** Une fenêtre s'ouvre, où vous choisissez un fichier.
2. Cliquez sur votre fichier de police, puis sur **Ouvrir**. Un fichier de police se termine par `.ttf` ou `.otf`. Il peut faire jusqu'à 30 Mo.
3. Votre police apparaît maintenant dans les listes **Mots**, **Nombres** et **Titres**, sous son propre nom. Choisissez-la comme n'importe quelle autre.

D'où viennent les fichiers de police ? Beaucoup de sites web proposent des polices gratuites, comme Google Fonts. Chaque police vient avec une licence : des règles qui disent ce que vous pouvez en faire. Les polices sous « SIL Open Font License » peuvent être partagées librement. Pour en savoir plus, lisez [Images, vidéos et polices que vous pouvez utiliser et partager](pictures-videos-and-fonts.md).

## Les polices et le partage

Quand vous enregistrez un thème dans un fichier pour un ami, et que le thème utilise une police à vous, StealthDeck demande une fois : **Cette police peut-elle être partagée avec d'autres ?**

- Cliquez sur **Oui, la partager** si la licence de la police le permet. La police va dans le fichier, et votre ami voit votre thème exactement comme vous.
- Cliquez sur **Non, la laisser de côté** si vous n'êtes pas sûr. Le fichier part sans la police, et votre ami voit à la place les lettres habituelles de StealthDeck. S'il a la police lui aussi, il peut la choisir lui-même sous **Polices**.

Certaines polices disent dans le fichier même qu'elles ne doivent pas être transmises. Quand StealthDeck le voit, il ne demande pas : il vous le dit et laisse la police de côté.

Les polices fournies avec StealthDeck ne posent jamais de problème : tout le monde les a déjà.

## En cas de problème

- **Les nombres montrent des formes étranges, ou rien.** DSEG7 ne contient que des chiffres. Utilisez-la pour **Nombres**, et choisissez une autre police pour **Mots**.
- **Les mots sont coupés.** Certaines polices sont larges. Choisissez une taille de texte plus petite pour les tuiles, ou désactivez **Écrire les noms en MAJUSCULES**.
- **StealthDeck n'accepte pas mon fichier de police.** Il doit se terminer par `.ttf` ou `.otf`, et faire 30 Mo au plus. Les polices faites pour les sites web (`.woff` ou `.woff2`) ne marchent pas : cherchez la version TTF ou OTF de la même police.
- **Mon ami voit d'autres lettres que moi.** La police a été laissée de côté quand vous avez enregistré le fichier. Enregistrez-le à nouveau et cliquez sur **Oui, la partager**, si la licence de la police le permet.
