# Site du Cyclo Club de Grand Lieu

Site officiel du Cyclo Club de Grand Lieu, construit avec [Hugo](https://gohugo.io/) et le thème [Blowfish](https://blowfish.page/) (présent dans `themes/blowfish` sous forme de sous-module Git).

- Site en production : <https://cyclo-club-de-grand-lieu.github.io/>

## Prérequis

- [Hugo Extended](https://github.com/gohugoio/hugo/releases) version **0.165.0** (la CI utilise cette version)
- Git, avec les sous-modules initialisés

Avec [Nix](https://nixos.org/), un environnement est fourni par `shell.nix` :

```bash
nix-shell
```

## Installation

Cloner le dépôt avec le thème :

```bash
git clone --recursive https://github.com/Cyclo-Club-de-Grand-Lieu/Cyclo-Club-de-Grand-Lieu.github.io.git
cd Cyclo-Club-de-Grand-Lieu.github.io
```

Si le dépôt a déjà été cloné sans les sous-modules :

```bash
git submodule update --init --recursive
```

## Développement local

Lancer le serveur de prévisualisation avec rechargement automatique :

```bash
hugo server
```

Le site est alors disponible sur <http://localhost:1313/>.

Construire le site en production :

```bash
hugo --gc --minify
```

Les fichiers générés sont écrits dans `public/` (ignoré par Git).

## Organisation du projet

| Dossier / fichier | Rôle |
| --- | --- |
| `content/` | Contenu du site : actualités, pages, réservations |
| `layouts/` | Surcharges des gabarits du thème |
| `assets/` | Styles, scripts et ressources personnalisés |
| `static/` | Fichiers servis tels quels (favicons, manifeste, images) |
| `config/_default/` | Configuration Hugo, menus et paramètres |
| `i18n/` | Traductions |
| `archetypes/` | Modèles pour créer du contenu |
| `themes/blowfish/` | Thème Blowfish (sous-module) |
| `data/` | Données structurées utilisées par le site |

### Ajouter une actualité

Créer un fichier Markdown dans `content/actualites/`, par exemple :

```bash
hugo new content content/actualites/mon-article.md
```

## Déploiement et workflows GitHub Actions

Trois workflows sont définis dans `.github/workflows/` :

- **`build.yml`** : se déclenche à chaque push et pull request, installe Hugo Extended 0.165.0 et vérifie que le site se construit sans erreur (`hugo --gc --minify`).
- **`deploy.yml`** : à chaque push sur `main` (ou lancement manuel), construit le site et le publie à la racine de la branche `gh-pages`. Les prévisualisations existantes sont conservées.
- **`preview.yml`** : pour chaque pull request issue d'une branche du dépôt, construit le site avec l'URL de base `https://cyclo-club-de-grand-lieu.github.io/previews/<nom-de-branche>/`, le publie dans `previews/<nom-de-branche>/` sur `gh-pages`, puis le supprime à la fermeture de la pull request. Le nom de branche est normalisé pour l'URL (minuscules, caractères non alphanumériques remplacés par `-`).

Les workflows partagent le même groupe de concurrence `pages` afin d'éviter des écritures simultanées sur `gh-pages`.

### Configuration GitHub Pages

Dans **Settings → Pages → Build and deployment → Source**, il faut sélectionner :

- **Deploy from a branch**
- Branche : **`gh-pages`**
- Dossier : **`/ (root)`**
