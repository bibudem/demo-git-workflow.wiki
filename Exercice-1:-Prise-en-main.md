# Exercice 1: Prise en main

## Objectif

Prise en main d'un dépôt Git et premier `commit`

## Prérequis

1. Créer un dossier `projets` à la racine d'un disque dédié aux données si vous en avez un, autrement, sur `c:\projets`
2. Disposer d'un bon éditeur de texte. On vous recommande fortement [Visual Studio Code](https://code.visualstudio.com/) de Microsoft
3. Git doit être installé sur votre poste. Il existe plusieurs manières d'installer Git, mais on vous propose [Git for Windows](https://git-scm.com/download/win)
4. Il existe [plusieurs utilitaires GUI qui permettent d'exécuter des commandes Git via une interface graphique](https://git-scm.com/downloads/guis). Si vous voulez en ajouter un sur votre poste, nous vous recommandons [TortoiseGit](https://tortoisegit.org/)

## Exercice

Nous avons créé un site Web statique constitué d'une page d'accueil et de 3 pages. Le dépôt du projet est situé à:

https://github.com/bibudem/demo-git-workflow

De plus, le site est consultable directement sur GitHub (grâce à GitPages) à l'adresse: https://bibudem.github.io/demo-git-workflow/

Votre travail consiste à clôner le dépôt, faire quelques modifications et les verser dans le dépôt.

### Clôner le dépôt

#### Avec TortoiseGit

1. Aller sur le dépôt GitHub https://github.com/bibudem/demo-git-workflow
2. Copier l'adresse de clônage via le bouton `<> Code` > `HTTPS`
3. Ouvrir l'explorateur Windows dans votre dossier `projets`, puis clique-droit de la souris > `Git Clone...` > `OK`

#### Avec la commande git

1. Ouvrir votre invite de commandes préférée, puis dirigez-vous dans votre dossier `projets`
2. Exécutez la commande: `git clone https://github.com/bibudem/demo-git-workflow`

Une fois le clônage fait, vous disposerez d'une copie des sources du projet dans le dossier `projets\demo-git-workflow`

### Modifications de fichiers

En vous aidant de la navigation sur le site (https://bibudem.github.io/demo-git-workflow/), identifiez des changements à apporter au site. Chaque changement correspond à une "tâche" à faire dans le projet. Normalement, cette tâche découlerait d'un besoin: une nouvelle fonctionnalité à ajouter, un bug à corriger, etc. Dans le cadre de cet exercice, nous n'allons faire que des modifications aux fichiers déjà existants dans le projet. Ici une tâche peut se traduire par _Modifier le titre de la page x_, _ajouter un paragraphe à tel endroit_, r_emplacer telle image par une nouvelle_ (avec le même nom de fichier), etc. Vous pouvez apporter des modifications à plus d'un fichier. Par exemple, _Renommer le titre de telle section_ (ce qui implique de renommer la section dans toutes les pages du site). En situation normale, il est courant d'apporter des modifications à plusieurs fichiers, en autant que ces modifications se rapportent toutes à la même et unique tâche originale. Pour chaque tâche, vous ferez un seul `commit`.

Une bonne façon de vous aider est d'ouvrir le projet dans Visual Studio Code (soit par le clic-droit de la souris dans le dossier du projet, puis `Ouvrir avec Code`, ou à partir du menu `Fichier` > `Ouvrir le dossier...`).

### Commit

Une fois votre tâche terminée, il y aura un ou plusieurs fichiers modifiés. Nous allons créer un `commit` afin de sauvegarder les changements dans Git. Pour chaque commit, vous devrez rédiger un (très) bref message. Limitez la longueur maximale de votre message à 50 caractères. On ajoutera des bonnes pratiques concernant les messages de `commit`s dans les prochains exercices.

#### Avec TortoiseGit

- Clic-droit dans le dossier racine du projet (`projets\demo-git-workflow`), puis `Git Commit -> "main"...`
- Inscrivez votre message
- `Commit & Push`

Cette dernière commande combine en une seule action 2 fonctions Git, soit le `commit` et le `push`, ce dernier étant le transfert des fichier depuis votre dossier du projet vers le dépôt GitHub.

#### Avec la commande git

- D'abord ajouter les changements à l'index de commit: `git add .`
- Le commit: `git commit -m "votre message"`
- Puis le push: `git push`
- Puisque vous poussez des changements pour la première fois, il vous sera demandé de vous authentifier auprès de GitHub

### Visualisation des changements

Github Pages requière quelques minutes afin de mettre les changements en ligne. En une dizaine de minutes, vous pourrez confirmer que vous avez bel et bien bouclé le cycle en consultant le site du projet:

https://bibudem.github.io/demo-git-workflow/