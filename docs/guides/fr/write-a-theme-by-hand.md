---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Écrire un thème à la main
order: 14
summary: Écrivez un thème dans un court fichier texte, avec vos images à côté, et ajoutez-le à StealthDeck.
translated-from: b354943a215e7c2bb87cd81846decd193467c262
---

Un thème est un court fichier texte. Si vous aimez taper, vous pouvez en écrire un vous-même dans un simple éditeur de texte, comme le Bloc-notes de Windows. Ce guide vous montre comment.

## Les mots que vous rencontrerez

- **Fichier :** une chose enregistrée sur votre ordinateur, comme une photo ou un texte. Il a un nom, comme `theme.json`.
- **Dossier :** un endroit de votre ordinateur qui contient des fichiers, comme un tiroir.
- **JSON :** une façon d'écrire des réglages sous forme de texte. Les noms et les mots vont entre "guillemets", un `:` suit chaque nom, une `,` sépare deux réglages, et les accolades `{ }` tiennent ensemble un groupe de réglages.

## Étape 1 : Créer un dossier

1. Sur votre ordinateur, créez un nouveau dossier, par exemple sur votre bureau. Appelez-le `My Theme`.
2. À l'intérieur, créez un autre dossier nommé `pictures`.
3. Mettez votre image d'arrière-plan dans le dossier `pictures`, par exemple `sunset.png`.

