# Exercice 1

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

### Clôner le dépôt via TortoiseGit

1. Aller sur le dépôt GitHub https://github.com/bibudem/demo-git-workflow
2. Copier l'adresse de clônage via le bouton `<> Code` > `HTTPS`
3. Ouvrir l'explorateur Windows dans votre dossier `projets`, puis clique-droit de la souris > `Git Clone...` > `OK`

### Clôner le dépôt via la commande git

1. Ouvrir votre invite de commandes préférée, puis dirigez-vous dans votre dossier `projets`
2. Exécutez la commande: `git clone https://github.com/bibudem/demo-git-workflow`

Une fois le clônage fait, vous disposerez d'une copie des sources du projet dans le dossier `projets\demo-git-workflow`
