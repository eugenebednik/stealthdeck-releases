---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: En cas de problème
order: 3
summary: Que faire quand StealthDeck n'affiche pas de valeurs, quand un bouton ne fait rien ou quand un message dit que quelque chose ne va pas.
translated-from: 53f4bf16e4f068b8dc0b1fc29f002d5072d02edd
---

Cherchez ci-dessous ce que vous voyez et ce qu'il faut faire. Les problèmes les plus fréquents viennent en premier.

## StealthDeck n'affiche rien du jeu

- **Une barre en haut dit que quelque chose ne va pas.** Elle indique la seule chose à faire et disparaît toute seule dès que cela marche. Vos téléphones et tablettes affichent la même barre. Lisez [Préparer le jeu](set-up-the-game.md).
- **Il est écrit « Connecté », mais aucune valeur ne s'affiche.** Entrez dans le monde du jeu et prenez place dans votre vaisseau : vos valeurs s'affichent alors. Dans le menu du jeu et sur ses écrans de chargement, il n'y a encore rien à afficher.
- **Cela marchait jusqu'à la mise à jour du jeu.** Cette version de StealthDeck ne peut peut-être pas lire la nouvelle version du jeu. Cherchez une nouvelle version de StealthDeck : dans **Paramètres**, cliquez sur **Rechercher des mises à jour**. S'il n'y en a pas encore, regardez à nouveau dans quelques jours.
- **Mes propres tuiles ne sont pas là.** Elles sont sous **Sur mesure**. Choisissez-le en haut du tableau de bord, ou de l'application sur votre téléphone ou votre tablette.

## Un bouton ne fait rien

- **Dans le tableau de bord sur votre ordinateur.** Au début, ses boutons sont désactivés. Cliquez sur **Activer les boutons** en haut du tableau de bord. Lisez [Le tableau de bord sur votre ordinateur](the-deck.md).
- **Sur un téléphone ou une tablette, les boutons ont un petit cadenas.** Touchez-en un : il dit pourquoi. Sur un nouveau téléphone ou une nouvelle tablette, les boutons sont désactivés au début. Dans StealthDeck sur votre ordinateur, ouvrez **Appareils**, cliquez sur le téléphone ou la tablette et activez **Actionner les commandes du jeu**. Si l'appareil se connecte directement au jeu, l'interrupteur est dans les Paramètres de l'application elle-même : lisez [Connecter votre téléphone directement au jeu](connect-without-the-pc.md).
- **Les boutons sont activés, mais rien ne se passe dans le jeu.** Dans Star Citizen, ouvrez Options › Comms, FOIP, VR & Head Tracking et mettez Game Telemetry Actions sur Yes. Tant qu'aucun appui n'a marché, Paramètres › Vérifications de configuration affiche « Pas encore confirmé » pour les boutons, et les Paramètres de l'application sur le téléphone aussi.
- **Le bouton indique MAINTENIR.** Gardez-le appuyé une seconde et demie. Un appui court n'y fait rien, et c'est voulu.

## Messages sur un fichier de thème

Ils apparaissent quand vous ajoutez un thème avec **Nouveau thème** › **Ajouter depuis un fichier** ou **Coller un thème**. Chacun nomme d'abord le thème, puis l'endroit dans le fichier. Les flèches `→` montrent le chemin jusqu'à cet endroit : par exemple, `buttons → on → glow` veut dire « dans buttons, dans on, la valeur glow ».

### Un nombre est trop grand ou trop petit

`Dans « Arcade 84 », buttons → on → glow : 60. Valeurs possibles : de 0 à 40.`

**Ce que cela veut dire :** le nombre est en dehors de ce que StealthDeck peut dessiner. **Que faire :** remplacez-le par un nombre compris dans les limites indiquées. Les nombres sont entiers, sans guillemets.

| Réglage | De | À |
|---|---|---|
| `corners` | 0 (carré) | 40 (tout rond) |
| `edge` | 0 | 8 |
| `raised` | 0 (plat) | 10 |
| `shadow` | 0 | 40 |
| `glow` | 0 | 40 |
| `darken` | 0 | 90 |
| `blur` | 0 | 40 |

### Une couleur que StealthDeck ne connaît pas

`Dans « Arcade 84 », colours → accent : "neon pink". StealthDeck ne connaît pas cette couleur. Écrivez-la comme #FF3EA5.`

**Ce que cela veut dire :** les couleurs s'écrivent avec un code, ou avec l'un des noms de couleurs du web. **Que faire :** écrivez un `#` et six chiffres ou lettres de A à F, comme `#FF3EA5`. Les noms de couleurs en anglais, comme `"hotpink"` ou `"black"`, marchent aussi. Lisez [Changer les couleurs](change-the-colours.md).

### Une adresse web

`Dans « Arcade 84 », background → file : "https://…". StealthDeck ne télécharge jamais rien : placez l'image dans le dossier du thème et écrivez son nom, comme "pictures/sunset.png".`

