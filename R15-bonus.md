# Commandes devOps

Installation des dépendances (modules python):

`pip3 install -r requirements.txt`

Ssauvegarde les données encodées dans notre db de démo:

`python3 manage.py dumpdata produits --indent 4 -o produits/fixtures/demo.json`

`python3 manage.py dumpdata news --indent 4 -o news/fixtures/demo.json`

Dans bashrc macro pour reset la db quand changement dans le code:

```
function resetboulangerie() {
    sudo mysqladmin drop projetBoulangerie -f && \
    sudo mysqladmin create projetBoulangerie && \
    python3 manage.py migrate && \
    python3 manage.py createsuperuser --username flo --email theysflorent@gmail.com --skip-checks && \
    python3 manage.py loaddata demo.json
}
```

Lancement du serveur en local:

`python3 manage.py runserver`

Lancement des tests:

`python3 manage.py test`

Lancement des tests avec coverage (nécessite le module python `coverage`):

`coverage run --source='.' manage.py test`

Et avec génération html (disponible dans `htmlcov/index.html`):

`coverage run --source='.' manage.py test && coverage html`