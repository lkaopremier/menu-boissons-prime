# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projet

Site statique de consultation du menu boissons — Le Prime | Lounge - Rooftop - Allocodrome.

## Structure

- `images/menu.jpg` — menu converti en image (200 DPI, JPG q75, ~790 Ko)
- `index.html` — page de consultation, à servir statiquement

## Regénérer l'image depuis le PDF

```bash
pdftoppm -r 200 -png menu.pdf images/menu && \
convert images/menu-1.png -quality 75 images/menu.jpg && \
rm images/menu-1.png
```

## Déploiement

Site entièrement statique, aucune dépendance, aucun build.

Pour tester en local :
```bash
python3 -m http.server 8080
```

## Conventions

- Style visuel : fond sombre (`#0a0a0a`), accent or (`#c9a84c`), typographie serif.
- Pas de framework, pas de dépendances externes.
- Menu affiché comme `<img>` pour compatibilité maximale navigateurs/mobiles.
