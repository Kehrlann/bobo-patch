# Bobo Patch

Site internet de bobopatch.fr (atelier de couture, réparation textile et création).

## Structure

- Site statique, sans build : tout est dans `docs/` (servi par GitHub Pages, domaine dans `docs/CNAME`).
- Page unique : `docs/index.html` (CSS intégré).
- Images dans `docs/img/`, polices dans `docs/fonts/`.
- Guide des prix : `docs/bobopatch-prix-oct2025.pdf`.

## Voir les changements en local

```sh
cd docs && python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000 (rafraîchir la page après chaque modification).

## Sauvegarde

Quand l'utilisateur dit « sauvegarde » (ou « sauvegarder »), fais un commit git des changements en cours.

Les commits ne doivent **pas** contenir de ligne `Co-Authored-By` (pas de co-auteur ajouté).

## Instructions pour créer le site

<!-- À compléter -->
