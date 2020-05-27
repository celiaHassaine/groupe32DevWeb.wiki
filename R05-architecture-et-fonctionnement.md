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

## Fonctionnement du site 

- récupérer l'url reçue du client et la comparer aux url enregistrées dans nos url partterns. (fichier urls.py de l'app)
- appel le controleur correspondant.
- le controleur va chercher les données en db et les renvoie vers le template ou en json. (fichier views.py de l'app)
- template formate les données pour les mettre en html. ( fichier .html)


## technique de déploiement du site
- installation apache2
- configuration apache2 (`/etc/apache2/sites-enabled`)
- certbot pour https
- copier les fichiers source sur le serveur (via git -> clé de déploiement)
- installer les dépendences python via pip (dans virtual env)
- configurer le fichier `.env` dans l'app boulangerie
- initialiser la base de données (cf. commandes dev op)
- copier les fichiers de demo (images) dans /media
- générer les fichiers static `python3 manage.py collectstatic`

https://docs.djangoproject.com/en/3.0/howto/deployment/checklist/