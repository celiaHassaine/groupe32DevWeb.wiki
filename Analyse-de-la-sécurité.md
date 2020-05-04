## 1. Quels sont les biens à protéger? (données sensibles, disponibilité du site, réputation du client, ...)
Nous voyons deux plusieurs à protéger: Les données dans la database, l'infrastructure du site et le site en lui-même.

## 2. Quelles sont leurs vulnérabilités et les menaces qui en découlent?
Au niveau des données, elles sont vulnérables à trois niveaux: la disponibilités des données, leur intégrité et leur confidentialité. 

L'infrastructure quant à elle est vulnérables au niveau des communications et de hardware. Les menaces pour la communication sont un déni de service par saturation des communications et la capture du trafic HTTP. Les menaces du hardware sont le déni de service, crash du système, pénétration du système, accès non autorisé.

Enfin, au niveau du site en lui-même, il existe 3 menaces:
* Attaque  par injection (Butter Overflow, Shell Injection, SQL Injection et requête ORM)
* Authentification: mauvaise gestion des mots de passe, de la session, échanges non/mal chiffrés etc.
* XSS: Cross Site Scripting

## 3. Pour chaque menace, quels sont les risques associés? (Risque = probabilité d’occurrence de la menace x impact de la menace)
## 4. Classer les menaces en fonction du risque.
## 5. Identifier les contre-mesures
Les contre-mesures pour l'infrastructure du site sont assez simple. Nous devons exclusivement communiquer en HTTPS.Nous devons effectuer l'hardening du serveur: 
* Uniquement logiciels et services indispensables (testez avec netstat, nmap, ps)
* Mises à jours
* Système de protection (firewall, proxys, IDS)

Les contre-mesures concernant le site en lui-même sont celles-ci:
*  Buffer Overflow: Attention à ne pas utiliser des librairies qui ne bornent pas la taille
des données utilisées. possibilité aussi de monitoring le code en runtime (garder le site à jour)
* SQL Injection: valider les inputs utilisateurs (refuser les expressions irrégulières), utiliser des comptes utilisateurs a acces limité.
Il faut également faire de tests de pénétration et utiliser un log monitor(logiciel de gestion et d'analyse des logfiles)
## 6. Mettre en place les contre-mesures.
## 7. Documenter les risques résiduels.
## 8. Assurer la maintenance (plan de suivi, monitoring, stratégies de réaction/mitigation, ...).