---
title: Créer un blog statique avec Cecil et le publier sur GitHub
description: Les étapes et les choix derrière la création de ce blog personnel.
date: 2026-12-31
type: article
---

Créer ce blog est un exercice pratique pour réunir plusieurs sujets que j’étudie : la rédaction en Markdown, la génération d’un site statique, la mise en page responsive et la publication d’un projet avec GitHub.

## Pourquoi Cecil ?

Cecil transforme des fichiers Markdown et des modèles en pages HTML prêtes à être hébergées. Le contenu reste séparé de la présentation : un article est facile à écrire et à relire, tandis que les gabarits et les styles définissent l’apparence commune du site.

Cette approche correspond bien à un blog de projet. Elle évite d’avoir besoin d’une base de données ou d’un serveur applicatif pour afficher les articles. Une commande de compilation produit un dossier de fichiers statiques que l’on peut prévisualiser, archiver et publier.

## De la configuration aux pages

Le site commence par un fichier de configuration qui définit son titre, sa langue, sa description et son URL de base. Les pages sont ensuite écrites en Markdown dans le dossier `pages/`. Les informations placées en tête de chaque fichier — titre, date et description — permettent au générateur de présenter les contenus de manière cohérente.

Pour donner au site une identité simple, j’ai conservé la base lisible du thème par défaut de Cecil et ajouté quelques styles légers : une palette sobre, des cartes pour les articles récents et une grille qui s’adapte à la largeur de l’écran. La navigation reste courte et les pages utilisent une largeur de lecture confortable.

La génération se fait avec :

```bash
php cecil.phar build
```

Cecil rassemble alors les pages et les ressources dans `_site/`. Ce dossier contient le résultat publiable : HTML, styles, images et fichiers nécessaires au site. La compilation permet aussi de vérifier rapidement qu’une modification du contenu ou des modèles ne casse pas les pages.

## Pourquoi GitHub pour l’hébergement ?

GitHub garde le code et son historique au même endroit. Chaque modification peut être suivie, comparée et restaurée, ce qui est pratique pour un travail de TP comme pour un projet qui évolue dans le temps.

Avec GitHub Pages, les fichiers générés peuvent être servis publiquement sans maintenir de serveur. Une GitHub Action automatise la compilation à chaque mise à jour de la branche principale, puis publie le résultat. Le dépôt contient donc les sources éditables, tandis que le site en ligne est régénéré à partir de ces sources.

## Ce que je retiens

Ce projet m’a permis de relier écriture, structure HTML, styles CSS, génération statique et contrôle de version. Il me donne aussi un espace pour présenter les autres réalisations du parcours, comme la galerie d’images construite autour de Cloudinary.

La suite consistera à enrichir les articles, améliorer les détails d’accessibilité et appliquer les mêmes principes à de nouveaux projets web.
