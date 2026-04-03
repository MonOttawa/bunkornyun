# Bunkorn Yun — Site Web

Site personnel de Bunkorn Yun, entrepreneur, promoteur immobilier et philanthrope montréalais. Président de Développement Key Plus inc.

Construit avec [Nue.js 2.0](https://nuejs.org/) — framework content-first, zéro JS par défaut.

## Structure du projet

```
bunkornyun/
├── site.yaml                  # Configuration du site
├── .globals/
│   ├── main.css               # Styles globaux + design tokens
│   ├── layout.nue             # Layout principal (header + footer)
│   ├── nav.nue                # Navigation
│   ├── footer.nue             # Pied de page
│   └── @library/              # Composants globaux
│       ├── hero.nue           # Bannière hero
│       ├── content-card.nue   # Carte de contenu
│       ├── project-card.nue   # Carte de projet immobilier
│       ├── news-item.nue      # Article de nouvelles
│       ├── timeline.nue       # Timeline (implications)
│       └── contact-form.nue   # Formulaire de contact (island)
├── img/                       # Images du site
├── index.md                   # Page d'accueil
├── projets/index.md           # Projets immobiliers
├── a-propos/index.md          # Biographie
├── nouvelles/                 # Articles de nouvelles
│   ├── index.md
│   ├── 2013-03-18-innova-condos.md
│   ├── 2013-01-12-bourses-ceef.md
│   └── 2012-10-10-reinvestissement-ahuntsic.md
└── contact/index.md           # Page contact
```

## Prérequis

- [Bun](https://bun.sh/) >= 1.2
- [Nuekit](https://nuejs.org/) >= 2.0

## Installation

```bash
# Installer Bun (si pas déjà installé)
curl -fsSL https://bun.sh/install | bash

# Installer Nuekit globalement
bun install --global nuekit

# Cloner le projet
git clone git@github.com:MonOttawa/bunkornyun.git
cd bunkornyun
```

## Développement

```bash
# Lancer le serveur de développement (hot reload)
nue serve

# Le site est disponible à http://localhost:8080
```

## Build & Déploiement

```bash
# Générer le site statique
nue build

# Les fichiers sont générés dans .dist/
# Déployer le contenu de .dist/ sur Hostinger ou tout hébergeur statique
```

## Modification du contenu

Toute la page de contenu est en fichiers Markdown (`.md`). Pour modifier:

1. **Page d'accueil** → `index.md`
2. **Projets** → `projets/index.md`
3. **À propos** → `a-propos/index.md`
4. **Nouvelles** → `nouvelles/index.md` (listing) ou créer un nouveau fichier `.md`
5. **Contact** → `contact/index.md`

Pour ajouter un nouvel article de nouvelles, créer un fichier dans `nouvelles/`:

```markdown
---
title: Titre de l'article
date: AAAA-MM-JJ
description: Description courte
---

Contenu de l'article ici.
```

## Design Tokens

Les couleurs et polices sont définies dans `.globals/main.css` via des variables CSS:

- `--primary`: #C8963E (or chaud)
- `--accent`: #8B4513 (brun riche)
- `--bg`: #FAFAF8 (blanc chaud)
- `--font-heading`: Playfair Display (serif)
- `--font-body`: Inter (sans-serif)

## Licence

© 2026 Bunkorn Yun. Tous droits réservés.
