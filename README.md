# Mon Blog Personnel

Blog en français réalisé avec [Cecil](https://cecil.app) pour présenter des projets web, un parcours d’apprentissage et des notes de veille technique.

## Développement local

Pré-requis : PHP 8.3 avec les extensions `fileinfo`, `gd`, `mbstring`, `openssl` et `curl`.

```bash
php cecil.phar build
php cecil.phar serve
```

Le site généré se trouve dans `_site/`. Les contenus Markdown sont dans `pages/`, les gabarits Twig dans `layouts/` et les styles du site dans `layouts/partials/custom.css.twig`.

## Publication

Le workflow `.github/workflows/deploy.yml` compile le site et le publie sur GitHub Pages à chaque mise à jour de `main`.
