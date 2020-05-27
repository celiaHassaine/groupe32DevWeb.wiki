### Quels sont les biens à protéger? (données sensibles, disponibilité du site, réputation du client, ...)
Nous voyons plusieurs biens à protéger: les données dans la database, l'infrastructure du site et le site en lui-même.

### Quelles sont leurs vulnérabilités et les menaces qui en découlent?
Au niveau des données, elles sont vulnérables à trois niveaux: la disponibilités des données, leur intégrité et leur confidentialité. 

L'infrastructure, quant à elle, est vulnérable au niveau des communications et du hardware. Les menaces pour la communication sont un déni de service par saturation des communications et la capture du trafic HTTP. Les menaces du hardware sont le déni de service, crash du système, pénétration du système, accès non autorisé.

Enfin, au niveau du site en lui-même, il existe 3 menaces:
* Attaque  par injection (Butter Overflow, Shell Injection, SQL Injection et requête ORM)
* Authentification: mauvaise gestion des mots de passe, de la session, échanges non/mal chiffrés etc.
* XSS, Cross Site Scripting (injection de contenu dans une page affichée/interprétée par le navigateur): redirection (fishing), vols de session/cookies, action à l'insu de la victime (envois de messages, suppression de données), déni de service (boucle infinie de pop-ups), d'effacement du site.

### Pour chaque menace, quels sont les risques associés? (Risque = probabilité d’occurrence de la menace x impact de la menace)
Au niveau de la base de données, ces menaces ne nous inquiètent pas trop. Etant un petit site de boulangerie, cela ne devrait pas poser de soucis de disponibilités ou d'intégrité. Le vol de données ne pourra être effectué que sur les produits étant donné que nous ne demanderons pas d'identification ou de paiement en ligne. Nous mettrons tout de même une sécurité car la base de données possédant les logins de l'admin peut être en danger. (****risque moyen****)

Au niveau de l'infrastructure, le déni de service par saturation (****risque faible****) ne nous inquiète pas non plus. L'accès sera ouvert à tous, donc un accès non autorisé ne sera pas un problème. Cependant, ceci ne touche que la partie client du site. La partie admin peut être pénétrée sans autorisation (****risque fort****). Donc, pour cette partie, ces menaces sont assez grandes et dangereuses. Le crash du système (****risque moyen****) est également une menace que nous devons prendre en compte.

Au niveau du site en lui-même, l'attaque par injection (surtout sql injection) ne sera pas notre priorité mais sera pris en compte (****risque moyen****). La menace de l'authentification (****risque faible****) ne touchera que le formulaire de commande. Enfin, le cross site scripting (****risque fort****) est une attaque qui nous inquiète plus, au vue de la difficulté à détecter pour un client les parties ajoutées ou supprimées à son insu. De plus, celles-ci peuvent avoir une impact plus grand que les autres menaces.   
## Classer les menaces en fonction du risque. (de la moins risquée à la plus risquée)
* Déni de service par saturation
* Menace de l'authentification
* Crash du système
* Menaces liées à la base de données
* Attaque par injection SQL
* Accès non autorisé / pénétration du système
* XSS
### Identifier les contre-mesures
Les contre-mesures pour l'infrastructure du site sont assez simples. Nous devons exclusivement communiquer en HTTPS, faire des tests de pénétration, utiliser un log monitor(logiciel de gestion et d'analyse des logfiles et effectuer l'hardening du serveur: 
* Uniquement logiciels et services indispensables (testez avec netstat, nmap, ps)
* Mises à jour
* Système de protection (firewall, proxys, IDS)

Les contre-mesures concernant le site en lui-même sont celles-ci:
*  Buffer Overflow: attention à ne pas utiliser des librairies qui ne bornent pas la taille
des données utilisées.Possibilité aussi de monitoring le code en runtime (garder le site à jour)
* SQL Injection: valider les inputs utilisateurs (refuser les expressions irrégulières), utiliser des comptes utilisateurs à accès limité.
* Authentification: Authentification multi-facteur (facteur de connaissance, d'inhérence et de possession), ne pas utiliser de mots de passe par défaut, vérification de la complexité des mots de passe, limiter le nombre de tentatives de login et les logers, générer les IDs de serveur de manière aléatoire avec suffisamment d'entropie, ne pas les afficher dans les URLs et les invalider après logout, inaction ou time-out.
* XSS: utiliser un framework qui évite les failles XSS, valider les données venant des requêtes http, voir OWASP.

Les contre-mesures concernant la base de données sont:
* Accès sécurisé à la DB (isolation/pas accessible publiquement ni physiquement, accès au serveur web via utilisateur non privilégié, firewall spécialisé, authentification forte)
* Choix des données (minimiser la valeur des données accessibles au serveur web en utilisant un autre stockage plus sécurisé en complément)
* Sauvegarde
* Monitoring/ logging

### Mettre en place les contre-mesures.
* En ce qui concerne les attaques XSS, Django a, par défaut, un système de caractère d'échappement lorsqu'un utilisateur encode des caractères comme : <, >, ', ", &. Cela évite donc l'introduction d'un scripte malveillant. 
* Django a aussi un système de protection intégré contre les injections de requêtes SQL. Cette protection va permettre d'échapper les paramètres fournis par l'utilisateur.
### Documenter les risques résiduels.
### Assurer la maintenance (plan de suivi, monitoring, stratégies de réaction/mitigation, ...).
La première idée serait de pouvoir sauvegarder toutes les données. En cas de piratage ou de quelques problèmes, nous pourrons remettre le site à zéro sans avoir peur de perdre ces données.
Heureusement, Django nous met à disposition une "maintenance mode". Celle-ci n'est pas encore connue parfaitement mais elle semble être une bonne piste. Nous nous y pencherons plus profondément et l’intégrerons dès que le site sera complètement fini.