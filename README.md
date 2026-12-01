<!-- readme-explicatif-fr -->

# Mon Affichage Articles · Mettre un flux éditorial en scène

Présenter des articles WordPress en grille, tuiles ou diaporama et régler l’apparence de leur affichage.

*Version documentée sur la branche `main`, révision `da9de07e`.*

![Démo statique des réglages d’effets visuels fournie avec le plugin.](docs/readme/01-apercu.webp)

*Démo statique des réglages d’effets visuels fournie avec le plugin.* [Source](https://github.com/JLG-WOCFR-DEV/WP-Mon-affichage-articles/blob/da9de07ee8c1d12d24918f22a1201d9447464c4f/docs/visual-effects/index.html)

## L’idée centrale

Une sélection d’articles s’accompagne d’un état de présentation. Le contrôleur de rendu transforme cet état en HTML et la couche d’assets complète le comportement visuel.

## Suivre le code

- [`mon-affichage-article/mon-affichage-articles.php`](https://github.com/JLG-WOCFR-DEV/WP-Mon-affichage-articles/blob/da9de07ee8c1d12d24918f22a1201d9447464c4f/mon-affichage-article/mon-affichage-articles.php)
- [`mon-affichage-article/includes/class-my-articles-render-controller.php`](https://github.com/JLG-WOCFR-DEV/WP-Mon-affichage-articles/blob/da9de07ee8c1d12d24918f22a1201d9447464c4f/mon-affichage-article/includes/class-my-articles-render-controller.php)
- [`mon-affichage-article/includes/class-my-articles-block.php`](https://github.com/JLG-WOCFR-DEV/WP-Mon-affichage-articles/blob/da9de07ee8c1d12d24918f22a1201d9447464c4f/mon-affichage-article/includes/class-my-articles-block.php)
- [`docs/visual-effects/index.html`](https://github.com/JLG-WOCFR-DEV/WP-Mon-affichage-articles/blob/da9de07ee8c1d12d24918f22a1201d9447464c4f/docs/visual-effects/index.html)

## Stack technique

WordPress, PHP, blocs, CSS et JavaScript.

## Essayer

Préparer une petite série d’articles fictifs et comparer une grille et un diaporama avec le même filtre éditorial.

Installer ou copier le dossier du plugin sur un site WordPress de test, puis activer l’extension dans l’administration.

## Pour aller plus loin

- [Guide d’origine](README-GUIDE.md)
- [Tutoriel Nodevember de yapitw, modèle éditorial](https://github.com/yapitw/nodevember/blob/main/2026/day02-furniture-v3-corner/tutorial/README.md)
