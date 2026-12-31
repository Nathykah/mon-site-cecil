---
title: Projets
description: Études pratiques et réalisation web autour d’une galerie d’images Cloudinary.
menu: main
weight: 3
type: article
date: 2026-12-31
---

## Galerie d’images : une vitrine sobre avec Cloudinary

Ce projet explore la création d’une galerie photo élégante et épurée. Les images sont servies depuis Cloudinary, ce qui permet de découvrir un flux de travail courant pour stocker des médias et livrer des variantes adaptées à l’affichage web.

La galerie ci-dessous utilise des images de démonstration publiques de Cloudinary. Elle illustre la présentation et les transformations d’image sans exposer de compte, de clé API ou d’identifiants privés. Pour une galerie personnelle, il suffit de remplacer les URL par les images de son propre espace Cloudinary.

<div class="gallery" aria-label="Galerie d’images de démonstration hébergées sur Cloudinary">
  <figure>
    <img src="https://res.cloudinary.com/demo/image/upload/c_fill,w_1000,h_760,q_auto,f_auto/sample.jpg" alt="Photographie de démonstration au format paysage" loading="lazy">
    <figcaption>Format paysage · cadrage adaptatif</figcaption>
  </figure>
  <figure>
    <img src="https://res.cloudinary.com/demo/image/upload/c_fill,w_1000,h_760,q_auto,f_auto/balloons.jpg" alt="Ballons colorés photographiés en extérieur" loading="lazy">
    <figcaption>Couleurs · compression automatique</figcaption>
  </figure>
  <figure>
    <img src="https://res.cloudinary.com/demo/image/upload/c_fill,w_1000,h_760,q_auto,f_auto/coffee_cup.jpg" alt="Tasse de café photographiée en gros plan" loading="lazy">
    <figcaption>Détail · image optimisée à la demande</figcaption>
  </figure>
  <figure>
    <img src="https://res.cloudinary.com/demo/image/upload/c_fill,w_1000,h_760,q_auto,f_auto/woman.jpg" alt="Portrait de démonstration" loading="lazy">
    <figcaption>Portrait · rendu adapté au navigateur</figcaption>
  </figure>
</div>

## Choix de réalisation

- **Grille responsive** : les vignettes passent d’une colonne sur téléphone à deux colonnes sur écran plus large.
- **Transformations à la livraison** : le cadrage, la largeur et la qualité sont définis dans l’URL Cloudinary; `f_auto` laisse le service choisir un format compatible avec le navigateur.
- **Chargement différé** : les images hors écran utilisent `loading="lazy"` pour éviter de les charger avant qu’elles soient utiles.
- **Accessibilité** : chaque visuel dispose d’un texte alternatif et d’une légende.

Cette vitrine constitue une base pour expérimenter avec des albums, des catégories et des descriptions plus détaillées. Les URL restent publiques et ne contiennent aucune clé secrète.
