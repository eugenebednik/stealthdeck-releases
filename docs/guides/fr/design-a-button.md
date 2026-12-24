---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Personnaliser un bouton
order: 8
summary: Donnez à un bouton son propre nom, ses mots, son icône et ses couleurs, une deuxième valeur, et choisissez ce qu'il envoie.
translated-from: 20af81502884d03df8f7297d5c6a49baf311fac8
---

Chaque bouton de vos propres tuiles, sous **Sur mesure**, peut avoir son propre look. Le bouton du train d'atterrissage peut dire DOWN et UP, montrer un petit dessin du train, briller en rouge, et montrer aussi votre hauteur au-dessus du sol.

Le look d'un bouton appartient à une **mise en page**, pas à un thème. Vous personnalisez donc les boutons sur la page Mises en page.

## Ouvrir le look d'un bouton

1. Cliquez sur **Mises en page**, à gauche (sur le tableau de bord : **Sur mesure**, **Ajouter ou retirer des tuiles**, puis **Toutes les mises en page**).
2. Cliquez sur une mise en page. Si elle est fournie avec StealthDeck, votre première modification va dans votre propre copie, et StealthDeck ouvre la copie.
3. Cliquez sur le bouton que vous voulez personnaliser, sur l'écran au milieu de la page. Un panneau nommé **Personnaliser ce bouton** s'ouvre.

