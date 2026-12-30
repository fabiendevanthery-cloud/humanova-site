# Site HUMANOVA

Site vitrine statique de [humanova.ch](https://humanova.ch), publié avec GitHub Pages depuis le dossier `docs/`. Aucune base de données, aucun cookie.

## Mise en ligne

Dans GitHub : Settings, Pages, « Deploy from a branch », branche par défaut, dossier `/docs`. Chaque modification envoyée sur cette branche met le site à jour.

Le fichier `docs/CNAME` contient le nom de domaine : ne pas le supprimer.

## Domaine (zone DNS chez Infomaniak)

| Type | Nom | Valeur |
|---|---|---|
| A | humanova.ch | 185.199.108.153 |
| A | humanova.ch | 185.199.109.153 |
| A | humanova.ch | 185.199.110.153 |
| A | humanova.ch | 185.199.111.153 |
| CNAME | www | fabiendevanthery-cloud.github.io |

Les enregistrements MX et TXT servent à la messagerie : ne pas y toucher.

## Modifier

L'en-tête et le pied de page sont répétés dans chaque page : un changement de menu se fait dans tous les fichiers HTML. Les couleurs et les polices sont au début de `docs/assets/css/site.css`.
