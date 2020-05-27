# Commandes devOps

Installation des dépendances (modules python):

`pip3 install -r requirements.txt`

Sauvegarde les données encodées dans notre db de démo:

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


## Réflexion sur les améliorations possibles du site

Le projet fut créé afin de correspondre aux demandes actuelles du client. Le site possède donc les différentes fonctionnalités attendues par ce dernier. Malgré cela nous pouvons imaginer d’autres fonctions ou juste de simples améliorations. 

Dans le cas d’éventuelles possibilités d’ajout, nous pourrions ajouter un système de compte visiteur. Ce dernier aurait son historique d’achat et pourrait refaire une commande déjà faite précédemment via son compte.

Dans le cas d’amélioration, nous pourrions permettre l’ajout, dans les moyens de contact, une liste de réseaux sociaux liés à la boulangerie, ou encore un système de tri sur les news. Nous pourrions aussi imaginer , malgré le fait que nous l’avons déjà modifié, rendre la plateforme admin plus user friendly pour le patron.

## Analytics

Nous avons mis  en place un Google Analytics lié à notre site internet afin d'avoir une idée du trafic visiteurs et d'autres statistiques qui pourront nous aider à améliorer le site. 

## Responsive

Nous avons pris le temps de tester si notre site était bien responsive ou non sur l'outil de Google mise à la disposition du grand public. Ce dernier nous a noté 91% ce qui est un très bon score pour un site internet.
![Responsive test results](https://github.com/celiaHassaine/groupe32DevWeb/blob/master/responsive.PNG)