![Le panneau Personnaliser ce bouton, avec le bouton du train d'atterrissage choisi](../images/design-this-button.png)

## Ce que vous pouvez changer

Ne changez que ce que vous voulez. Tout ce que vous laissez reste comme avant.

### Nom

**Nom** est le nom propre du bouton, comme « Train ». Il peut avoir jusqu'à 24 lettres. Laissez-le vide pour utiliser le nom de StealthDeck.

### Mots

**Mots** est ce que dit le bouton dans chaque état :

- **Activé**, comme DOWN pour le train d'atterrissage.
- **Désactivé**, comme UP.
- **En cours**, pendant qu'il change, comme WAIT.

Chaque mot peut avoir jusqu'à 12 lettres. Laissez-en un vide pour garder le mot de StealthDeck.

### Icône

Une icône est une petite image sur le bouton.

- Cliquez sur **Choisir une icône**, puis sur l'une des icônes de StealthDeck, comme le train d'atterrissage.
- Ou cliquez sur **Utiliser ma propre image…** et choisissez une petite image à vous. Une forme simple sur un fond transparent rend le mieux, par exemple un fichier PNG ou SVG.

### Deuxième valeur

**Deuxième valeur** ajoute au bouton une deuxième valeur, plus petite. Le bouton du train d'atterrissage peut par exemple montrer aussi votre altitude radar : votre hauteur au-dessus du sol. Cliquez dessus et choisissez une valeur dans la liste.

### Style

**Style** donne au bouton un look nommé du thème du téléphone, comme le bouton rond « big-red » du thème Arcade 84. Si le thème du téléphone n'a pas de style de ce nom, le bouton ressemble simplement aux autres.

### Couleurs propres

**Couleurs propres** donne à ce seul bouton ses propres couleurs, par exemple du jaune quand les lumières sont allumées. Ces couleurs passent avant celles du thème.

### Couleurs selon le niveau

Pour une valeur qui est un nombre, comme la vitesse, le carburant ou la coque, **Couleurs selon le niveau** dit quand la tuile passe à l'orange et quand elle passe au rouge. Tapez les niveaux dans l'unité de la valeur, comme m/s ou % :

- **Trop bas** : orange à un nombre ou en dessous, rouge à un nombre plus bas ou en dessous. Pour le carburant ou la coque.
- **Trop haut** : orange à un nombre ou au-dessus, rouge à un nombre plus haut ou au-dessus. Pour la vitesse ou la température.

Laissez une case vide pour n'y mettre aucun niveau. La tuile affiche aussi **BAS** ou **HAUT** à côté de son nom, pour que vous le sachiez sans regarder la couleur.

Quelques valeurs ont déjà des niveaux : ceux de CIG pour le carburant, la santé et l'oxygène, et ceux de StealthDeck pour la coque et les boucliers. Les cases les montrent. Changez-les pour cette seule tuile, ou cliquez sur **Utiliser les niveaux de StealthDeck** pour y revenir. La vitesse et l'altitude n'en ont pas : elles restent blanches tant que vous n'en tapez pas, car les vaisseaux sont trop différents pour qu'un même nombre convienne à tous.

StealthDeck vérifie chaque case pendant que vous tapez. Il vous prévient si quelque chose n'est pas un nombre, ou si le rouge arrivait avant l'orange.

### Ce qui est envoyé

**Ce qui est envoyé** est ce qui se passe dans le jeu quand vous appuyez sur le bouton.

- **Sa propre action** est le cas habituel. Le bouton fait ce qu'il montre : celui du train d'atterrissage actionne le train d'atterrissage.
- Vous pouvez aussi choisir toute autre action du jeu dans la liste, par son nom. Cela marche même pour les actions qui n'ont pas de valeur dans StealthDeck.
- **Rien (affiche seulement)** fait que le bouton montre sa valeur et n'envoie rien.

La liste des actions vient du jeu. Si elle est vide, lancez Star Citizen et laissez StealthDeck s'y connecter.

## Vos boutons sont sûrs

- **Un appui envoie une action, une seule fois.** StealthDeck n'appuie jamais sur rien tout seul : ni à intervalles réguliers, ni parce qu'une valeur change.
- **Les boutons sont désactivés jusqu'à ce que vous les activiez.** Un nouveau téléphone ou une nouvelle tablette ne peut qu'afficher des valeurs. Pour l'autoriser à actionner des boutons, cliquez sur **Appareils**, cliquez sur le téléphone et activez **Actionner les commandes du jeu**.
- **Le jeu doit aussi le permettre.** Dans Star Citizen, ouvrez Options › Comms, FOIP, VR & Head Tracking et mettez Game Telemetry Actions sur Yes.
- **StealthDeck vous prévient quand un bouton envoie autre chose que ce qu'il montre.** Par exemple : « Affiche Train d'atterrissage, envoie Lumières extérieures ». Vous le voyez sur le bouton dans l'éditeur, et avant d'ajouter une mise en page depuis un fichier. Si c'est voulu, tout va bien. Sinon, remettez **Ce qui est envoyé** sur **Sa propre action**.
- **Un thème ne peut jamais changer ce qu'envoie un bouton.** Vous seul le pouvez, ici.
- **Pour les boutons sur lesquels vous ne voulez pas appuyer par erreur,** activez **Maintenir pour envoyer**. Le téléphone n'envoie alors l'action qu'après un appui maintenu pendant une seconde et demie. Pour un nouveau bouton qui vous éjecte, évacue le vaisseau en urgence, le fait exploser ou largue sa cargaison, cette option est activée dès le départ.

## En cas de problème

- **Ma modification est allée dans une copie.** La mise en page est fournie avec StealthDeck, elle reste donc telle quelle. Votre modification est dans votre propre copie, que StealthDeck a ouverte.
- **Mes mots sont coupés.** Prenez des mots plus courts, ou donnez deux colonnes à la tuile.
- **Le bouton a un petit cadenas sur mon téléphone et ne fait rien.** Les boutons sont désactivés pour ce téléphone. Cliquez sur **Appareils**, cliquez sur le téléphone et activez **Actionner les commandes du jeu**.
- **J'appuie, mais rien ne se passe dans le jeu.** Vérifiez l'option du jeu : Options › Comms, FOIP, VR & Head Tracking › Game Telemetry Actions: Yes.
- **Le style n'apparaît pas.** Le thème du téléphone n'a pas de style de ce nom. Choisissez un autre thème pour le téléphone, ou ajoutez le style à son thème.
- **La liste de « Ce qui est envoyé » est vide.** StealthDeck n'est pas connecté au jeu. Lancez Star Citizen et attendez un instant.
- **Un bouton affiche un avertissement.** Il envoie autre chose que ce qu'il montre. Mettez **Ce qui est envoyé** sur **Sa propre action** si ce n'est pas voulu.
