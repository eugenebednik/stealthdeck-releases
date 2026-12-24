---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Laisser un assistant IA créer des thèmes
order: 13
summary: Connectez Claude Desktop, Claude Code ou un autre assistant IA à StealthDeck, pour qu'il puisse faire un thème pour vous et vérifier son apparence.
translated-from: a19c5d0bc831aaf26e03cbd16eb73fb7b1d3e51f
---

Un assistant IA est un programme de votre ordinateur à qui vous écrivez, comme Claude Desktop ou Claude Code. Connecté à StealthDeck, il peut faire un thème pour vous directement dans StealthDeck. Vous écrivez votre souhait, comme « donne à mes boutons l'air de boutons d'arcade des années 80 », et l'assistant fait le thème, en regarde une image, corrige ce qui ne lui plaît pas, et l'enregistre.

Vous n'avez rien à copier ni à coller entre les deux. (Si vous préférez utiliser un chat d'IA sur un site web, lisez [Créer un thème avec un chat d'IA](make-a-theme-with-an-ai-chat.md).)

## Ce que l'assistant peut faire, et ne peut pas faire

Il **peut** :

- faire de nouveaux thèmes, et modifier les thèmes que vous avez faits ;
- copier un thème fourni avec StealthDeck, et modifier la copie ;
- dessiner une image d'arrière-plan, ou ajouter une image, une vidéo ou une police de votre ordinateur ;
- regarder une image d'un thème sur un téléphone ou une tablette ;
- montrer un thème dans la fenêtre de StealthDeck.

Il **ne peut pas** :

- modifier les thèmes fournis avec StealthDeck ;
- modifier vos mises en page, ni ce qu'envoie un bouton ;
- voir ou modifier vos téléphones et tablettes, ni en connecter de nouveaux ;
- appuyer sur quoi que ce soit dans votre jeu, ni en voir quoi que ce soit.

Chaque modification qu'il fait apparaît dans StealthDeck, avec un bouton **Annuler**.

## Avant de commencer

- StealthDeck est ouvert.
- Un assistant IA est installé sur le même ordinateur, comme Claude Desktop ou Claude Code. D'autres assistants marchent aussi, s'ils savent utiliser des « serveurs MCP » (la façon dont les assistants IA se connectent à d'autres programmes).

**StealthDeck du Mac App Store** ne peut pas le faire : Apple ne laisse aucun autre programme entrer dans une app qui vient de là. Si votre système indique que vous avez moins de 13 ans, StealthDeck ne le propose pas non plus. Lisez plutôt [Créer un thème avec un chat d'IA](make-a-theme-with-an-ai-chat.md).

## Étape 1 : Activer la connexion IA

La connexion IA est désactivée jusqu'à ce que vous l'activiez.

1. Dans StealthDeck, cliquez sur **Thèmes**, à gauche (sur le tableau de bord, sous **Menu**).
2. Cliquez sur **Nouveau thème**, puis sur **Créer un thème avec l'IA**.
3. Choisissez **Un assistant IA sur cet ordinateur** (sur un Mac : **Un assistant IA sur ce Mac**).
4. Cliquez sur **Activer**.

## Étape 2 : Connecter votre assistant

Vous ne le faites qu'une fois. Choisissez votre assistant dans StealthDeck, puis suivez ses étapes. Sous Linux, vous avez le choix entre **Claude Code** et **Un autre assistant**.

### Claude Desktop

1. Cliquez sur **Installer dans Claude Desktop**.
2. Claude Desktop s'ouvre et affiche StealthDeck. Cliquez sur son bouton d'installation.

Si Claude Desktop ne s'ouvre pas, vérifiez qu'il est installé sur cet ordinateur, puis cliquez à nouveau sur **Installer dans Claude Desktop**.

### Claude Code

1. Cliquez sur **Copier la commande**.
2. Ouvrez un terminal. (Sous Windows : appuyez sur la touche Windows, tapez **Terminal**, et appuyez sur Entrée. Sur un Mac : appuyez sur ⌘ et la barre d'espace, tapez **Terminal**, et appuyez sur Retour.)
3. Collez la commande avec Ctrl+V (sur un Mac, ⌘V ; dans un terminal Linux, Ctrl+Maj+V), et appuyez sur Entrée.
4. Redémarrez Claude Code. Il a maintenant StealthDeck dans tous vos projets.

### Un autre assistant

1. Cliquez sur **Copier la configuration**.
2. L'aide de votre assistant vous dit où ajouter un « serveur MCP » (MCP server). Collez-y la configuration.
3. Redémarrez votre assistant.

## Étape 3 : Demander à votre assistant

Quand l'assistant s'est connecté, StealthDeck affiche **Connecté**, avec le nom de l'assistant. (Sinon, demandez à votre assistant n'importe quoi sur StealthDeck : il se connecte alors.)

Écrivez votre souhait à l'assistant. Par exemple :

- « Fais-moi un thème StealthDeck avec de gros boutons d'arcade des années 80 sur un coucher de soleil néon. »
- « Copie Deep Space et donne-lui l'air d'un terminal informatique vert. »
- « Arrondis les boutons de mon thème Arcade 84, et montre-moi un aperçu sur ma tablette. »

L'assistant lit comment fonctionnent les thèmes StealthDeck, fait le thème, et en vérifie une image. Quand il a fini, trouvez le thème sur la page **Thèmes**, et choisissez-le pour votre téléphone ou votre tablette sur la page **Appareils**.

## Annuler une modification

Un thème modifié par l'assistant affiche **Modifié par votre assistant IA**.

- Cliquez sur **Annuler** pour remettre le thème comme il était avant que l'assistant le modifie.
- Si c'est l'assistant qui a fait le thème, **Annuler** le retire.

Dès que vous modifiez le thème vous-même, cet Annuler disparaît : c'est votre propre modification qui compte.

Il disparaît aussi quand StealthDeck s'arrête, par exemple au redémarrage de votre ordinateur ou lors d'une mise à jour de StealthDeck. Pour protéger un thème, cliquez sur **Faire une copie** avant de demander à l'assistant de le modifier.

## La désactiver

1. Cliquez sur **Thèmes**, puis sur le bouton de la connexion IA, sous **Nouveau thème**. Il indique **Connexion IA activée**, ou le nom de votre assistant dès qu'il y en a un de connecté.
2. Cliquez sur **Désactiver**.

L'assistant est déconnecté aussitôt, et ne peut plus se connecter tant que vous ne la réactivez pas. StealthDeck se souvient de votre choix à son prochain démarrage.

## Bon à savoir

- **Votre jeu reste privé.** Les assistants IA envoient d'habitude ce qu'ils voient aux ordinateurs de leur fabricant, sur internet. L'assistant ne reçoit donc jamais rien de votre jeu : les images qu'il regarde montrent des valeurs inventées, jamais les vôtres. Il n'apprend pas non plus le nom de votre ordinateur, vos appareils, ni votre phrase secrète.
- **Ce que l'assistant voit bien :** vos thèmes, les noms de vos images, vidéos et polices, et les images des thèmes qu'il demande, y compris toute image que vous utilisez en arrière-plan.
- **Seuls les programmes de cet ordinateur, lancés avec votre session,** peuvent se connecter. StealthDeck refuse tout le reste.
- **Vous devez avoir le droit d'utiliser les images.** Demandez à l'assistant de dessiner les siennes, pas de copier les illustrations d'un jeu : lisez [Images, vidéos et polices que vous pouvez utiliser et partager](pictures-videos-and-fonts.md).

## En cas de problème

**L'assistant dit « Open StealthDeck on this computer and switch on the AI connection » (ouvrez StealthDeck sur cet ordinateur et activez la connexion IA).** StealthDeck est fermé, ou la connexion IA est désactivée. Ouvrez StealthDeck et refaites l'étape 1.

**L'assistant dit que la fenêtre de StealthDeck n'a pas pu dessiner l'aperçu.** Ouvrez la fenêtre de StealthDeck, puis demandez à nouveau à l'assistant.

**Claude Desktop ou Claude Code dit que la connexion à StealthDeck n'a pas pu démarrer.** StealthDeck a peut-être changé de place, par exemple après une nouvelle installation. Dans Claude Desktop, refaites l'étape 2 : elle remplace l'ancienne configuration. Dans Claude Code, supprimez d'abord l'ancienne configuration, comme l'explique la réponse suivante.

**Claude Code dit « MCP server stealthdeck already exists » (le serveur MCP stealthdeck existe déjà).** Il a encore l'ancienne configuration. Collez cette commande dans un terminal, puis appuyez sur Entrée :

```
claude mcp remove --scope user stealthdeck
```

Refaites ensuite l'étape 2.

**Une modification de l'assistant est refusée avec une phrase.** StealthDeck vérifie chaque thème et dit ce qui ne va pas, comme `In "Arcade 84", buttons → on → glow is 60. It can be 0 to 40.` L'assistant le lit aussi, et corrige en général tout seul.

Plus d'aide : [En cas de problème](if-something-goes-wrong.md).
