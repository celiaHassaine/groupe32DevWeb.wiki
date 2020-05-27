Nos tests unitaires couvrent les parties les plus critiques du code, à savoir l'entièreté des modèles concernant les produits et les commandes, et leurs interactions.

Les points suivants sont en particulier testés :
- Les méthodes `__str__` notamment utilisées dans l'interface admin.
- Les méthodes permettant de valider les liens entre produits et leurs attributs qui sont reçus du client JS et qui doivent donc être validés.
- Les méthodes permettant de séparer les attributs et les valeurs selon leur types, ce qui est nécessaire à leur bon affichage sur le site.
- Les méthodes permettant d'ajouter ou de mettre à jour un produit dans le panier.
- Les méthodes calculant le prix des produits en fonction des attributs et quantités choisis, ainsi que le prix total de la commande sur base de tous les produits choisis.

Ils sont présents dans le dossier `src/produits/tests.py`
Ils sont basés sur la classe `TestCase` fournie par Django.
Un `setUp` est défini afin d'initialiser l'état du système avant chaque test, afin qu'ils contiennent quelques données de produits, d'attributs, et de valeurs couvrant le plus de cas possibles.

Le coverage est de 100% pour ces modèles. Le rapport de coverage se trouve dans le dossier `src/htmlcov/index.html`
Le coverage global du code python est de 89%.

---

Lancement des tests:

`python3 manage.py test`

Lancement des tests avec coverage (nécessite le module python `coverage`):

`coverage run --source='.' manage.py test`

Et avec génération html (disponible dans `htmlcov/index.html`):

`coverage run --source='.' manage.py test && coverage html`