Votre dossier ressemble maintenant à ceci (vous écrirez `theme.json` à l'étape 2) :

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## Étape 2 : Écrire le thème

Ces étapes sont pour Windows. Sur un autre ordinateur, seul l'éditeur de texte change :

- **Mac** : ouvrez **TextEdit** et cliquez d'abord sur **Format** › **Convertir au format Texte**. Écrivez le thème que vous voyez plus bas, puis enregistrez-le sous le nom `theme.json` dans votre dossier `My Theme`. Si TextEdit demande quelle extension utiliser, cliquez sur **Utiliser .json**.
- **Linux** : prenez n'importe quel éditeur de texte et enregistrez le fichier sous le nom `theme.json` dans votre dossier `My Theme`.

Sous Windows :

1. Ouvrez le **Bloc-notes**.
2. Tapez ou copiez le plus petit des thèmes :

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   Les deux premières lignes sont les seules dont un thème a besoin. Tout ce que vous laissez de côté reste comme dans Deep Space, un des thèmes de StealthDeck. Ce thème ne fait que mettre la mise en évidence en rose vif.
3. Cliquez sur **Fichier** › **Enregistrer sous**.
4. Ouvrez votre dossier `My Theme`.
5. À côté de « Type », choisissez **Tous les fichiers**.
6. Tapez `theme.json` comme nom de fichier.
7. À côté de « Encodage », choisissez **UTF-8**, et cliquez sur **Enregistrer**.

## Étape 3 : L'ajouter à StealthDeck

1. Dans StealthDeck, cliquez sur **Thèmes**, à gauche (sur le tableau de bord, sous **Menu**).
2. Cliquez sur **Nouveau thème**, puis sur **Ajouter depuis un fichier**.
3. Ouvrez votre dossier `My Theme`, cliquez sur `theme.json`, puis sur **Ouvrir**. StealthDeck montre l'étape **Vérifier** : le nom du thème, et tout ce qui ne va pas. Ou bien, à la place des étapes 2 et 3, faites glisser `theme.json` sur la fenêtre de StealthDeck et lâchez.
4. Cliquez sur **Ajouter à StealthDeck**. Votre thème est maintenant dans la liste.

StealthDeck trouve tout seul les images dans le dossier à côté de `theme.json`.

**StealthDeck du Mac App Store** ne peut pas le faire : Apple ne laisse une app qui vient de là ouvrir que les fichiers que vous choisissez. À l'étape **Vérifier**, cliquez sur **Choisir…** à côté de chaque image, et choisissez-la.

## Un thème complet, avec une image

Voici un thème avec presque tout. Changez les valeurs à votre goût.

```json
{
  "stealthdeck": "theme",
  "version": 1,
  "name": "Sunset Console",
  "author": "Your name",
  "about": "Raised buttons that glow pink, on my own sunset photo.",
  "colours": {
    "accent": "#FF3EA5",
    "on": "#3DF2A0",
    "off": "#FF7A93",
    "moving": "#5CD3FF",
    "caution": "#FFD23F",
    "warning": "#FF5A4E",
    "text": "#FFF4E0",
    "dim": "#B8A6D9",
    "ground": "#140A24"
  },
  "background": { "kind": "picture", "file": "pictures/sunset.png", "fit": "fill", "darken": 30 },
  "fonts": { "text": "Press Start 2P", "numbers": "DSEG7", "capitals": true },
  "tiles": {
    "surface": "solid",
    "colour": "#2A1E3F",
    "corners": 4,
    "edge": 2,
    "edgeColour": "#000000",
    "raised": 6,
    "shadow": 0,
    "light": "fill",
    "press": "sink",
    "textSize": "small"
  },
  "buttons": {
    "on": { "colour": "#FF3EA5", "textColour": "#140A24", "glow": 18 },
    "moving": { "colour": "#5CD3FF", "textColour": "#140A24" }
  },
  "readings": { "raised": 0, "surface": "outline", "edgeColour": "#B8A6D9" },
  "styles": {
    "big-red": { "colour": "#C8102E", "on": { "colour": "#FF2A44" }, "corners": 40 }
  }
}
```

Ce que veulent dire les parties :

- **`colours`** : les neuf couleurs. Lisez [Changer les couleurs](change-the-colours.md).
- **`background`** : ce qui est derrière les tuiles. `"file"` est le nom de l'image dans le dossier de votre thème : `pictures/sunset.png`. `"darken": 30` la rend 30 % plus sombre.
- **`fonts`** : les lettres. Écrivez le nom d'une police exactement comme dans [Choisir les polices](choose-fonts.md).
- **`tiles`** : l'apparence de toutes les tuiles. `"surface": "solid"` enlève le verre. `"raised": 6` fait ressortir les tuiles comme de vrais boutons.
- **`buttons`** : les changements pour les tuiles sur lesquelles vous pouvez appuyer. Ce qui est dans `"on"` ne s'applique que lorsqu'un bouton est activé.
- **`readings`** : les changements pour les tuiles qui ne montrent qu'une valeur.
- **`styles`** : des looks nommés, que vous pouvez donner à certains boutons sous **Style**.

Toutes les clés, toutes les valeurs et toutes les limites sont dans [Le fichier de thème, en entier](../../themes.md).

## Les règles qu'on oublie facilement

- Écrivez `colours` et `colour`, pas `colors` ni `color`.
- Mettez une `,` entre deux réglages, mais pas après le dernier d'un groupe.
- Utilisez des guillemets droits `"`, pas des guillemets courbes `“ ”`. Le Bloc-notes utilise des guillemets droits ; certains traitements de texte non, alors n'écrivez pas un thème dans Word.
- Écrivez les images avec des `/` entre les dossiers : `pictures/sunset.png`. Jamais une adresse web, et jamais un chemin qui commence par `C:` ou `/`.
- Les nombres n'ont pas de guillemets : `"darken": 30`, pas `"darken": "30"`.

## Faire des modifications

Pour modifier votre thème, changez `theme.json` dans votre éditeur de texte, enregistrez-le, et ajoutez-le à nouveau avec **Ajouter depuis un fichier**. StealthDeck l'ajoute comme un nouveau thème et met « 2 » après le nom. Supprimez l'ancien avec **Supprimer le thème**.

Ou changez le reste en cliquant dans StealthDeck : c'est maintenant un thème comme les autres.

## Une aide pour ceux qui aiment les outils

Des éditeurs gratuits comme Visual Studio Code peuvent vérifier un thème pendant que vous tapez. Ils utilisent le fichier [theme.schema.json](../../theme.schema.json) de la documentation de StealthDeck. Dans Visual Studio Code, ouvrez les paramètres, cherchez « json schemas », et reliez `theme.json` à ce fichier. L'éditeur souligne alors les erreurs et explique chaque réglage quand vous le pointez.

## En cas de problème

- **StealthDeck dit que quelque chose ne va pas.** Il nomme le thème, l'endroit et ce qu'il faut faire, comme `Dans « Sunset Console », buttons → on → glow : 60. Valeurs possibles : de 0 à 40.` Corrigez cet endroit dans le fichier, enregistrez, et ajoutez à nouveau le fichier.
- **StealthDeck dit que le fichier n'est pas un thème, ou ne peut pas le lire.** Vérifiez les virgules, les guillemets et les accolades. Une `,` manquante ou une `,` en trop avant `}` est l'erreur la plus courante.
- **StealthDeck dit qu'une image manque encore, ou qu'il n'a pas pu la lire.** Vérifiez que l'image est dans le dossier `pictures`, et que son nom dans `theme.json` est exactement le même, majuscules comprises. Ou cliquez sur **Choisir…** à côté de l'image, et choisissez-la : dans StealthDeck du Mac App Store, c'est la seule façon.
- **Je ne trouve pas theme.json dans la fenêtre des fichiers.** Le Bloc-notes l'a peut-être enregistré sous le nom `theme.json.txt`. Enregistrez-le à nouveau avec « Type » sur **Tous les fichiers**. Sur un Mac, son nom se termine peut-être par `.txt` : enregistrez-le à nouveau, et cliquez sur **Utiliser .json**.
- **Autre chose.** Lisez [En cas de problème](if-something-goes-wrong.md).
