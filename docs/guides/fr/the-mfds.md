---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Les MFD
order: 3
summary: Ce que montrent les écrans carrés d'un avion de chasse, comment les organiser, en mettre un dans sa propre fenêtre, ou les commander avec un cadre USB.
translated-from: dba1391e5248eea4d1cdfb4957b8afade954fb03
---

Les MFD sont les écrans carrés entourés de boutons que l'on voit dans les avions de chasse. Pour les voir, choisissez **MFD** en haut du tableau de bord, sur votre ordinateur, votre téléphone ou votre tablette. Pour revenir, choisissez **Panneau de verre** ou **Sur mesure**. Vous pouvez aussi poser des MFD sur ces deux-là : lisez [Modifier le Panneau de verre](change-the-glass-panel.md).

## Comment marche un MFD

Chaque MFD est un écran carré avec cinq boutons sur chaque côté.

- **La rangée du bas choisit la page.** Le dernier bouton est **MENU**, qui montre toutes les pages.
- **Les boutons des autres côtés actionnent des commandes.** À côté de chaque bouton se trouve son nom, comme **GEAR** (train d'atterrissage), et en dessous l'état de la commande dans le jeu, comme **SORTI**. Vert veut dire activé, rouge désactivé, et bleu clair en mouvement. **---** en gris veut dire que votre vaisseau n'a pas cette commande, ou que le jeu ne l'envoie pas.
- **Un cadre autour d'un nom** veut dire que cette commande est activée, ou que cette page est affichée.
- **Les deux bascules dans les coins** rendent l'écran plus sombre ou plus clair (**BRT**) et les inscriptions plus pâles ou plus vives (**SYM**).

Les boutons n'actionnent des commandes que lorsque les boutons sont activés : cliquez sur **Activer les boutons** en haut du tableau de bord.

Les pages :

| Page | Ce qu'elle montre | Ses boutons |
|---|---|---|
| **FLT** | Cap, vitesse, altitude, altitude radar, vitesse verticale, force G, angle de montée et vitesse de virage. | GEAR (train d'atterrissage), VTOL, CPLD (vol couplé), CRZ (croisière), LIM (limiteur de vitesse) |
| **SYS** | Énergie : générateurs, refroidisseurs, support de vie, capteurs, gravité, émetteurs de bouclier. Carburant hydrogène, carburant quantique et boost. | ENG, WPN, SHLD (énergie des moteurs, des armes et des boucliers), SHIP (énergie générale), LITE (lumières), DOOR (portes), LOCK (verrous), LAMP (amplification de lumière) |
| **SHLD** | Chaque face du bouclier, et la coque. | PWR (énergie des boucliers) |
| **WPN** | Réglage des armes, mode principal, armes prêtes, leurres et bruit. | GMBL (verrouillage du cardan), STAG (tir échelonné), PREC (lignes de précision), PIP (repère de visée unique), PWR (énergie des armes) |
| **QT** | Voyage quantique : son état, la charge, le calibrage, la destination, le temps restant, la distance et le carburant. | aucun |
| **IFCS** | Toutes les aides au vol, activées ou désactivées. | CPLD, ESP, GSAFE, GCMP (compensation de gravité), CRZ, LIM, PROX, STAB, CORE, WIND |
| **BIO** | Votre santé, l'oxygène, la faim, la soif, le pouls, les températures, la gravité, la pression de l'air, et si l'air est respirable. | aucun |
| **CHK** | Les vérifications de configuration de StealthDeck. Seulement sur l'ordinateur : un téléphone ou une tablette n'a pas cette page. | aucun |

Le jeu n'envoie ni tangage ni roulis. La page FLT montre donc votre **angle de montée** (FPA), calculé à partir de votre vitesse et de votre vitesse verticale, et votre **vitesse de virage**, calculée d'après la rapidité à laquelle votre cap change.

La vitesse s'affiche dans l'unité que vous avez choisie sous **Paramètres › Unités** : en m/s, sauf si vous avez choisi km/h ou mph. À partir de 100 000 m/s, elle est en km/s, ou en miles par seconde (mi/s) si vous avez choisi mph.

**Deux looks** : ouvrez **Thèmes** et cherchez **MFD sur cet ordinateur**, sous la liste. **Furtif** est gris et discret, **Vert** ressemble aux écrans d'un jet plus ancien.

## Les voyants d'alerte

Au-dessus des MFD se trouvent dix voyants d'alerte. Ce sont les alertes du jeu lui-même : énergie, armes, propulseurs, boucliers, refroidissement, moteur quantique, radar, proximité, impact et missile. Un voyant est éteint quand tout va bien. Il passe à l'orange pour un petit problème, et au rouge pour un grave. StealthDeck peut aussi les dire à voix haute : voyez [Alertes vocales](voice-warnings.md).

## Organiser les MFD

- **En déplacer un** : faites glisser la barre au-dessus. Un contour montre où il va se placer. Relâchez-le sur un autre MFD, et les deux échangent leurs places. Ou cliquez sur la barre et utilisez les touches fléchées.
- **Changer sa taille** : cliquez sur **−** ou **+** dans sa barre, ou faites glisser son coin inférieur droit. Les MFD voisins lui font de la place.
- **En ajouter un** : cliquez sur **Ajouter un MFD**, en haut à droite. Le tableau de bord en contient jusqu'à 8.
- **En retirer un** : cliquez sur la **×** de sa barre. Une confirmation est demandée.
- **Repartir du début** : cliquez sur **Rétablir les MFD**, en bas. Ils se retrouvent tous comme au départ. Ceux qui ont leur propre fenêtre reviennent aussi. Leurs pages ne changent pas. Le bouton apparaît dès que vous avez déplacé un MFD, changé sa taille ou ouvert un MFD dans sa propre fenêtre.

Les MFD restent toujours alignés, et aucun n'en cache un autre. Un MFD dans sa propre fenêtre laisse un emplacement vide sur le tableau de bord : il se déplace de la même façon. Maintenez **Maj** avec les touches fléchées pour déplacer ou redimensionner quatre fois plus vite. StealthDeck laisse les MFD là où vous les avez mis.

## Un MFD dans sa propre fenêtre

Cliquez sur la **flèche** dans la barre d'un MFD pour le sortir dans sa propre fenêtre. Placez cette fenêtre où vous voulez : sur un autre moniteur, ou à côté du jeu. StealthDeck la laisse là où vous l'avez mise et l'y rouvre la prochaine fois.

Pour remettre le MFD là d'où il vient, cliquez sur **Remettre à sa place**, en haut de sa fenêtre. Vous pouvez aussi y faire glisser la fenêtre :

- Il vient du tableau de bord de votre ordinateur : faites glisser la fenêtre sur la place vide qu'il y a laissée.
- Il vient d'un second écran, comme le XENEON EDGE : faites glisser la fenêtre n'importe où sur cet écran.

La place s'éclaire. Relâchez, et le MFD est de retour. Sous Linux, seul le bouton le fait.

Cliquez sur **Fenêtres et cadres USB**, en bas du tableau de bord. **MFD dans leur propre fenêtre** les énumère :

- **Toujours au premier plan** garde la fenêtre au-dessus des autres fenêtres, y compris celle du jeu. C'est activé au départ.
- Quand **Toujours au premier plan** est activé, choisissez ce que fait un clic dessus :
  - **Les boutons marchent, le jeu garde le focus** : ses boutons marchent pendant que vous jouez. Le jeu garde le clavier et la souris. Avec la souris : maintenez la touche du jeu pour le pointeur de souris, cliquez sur un bouton, relâchez la touche. La commande part alors. Sur un écran tactile, touchez simplement.
  - **Affichage seul** : les clics le traversent jusqu'au jeu, derrière. Pour déplacer à nouveau la fenêtre, repassez sur **Les boutons marchent**.
- **Le ramener** remet le MFD là d'où il vient. Fermer sa fenêtre fait la même chose.

Le jeu ne laisse des fenêtres au-dessus de lui que lorsqu'il tourne en mode **Borderless** (sans bordure) ou **Windowed** (fenêtré), dans ses réglages graphiques. En **Fullscreen** (plein écran), le jeu couvre toutes les fenêtres. Sur un Mac, une telle fenêtre reste au-dessus de vos autres programmes, sur tous les bureaux et même au-dessus de ceux en plein écran, et cliquer sur ses boutons ne prend jamais le clavier au programme où vous êtes.

Sous Linux, les fenêtres restent au premier plan sur la plupart des bureaux. Si le vôtre ne le permet pas, StealthDeck le dit au-dessus de la liste, avec ce qu'il faut installer. Quelques bureaux qui placent eux-mêmes toutes les fenêtres, comme Sway, peuvent quand même en décider autrement.

## Un cadre MFD USB

Un cadre MFD USB, comme le Thrustmaster MFD Cougar, peut appuyer sur les boutons d'un MFD du tableau de bord : ses vingt boutons de bordure appuient sur les vingt autour du MFD.

1. Branchez le cadre. Sur le tableau de bord, choisissez **MFD**, cliquez en bas sur **Fenêtres et cadres USB**, puis sur **Configurer un cadre MFD**.
2. Appuyez sur n'importe quel bouton du cadre. StealthDeck trouve de quel cadre il s'agit.
3. Choisissez le MFD qu'il commande.
4. Appuyez sur le bouton en haut à gauche du cadre, puis sur celui en bas à droite, comme le montre le dessin. La plupart des cadres numérotent leurs boutons de la façon habituelle, et StealthDeck les connaît alors tous les vingt. Si ce n'est pas le cas du vôtre, StealthDeck allume les boutons un par un : appuyez sur chacun, ou choisissez **Pas de bouton ici**.

Un bouton à côté d'un MFD change sa page ou actionne sa commande, exactement comme le ferait un clic. Il n'actionne des commandes que lorsque les boutons du tableau de bord sont activés. Le jeu garde le clavier et la souris : vous pouvez appuyer tout en volant. Si les boutons du cadre font aussi quelque chose dans les réglages de commandes du jeu, effacez-les là-bas, sinon un appui fera deux choses. (Si le cadre est branché sur un autre ordinateur que celui du jeu, comme un Mac, il n'y a rien à effacer : le jeu ne le voit pas.)

**Sous Linux**, certains systèmes ne laissent pas les programmes lire les manettes de jeu. Le .deb de StealthDeck s'en occupe. Si cela ne suffit pas, l'assistant affiche une commande : copiez-la, collez-la dans un terminal, appuyez sur Entrée et tapez votre mot de passe. Dès lors, toute personne dont la session est ouverte sur cet ordinateur peut lire ses manettes de jeu. L'assistant continue tout seul.

À côté de chaque cadre, **Commande** choisit un autre MFD, **Réapprendre** apprend à nouveau ses boutons, et **Retirer** l'oublie.

## Sur votre téléphone ou votre tablette

1. Dans l'app StealthDeck, touchez **MFD** en haut.
2. Choisissez quel MFD afficher. Un téléphone en montre un à la fois ; une tablette montre les trois côte à côte, s'ils tiennent, ou deux.
3. Touchez les boutons en bas d'un MFD pour changer de page. **MENU** les montre toutes.

Les boutons sur les côtés de chaque MFD montrent l'état de la commande qu'ils actionnent. Ils ne l'actionnent dans le jeu que lorsque les boutons sont activés pour ce téléphone ou cette tablette : activez-les sous **Appareils**, dans StealthDeck sur votre ordinateur. (Si le téléphone est connecté [directement au jeu](connect-without-the-pc.md), activez-les dans les Paramètres de l'application elle-même.) Un toucher, un appui. Si les boutons ont un petit cadenas, touchez-en un : il dit pourquoi.

**MFD sur cet appareil**, sur le même écran, change leur look sur cet appareil. Les MFD affichés, leurs pages et leur look restent sur ce téléphone ou cette tablette, à part du tableau de bord de votre ordinateur.
