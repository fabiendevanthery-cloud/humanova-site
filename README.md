# Site HUMANOVA

Site vitrine statique de humanova.ch. Le dossier `site/` contient exactement ce qui va en ligne : aucun programme à lancer, aucune base de données, aucun cookie.

## Pages

| Fichier | Page |
|---|---|
| `index.html` | Accueil |
| `offres.html` | Offres : accompagnement des transformations, diagnostic de coopération |
| `approche.html` | Approche |
| `a-propos.html` | Qui je suis |
| `contact.html` | Contact |
| `mentions-legales.html`, `protection-des-donnees.html` | Pages légales |
| `404.html` | Page introuvable |

La page « Administrations publiques » et la fonction à temps partagé sont prévues pour plus tard.

## Avant la mise en ligne

- Compléter l'adresse postale. Pour trouver les endroits concernés : `grep -rn 'class="todo"' site`
- Relire la durée de conservation et le relais Gmail dans `protection-des-donnees.html`.

## Mettre en ligne chez Infomaniak

1. Réactiver l'hébergement web de humanova.ch dans le Manager s'il est toujours bloqué.
2. Sauvegarder l'ancien site.
3. Copier le contenu de `site/` à la racine web du site, fichier caché `.htaccess` compris.
4. Vérifier que le certificat SSL est actif et que `www.humanova.ch` mène au même site.

## Modifier

L'en-tête et le pied de page sont répétés dans chaque page : un changement de menu se fait dans tous les fichiers HTML. Les couleurs et les polices sont au début de `site/assets/css/site.css`.
