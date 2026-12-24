---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Changer les couleurs
order: 4
summary: Choisissez vos propres couleurs pour les boutons activés, pour les mots et pour l'écran derrière eux.
translated-from: ece5cb6e599dcd94bbdfb96649e153beef6d2898
---

Un thème a neuf couleurs. Chacune a son propre rôle, comme « les boutons activés » ou « les mots ». Ce guide vous montre comment les changer.

Un thème change vos propres tuiles : choisissez **Sur mesure** en haut du tableau de bord, ou de l'application, pour les voir. Le Panneau de verre et les MFD gardent leur propre look.

## Changer une couleur

1. Cliquez sur **Thèmes**, à gauche (sur le tableau de bord, sous **Menu**).
2. Cliquez sur votre thème dans la liste. S'il porte la mention **Fourni avec StealthDeck**, votre première modification va dans votre propre copie, et StealthDeck ouvre la copie.
3. Cherchez **Couleurs**. C'est la première partie de l'éditeur de thèmes. Vous voyez les neuf couleurs. Chacune dit à quoi elle sert.
4. Cliquez sur la couleur que vous voulez changer. Un sélecteur de couleur s'ouvre.
5. Choisissez une nouvelle couleur. Ou, sans le sélecteur, tapez un code couleur comme `#FF3EA5` dans la case à côté de la couleur. L'aperçu du téléphone sur la page change tout de suite.
6. Changez toute autre couleur de la même façon. StealthDeck enregistre chaque modification au fur et à mesure.

![La partie Couleurs de l'éditeur de thèmes, avec neuf couleurs et le rôle de chacune](../images/theme-editor-colours.png)

## Les neuf couleurs

| Dans StealthDeck | Ce qu'elle colore | Dans un fichier de thème | Dans Deep Space |
|---|---|---|---|
| **Mise en évidence** | L'onglet choisi, l'hologramme, et la barre d'une valeur sans niveaux | `accent` | `#62E3FF` cyan |
| **Ce qui est activé** | Les boutons activés, et les valeurs dans leurs niveaux (sur le métal, elles ont la couleur **Texte**) | `on` | `#5BD98F` vert |
| **Ce qui est désactivé** | Le mot et le voyant de ce qui est désactivé | `off` | `#EE7480` rouge doux |
| **Ce qui est en cours de changement** | Quelque chose en cours, comme le train d'atterrissage qui sort ou un voyage quantique | `moving` | `#7CC4FF` bleu clair |
| **Valeurs à surveiller** | Une valeur au-delà de son niveau d'alerte, comme le carburant sous la moitié | `caution` | `#FFC15A` orange |
| **Problèmes et danger** | Une valeur au-delà de son niveau de danger, et des problèmes comme « pas de connexion » | `warning` | `#FF5C6C` rouge |
| **Texte** | Les mots principaux, et les valeurs sans niveaux | `text` | `#EEF3FF` blanc |
| **Noms et unités** | Les noms des tuiles, les unités et les indications | `dim` | `#9AA6C0` gris-bleu |
| **Derrière tout** | La couleur derrière tout le reste | `ground` | `#03050C` presque noir |

Vous n'avez besoin des noms de la troisième colonne que si vous écrivez un thème sous forme de texte. Quand vous cliquez, StealthDeck affiche des mots simples à la place.

## Ce que les couleurs vous disent

Dans Deep Space, et dans tout thème qui garde ces couleurs :

- **Vert** : activé, ou tout va bien.
- **Rouge** : désactivé, ou en danger. Agissez tout de suite.
- **Orange** : à surveiller, comme le carburant sous la moitié.
- **Bleu clair** : quelque chose est en cours, comme le train d'atterrissage qui sort ou un saut quantique.
- **Blanc** : une simple valeur, comme votre vitesse. Sur le métal, aussi un nombre dans ses niveaux.

Une valeur passe à l'orange à son niveau d'alerte et au rouge à son niveau de danger. Le mot **BAS** ou **HAUT** apparaît alors à côté de son nom, pour que vous le sachiez même sans la couleur. Les niveaux viennent du jeu de CIG (carburant : orange à 50 %, rouge à 20 %), de StealthDeck pour la coque et les boucliers (orange à 50 %, rouge à 25 %), ou de vous : lisez [Personnaliser un bouton](design-a-button.md) pour régler les niveaux d'une seule tuile, comme une vitesse que vous ne voulez pas dépasser.

Tant que l'énergie de votre vaisseau est coupée, StealthDeck ne signale pas un carburant ou des boucliers à 0 %, et il ne signale pas non plus les boucliers que vous avez coupés en mode NAV.

## Qu'est-ce qu'un code couleur ?

Un code couleur est un `#` suivi de six chiffres et lettres, comme `#FF3EA5` (rose vif).

- Les deux premiers disent combien il y a de rouge, les deux suivants combien de vert, les deux derniers combien de bleu.
- `00` veut dire rien et `FF` veut dire le maximum. `#000000` est donc le noir et `#FFFFFF` le blanc.

Vous n'avez pas à les calculer. Choisissez une couleur dans le sélecteur de StealthDeck, ou cherchez « sélecteur de couleur » sur le web et copiez le code affiché.

## Conseils pour des couleurs qui marchent

- **Les mots doivent être faciles à lire.** Prenez des mots clairs sur un écran sombre, ou des mots sombres sur un écran clair. Tenez votre téléphone à bout de bras : pouvez-vous encore lire les plus petits mots ?
- **« Activé », « désactivé » et « en cours » doivent être différents, tout comme « à surveiller » et « danger ».** Si deux d'entre eux sont proches, vous ne pouvez pas les distinguer d'un coup d'œil. StealthDeck vous prévient quand deux couleurs se ressemblent trop.
- **Vérifiez aussi dans le noir.** Beaucoup de gens jouent dans une pièce sombre. Des couleurs très vives peuvent éblouir.
- **Vous avez une image ?** StealthDeck peut choisir pour vous des couleurs de votre image d'arrière-plan. Il garde le vert, le rouge, l'orange et le bleu clair tels quels, pour qu'ils gardent le même sens. Lisez [Utiliser votre image ou votre vidéo comme arrière-plan](background-picture-or-video.md).

## Des couleurs pour un seul bouton

Un bouton peut avoir ses propres couleurs, comme un gros bouton rouge pour le train d'atterrissage. Lisez [Personnaliser un bouton](design-a-button.md).

## En cas de problème

- **Ma modification est allée dans une copie.** Le thème est fourni avec StealthDeck, il reste donc tel quel. Votre modification est dans votre propre copie, que StealthDeck a ouverte. Pour lui donner un nom, cliquez sur le crayon à côté de son nom.
- **StealthDeck n'accepte pas mon code couleur.** Écrivez `#`, puis six chiffres ou lettres de A à F, comme `#62E3FF`. Sans espaces.
- **Les mots sont difficiles à lire.** Rendez la couleur `text` plus claire sur un écran sombre, ou plus foncée sur un écran clair. Si vous avez une image derrière les tuiles, poussez **Assombrir** vers la droite.
- **Mon téléphone affiche encore les anciennes couleurs.** Ouvrez **Appareils**, cliquez sur votre téléphone et vérifiez que ce thème est choisi sous **Thème**. Sur le téléphone, choisissez **Sur mesure** en haut.