**Ce que cela veut dire :** un thème n'envoie jamais StealthDeck chercher quelque chose sur internet, donc une adresse web ne peut pas marcher. **Que faire :** téléchargez l'image vous-même (si vous avez le droit de l'utiliser), mettez-la dans le dossier `pictures` du thème, et écrivez son nom : `"pictures/sunset.png"`. Un nom ne peut pas non plus commencer par `/` ou `C:`, ni contenir `..`.

### Une image qui n'est pas encore là

`pictures/sunset-grid.png manque encore. Sans lui, le thème affiche à la place le champ d'étoiles ou le verre de StealthDeck.`

**Ce que cela veut dire :** le thème nomme une image, mais l'image n'est pas venue avec lui. C'est normal pour un thème collé depuis un chat d'IA. **Que faire :** choisissez l'image quand StealthDeck la demande. Si vous ne l'avez pas, demandez-la à la personne qui a fait le thème, ou choisissez une image à vous.

### Un mot que StealthDeck ne connaît pas

**Ce que cela veut dire :** le fichier contient un réglage qui ne fait pas partie d'un thème, souvent à cause d'une faute de frappe. StealthDeck dit de quel mot il s'agit. **Que faire :** comparez l'orthographe avec [Le fichier de thème, en entier](../../themes.md). Le plus courant : écrivez `colours` et `colour`, pas `colors` ni `color`. StealthDeck vous donne lui-même cette indication.

### StealthDeck ne peut pas lire le fichier

**Ce que cela veut dire :** le texte n'est pas écrit comme un thème doit l'être : souvent, il y a une virgule en trop ou en moins, ou il manque un guillemet ou une accolade. **Que faire :** regardez près de l'endroit que nomme StealthDeck. Mettez une `,` entre deux réglages, mais pas après le dernier d'un groupe. Utilisez des guillemets droits `"`. Lisez [Écrire un thème à la main](write-a-theme-by-hand.md).

### StealthDeck n'a trouvé aucun thème dans le texte collé

**Ce que cela veut dire :** il n'y a pas de thème dans le texte collé. **Que faire :** copiez à nouveau toute la réponse du chat d'IA, y compris le bloc de code. Lisez [Créer un thème avec un chat d'IA](make-a-theme-with-an-ai-chat.md).

## Images, vidéos et polices

| Problème | Que faire |
|---|---|
| StealthDeck dit qu'il ne peut pas lire une photo d'iPhone (HEIC). | Enregistrez d'abord la photo en JPEG. Lisez « Photos d'un iPhone (HEIC) » dans [Utiliser votre image ou votre vidéo comme arrière-plan](background-picture-or-video.md). |
| L'image est trop grande. | Prenez-en une de 40 Mo et 8192 × 8192 points au plus. |
| La vidéo est trop grosse ou trop longue. | Prenez une vidéo MP4 de 100 Mo et 60 secondes au plus. |
| La vidéo n'est pas acceptée. | Elle doit être en MP4 (H.264 ou HEVC). Beaucoup d'applications vidéo peuvent enregistrer en MP4. |
| La police n'est pas acceptée. | Ce doit être un fichier `.ttf` ou `.otf` de 30 Mo au plus. Les fichiers `.woff` ne marchent pas. |
| StealthDeck ne supprime pas une image, une vidéo ou une police. | Un thème ou une mise en page s'en sert encore ; StealthDeck dit lequel. Choisissez d'abord autre chose à cet endroit, puis supprimez-la. |
| Les nombres montrent des formes étranges. | DSEG7 ne contient que des chiffres. Utilisez-la pour **Nombres**, pas pour **Mots**. |

## Limites

StealthDeck garde les choses à des tailles qu'un téléphone peut bien afficher.

| Quoi | Limite |
|---|---|
| Le nom d'un thème ou d'une mise en page | de 1 à 40 caractères |
| Qui a fait un thème (`author`) | jusqu'à 60 caractères |
| La phrase d'un thème sur lui-même (`about`) | jusqu'à 200 caractères |
| Le nom propre d'un bouton | jusqu'à 24 caractères |
| Les mots propres d'un bouton (Activé, Désactivé, En cours) | jusqu'à 12 caractères chacun |
| Styles nommés dans un thème | jusqu'à 32 ; un nom fait de 1 à 24 petites lettres, chiffres et `-` |
| Tuiles dans une mise en page | jusqu'à 48 |
| Mises en page (onglets) sur un téléphone | de 1 à 5 |
| Mises en page (onglets) sur une tablette | de 1 à 6 |
| Téléphones et tablettes associés à un ordinateur | jusqu'à 8. Pour en associer un autre, retirez-en un dans Appareils. |
| Un fichier `.stealthdeck` | jusqu'à 16 thèmes, 16 mises en page, 100 images, vidéos et polices, et 200 Mo en tout |

## Quand vous fermez la fenêtre

Sous Windows, et sous Linux quand StealthDeck a une icône à côté de l'horloge, il continue de tourner pour vos téléphones et tablettes après la fermeture de sa fenêtre. Pour le quitter, faites un clic droit sur cette icône (sous Windows, elle est peut-être derrière la petite flèche) et choisissez **Quitter StealthDeck**.

Sur un Mac, il continue aussi de tourner. Pour revoir la fenêtre, cliquez sur StealthDeck dans le Dock. Pour le quitter, cliquez sur son icône dans la barre des menus, en haut de l'écran, et choisissez **Quitter StealthDeck**.

Sous Linux sans cette icône, StealthDeck pose la question chaque fois que vous fermez la fenêtre : **Laisser tourner** ou **Quitter**. Pour revoir la fenêtre s'il tourne encore, lancez StealthDeck à nouveau.

## Dans l'éditeur de thèmes

- **Ma modification est allée dans une copie.** Le thème est fourni avec StealthDeck, il reste donc tel quel. Votre modification est dans votre propre copie, que StealthDeck a ouverte.
- **StealthDeck dit que « activé » et « en cours de changement » se ressemblent trop.** Choisissez pour ce qui change une couleur qui se distingue mieux de celle de ce qui est activé.
- **Les mots sont difficiles à lire.** Rendez les mots plus clairs sur un écran sombre, ou plus sombres sur un écran clair. S'il y a une image derrière, poussez **Assombrir** vers la droite.
- **Un thème que j'ai ajouté s'appelle « Arcade 84 2 ».** Il y avait déjà un thème de ce nom. Rien n'a été remplacé. Renommez l'un des deux, ou supprimez celui dont vous ne voulez pas.
- **Un thème ne donne pas ce que vous voulez.** Repartez d'un thème qui marche. Cliquez sur un thème fourni avec StealthDeck, cliquez sur **Faire une copie**, et changez une seule chose à la fois. Vous verrez ainsi tout de suite quelle modification cause le problème.

## Sur la page Mises en page

- **Un bouton porte un avertissement.** Il envoie autre chose que ce qu'il montre. Si ce n'est pas voulu, ouvrez **Personnaliser ce bouton** et mettez **Ce qui est envoyé** sur **Sa propre action**.

## Sur le téléphone

Cette partie concerne un téléphone ou une tablette associé à StealthDeck sur votre ordinateur. Si le vôtre se connecte directement au jeu, voyez [Connecter votre téléphone directement au jeu](connect-without-the-pc.md).

- **Le téléphone affiche encore l'ancien look.** Ouvrez **Appareils**, cliquez sur le téléphone et regardez son **Thème**. Vérifiez que le téléphone est connecté.
- **L'arrière-plan ne bouge pas.** Dans StealthDeck sur votre ordinateur, ouvrez **Thèmes**, cliquez sur le thème que le téléphone utilise et activez **Arrière-plan animé** sous **Arrière-plan**. Si le thème est fourni avec StealthDeck, la modification va dans votre propre copie : ouvrez **Appareils**, cliquez sur le téléphone et choisissez la copie comme **Thème**. Un téléphone réglé pour réduire les animations garde l'arrière-plan immobile.
- **La batterie se vide vite.** Désactivez **Arrière-plan animé** au même endroit.
- **Un bouton a un petit cadenas ou ne fait rien.** Lisez « Un bouton ne fait rien » en haut de cette page.
- **L'application parle une autre langue que celle que je veux.** Elle parle la langue de StealthDeck sur votre ordinateur. Pour en choisir une pour ce téléphone seulement, touchez le menu en haut à gauche. Il ouvre les Paramètres. Touchez alors **Changer la langue** sous **Langue**.
- **Le style d'un bouton n'apparaît pas.** Le thème du téléphone n'a pas de style de ce nom. Le bouton ressemble alors aux autres.
- **Le téléphone ne se connecte pas du tout.** Lisez [Si le téléphone ne se connecte pas](phone-cannot-connect.md).

## Alertes vocales

- **Je n'entends rien.** Voyez « Vous n'entendez rien ? » dans [Alertes vocales](voice-warnings.md).
- **La voix parle une autre langue.** Les styles F/A-18 et F-16 parlent toujours anglais : choisissez-en un autre sous **Façon de parler**. Les autres parlent la langue que vous avez choisie pour StealthDeck.
- **J'entends chaque alerte deux fois.** Votre ordinateur et un téléphone parlent tous les deux. Désactivez les alertes sur l'un d'eux, sous **Paramètres › Alertes vocales** de cet appareil.

## Le fichier des problèmes

Quand quelque chose ne va pas dans StealthDeck, il le note sur une ligne dans un petit fichier texte, `stealthdeck-problems.txt`. Pour voir ce fichier, ouvrez cette page dans StealthDeck, sous **Aide**, et cliquez à la fin sur **Afficher le fichier des problèmes**. Le dossier qui contient le fichier s'ouvre.

- **Ce qu'il dit.** Quand quelque chose n'a pas marché, et dans quelle partie de StealthDeck. Il ne contient rien du jeu, rien de ce que vous avez écrit, ni phrase secrète, ni noms, ni adresses.
- **Qui le voit.** Vous seul. Le fichier reste sur votre ordinateur, et StealthDeck ne l'envoie jamais. Si quelqu'un vous aide à régler un problème, vous pouvez le lui montrer si vous le voulez.
- **Sa taille.** Il reste petit : les lignes les plus anciennes disparaissent d'elles-mêmes. Vous pouvez aussi supprimer le fichier à tout moment.
