## Arboressence

Racine du repo / : divers fichiers de documentation

Dossier src/ : racine du projet Django
* requirements.txt: modules nécessaires à installer avec pip
* media/ : dossier contenant les fichiers uploadés
* htmlcov/ : coverage des tests python

Découpe du projet en "apps" Django:
- boulangerie: settings et layout du site, page d'accueil
- news: actualités (modèle et admin)
- produits: gestion et affichage des produits et des commandes

Dans chaque "app":
- fixtures/ : données de demo
- migrations/ : création/migration base de données
- static/ : JS et CSS
- templates/ : html
- racine de l'app / : fichiers model, admin, controller, tests...

## technique de déploiement du site