# User Stories:

**Attention:** L'ordre des US ci-dessous sont classées allant des plus important(1.1) au moins important (4.4)

1.1.1. En tant que client, je souhaite avoir accès à un catalogue des produits proposés par la boulangerie et de leur prix, afin de prévoir le montant d’une commande ou à titre informatif et ainsi ne pas devoir appeler ou aller à la boulangerie pour avoir l’information.<br><br>

1.1.2. En tant que patron de la boulangerie, je souhaite mettre à disposition des clients un catalogue des produits que je propose avec leur prix, afin qu’ils puissent prendre connaissance de ce qui est proposé par la boulangerie et le prix pour ainsi fluidifier l’activité dans le magasin.<br><br>

1.2.1.  En tant que client, je souhaite voir le menu des sandwichs que la boulangerie propose chaque semaine, afin de faire mon choix avant de venir à la boulangerie ou connaître les nouveautés sans devoir m’y rendre.<br><br>

1.2.2. En tant que patron de la boulangerie, je souhaite mettre à disposition un menu reprenant les sandwichs disponibles en permanence ainsi que les éditions limitées et les compositions, afin que les clients puissent réfléchir à leur envie avant de venir le chercher et/ou les réserver par téléphone.<br><br>

1.3.1. En tant que client, je souhaite avoir une page d’information, afin de voir les informations importantes ou d’éventuelles promotions que la boulangerie proposerait. <br><br>

1.3.2. En tant que patron de la boulangerie, je souhaite avoir une page où poster toutes les informations et communications à destination des clients, afin de transmettre d’éventuelles promotions ou messages importants comme par exemple un changement d’horaire temporaire. <br><br>

2.1.1. En tant que client, je souhaite pouvoir trouver facilement le site de la boulangerie sur internet, afin de ne pas perdre du temps à le chercher pour avoir les informations dont j’ai besoin.<br><br>

2.1.2. En tant que patron de la boulangerie, je souhaite améliorer mon référencement sur internet, afin que les clients me retrouvent plus facilement et que le site apparaisse le plus rapidement possible en cas de recherche. <br><br>

2.2.1. En tant que client je souhaite pouvoir avoir accès aux différents moyens de contacter la boulangerie, afin de pouvoir faire trouver les informations de contact qui me permettront de faire une réservation/une commande mais aussi poser une question à distance.<br><br>

2.2.2. En tant que patron de la boulangerie, je souhaite que les différents moyens pour contacter la boulangerie soient accessibles, afin que les clients puissent passer des commandes, faire des réservations ou poser des questions à distance et ainsi diminuer le nombres de personnes venant dans la boulangerie.<br><br>

3.1.1. En tant que client, je souhaite que les horaires de la boulangerie soient visibles, afin de savoir quand je peux m’y rendre ou les contacter.<br><br>

3.1.2. En tant que patron de la boulangerie, je souhaite que les horaires fixes soient visibles sur le site, afin que les clients puissent en prendre connaissance à tout moment.<br><br>

3.2.1. En tant que client,je souhaite avoir accès à l’adresse de la boulangerie, afin d’en prendre connaissance dans le cas où elle met inconnue.<br><br>

3.2.2. En tant que patron de la boulangerie, je souhaite que l’adresse de la boulangerie soit visible sur le site et si possible avoir une carte avec la localisation, afin que les clients qui ne connaissent pas puissent savoir comment s’y rendre et avoir une visualisation du chemin dans le but d’acquérir de nouveaux clients. <br><br>

4.1.1. En tant que client, je souhaite avoir un catalogue interactif avec les produits disponibles, afin de pouvoir passer une commande en ligne et ne pas devoir me rendre à la boulangerie.<br><br>

4.1.2. En tant que patron de la boulangerie, je souhaite mettre un catalogue des produits que je propose, afin que les clients puissent faire la sélection des produits pour leur commande en ligne et qu’ils ne doivent pas venir à la boulangerie.<br><br>

4.2.1. En tant que client, je souhaite pouvoir créer un panier où mettre tous les articles que je sélectionne, afin d’en faire une commande que je pourrais envoyer à la boulangerie pour ne pas devoir m’y rendre et ainsi avoir ma commande prête dès mon arrivée.<br><br>

4.2.2. En tant que patron de la boulangerie, je souhaite que les clients, voulant commander en ligne, puissent faire un panier, afin d’y enregistrer tous les articles faisant partis de leur commande qu’ils pourront passer sans devoir se rendre à la boulangerie.<br><br>

4.3.1. En tant que client, je souhaite avoir la possibilité de payer une commande en ligne afin de ne plus devoir le faire lorsque je viens la chercher et## US → 1.1.2. <br>
**Rappel:** En tant que patron de la boulangerie, je souhaite mettre à disposition des clients un catalogue des produits que je propose avec leur prix, afin qu’ils puissent prendre connaissance de ce qui est proposé par la boulangerie et le prix pour ainsi fluidifier l’activité dans le magasin.

****Fonctionnement et détails****

Cette us possède une partie du menu bien à elle, l’onglet « nos produits » permettant de se rendre sur la liste de toutes les catégories de produits de la boulangerie comme par exemple les pain, les couques, la fine boulangerie, etc. Ne seront affichés par la suite que les produits appartenant à la catégorie sélectionnée par le visiteur. Les prix seront, comme demandé, indiqué sous le nom du produit. 

La marchandise et les catégories sont encodées dans une base de données et modifiables via la plateforme admin qui sera accessible au patron. Pourquoi cette accessibilité? 

Dans le cas où ce dernier fait une modification des prix en magasin, il doit avoir la possibilité de le faire pour le site aussi. Lui donné accès à cette plateforme lui permettra alors de gérer lui même ce qui doit être adapté et affiché dans le catalogue. Cela lui donne donc les moyens de modifier mais aussi de supprimer ou d’ajouter des éléments.

Toutes les modifications de la part du patron sur la plateforme admin seront aussi appliquées dans la base de données ainsi que sur l’affichage du catalogue. Par exemple, le patron ajoute un nouveau pain dans la catégorie « Pain », les données du nouveau produit seront insérées dans la base de données et le nouveau pain apparaîtra avec son prix sur le site.

**Critère d’acceptation**

Pour le patron de la boulangerie, l’objectif est rempli à partir du moment où le client peut voir les produits proposés en magasin sur le site. Nous avons donc voulu y ajouter le moyen  pour qu’il puisse lui même faire les modifications sans devoir faire appel à nos services.

## US → 1.2.2.<br>
**Rappel**: En tant que patron de la boulangerie, je souhaite mettre à disposition un menu reprenant les sandwichs disponibles en permanence ainsi que les éditions limitées et les compositions, afin que les clients puissent réfléchir à leur envie avant de venir le chercher et/ou les réserver par téléphone.

**Fonctionnement et détails**

Pour notre client, il était important que ses clients puissent voir, quand ils le veulent, les différents sandwichs proposés en semaine. Nous avons alors décidé de mettre en évidence, dans notre liste des sandwichs, ceux qui font partie de l'offre spéciale de la semaine. Grâce à l'outil d'administration, il suffira au patron de cocher l'option "spécial" pour dire que ce sandwich doit être mis en valeur et de décocher l'option "en vente" lorsque celui-ci ne fait plus partie de la rotation de la semaine.

Le fonctionnement est similaire au niveau des données des sandwichs, que pour le catalogue. C’est à dire, les modifications apportées par le patron dans la partie admin seront appliquées aussi sur le site et dans la base de données. 

****Critère d’acceptation****

Pour le patron, l’objectif est rempli si les différents sandwichs sont accessibles facilement et par tous sur le site.


## US → 1.3.2. <br>
**Rappel:** En tant que patron de la boulangerie, je souhaite avoir une page où poster toutes les informations et communications à destination des clients, afin de transmettre d’éventuelles promotions ou messages importants comme par exemple un changement d’horaire temporaire.

**Fonctionnement et détails**

La communication d’informations avec ses clients est un point important pour le patron de la boulangerie. Il veut donc pouvoir, comme sur certains sites,  avoir un genre de mur qui permettrait d’afficher toutes les annonces qu’il voudrait rendre accessibles aux clients.

Afin de ne pas rendre la tâche plus difficile avec des manipulations inutiles, nous avons pris la décisions d’ajouter une fonction supplémentaire à notre plateforme admin qui permettrait à notre client d’encoder des annonces qui, lors de l’enregistrement, seraient affichées directement sur le site.

Lors de l’enregistrement d’une nouvelle annonce, les informations sont inscrites dans la base de données et directement affichées sur la page d’accueil du site afin que cela soit la première chose visible par les visiteurs. Un système d’ancienneté est implémenté afin que seules les x plus récentes soient visibles. 

**Critère d’acceptation**

Pour le patron, l’objectif est rempli si il est dans la possibilité d’afficher sur une page adaptée des informations qu’il faudrait rendre accessible à tout client comme par exemple des promotions, des jours de fermetures, etc. ainsi gagner du temps.<br><br>

4.3.2.  En tant que patron de la boulangerie, je souhaite que les clients puissent payer leur commande en ligne, afin qu’ils ne doivent plus le faire lorsqu’ils viennent la chercher ce qui permettra une circulation plus fluide dans le magasin.<br><br>

# Développement des trois user stories principales:

## US → 1.1.2. <br>
**Rappel:** En tant que patron de la boulangerie, je souhaite mettre à disposition des clients un catalogue des produits que je propose avec leur prix, afin qu’ils puissent prendre connaissance de ce qui est proposé par la boulangerie et le prix pour ainsi fluidifier l’activité dans le magasin.

****Fonctionnement et détails****

Cette us possède une partie du menu bien à elle, l’onglet « nos produits » permettant de se rendre sur la liste de toutes les catégories de produits de la boulangerie comme par exemple les pain, les couques, la fine boulangerie, etc. Ne seront affichés par la suite que les produits appartenant à la catégorie sélectionnée par le visiteur. Les prix seront, comme demandé, indiqué sous le nom du produit. 

La marchandise et les catégories sont encodées dans une base de données et modifiables via la plateforme admin qui sera accessible au patron. Pourquoi cette accessibilité? 

Dans le cas où ce dernier fait une modification des prix en magasin, il doit avoir la possibilité de le faire pour le site aussi. Lui donné accès à cette plateforme lui permettra alors de gérer lui même ce qui doit être adapté et affiché dans le catalogue. Cela lui donne donc les moyens de modifier mais aussi de supprimer ou d’ajouter des éléments.

Toutes les modifications de la part du patron sur la plateforme admin seront aussi appliquées dans la base de données ainsi que sur l’affichage du catalogue. Par exemple, le patron ajoute un nouveau pain dans la catégorie « Pain », les données du nouveau produit seront insérées dans la base de données et le nouveau pain apparaîtra avec son prix sur le site.

**Critère d’acceptation**

Pour le patron de la boulangerie, l’objectif est rempli à partir du moment où le client peut voir les produits proposés en magasin sur le site. Nous avons donc voulu y ajouter le moyen  pour qu’il puisse lui même faire les modifications sans devoir faire appel à nos services.

## US → 1.2.2.<br>
**Rappel**: En tant que patron de la boulangerie, je souhaite mettre à disposition un menu reprenant les sandwichs disponibles en permanence ainsi que les éditions limitées et les compositions, afin que les clients puissent réfléchir à leur envie avant de venir le chercher et/ou les réserver par téléphone.

**Fonctionnement et détails**

Pour notre client, il était important que ses clients puissent voir, quand ils le veulent, les différents sandwichs proposés en semaine. Nous avons alors décidé de mettre en évidence, dans notre liste des sandwichs, ceux qui font partie de l'offre spéciale de la semaine. Grâce à l'outil d'administration, il suffira au patron de cocher l'option "spécial" pour dire que ce sandwich doit être mis en valeur et de décocher l'option "en vente" lorsque celui-ci ne fait plus partie de la rotation de la semaine.

Le fonctionnement est similaire au niveau des données des sandwichs, que pour le catalogue. C’est à dire, les modifications apportées par le patron dans la partie admin seront appliquées aussi sur le site et dans la base de données. 

****Critère d’acceptation****

Pour le patron, l’objectif est rempli si les différents sandwichs sont accessibles facilement et par tous sur le site.


## US → 1.3.2. <br>
**Rappel:** En tant que patron de la boulangerie, je souhaite avoir une page où poster toutes les informations et communications à destination des clients, afin de transmettre d’éventuelles promotions ou messages importants comme par exemple un changement d’horaire temporaire.

**Fonctionnement et détails**

La communication d’informations avec ses clients est un point important pour le patron de la boulangerie. Il veut donc pouvoir, comme sur certains sites,  avoir un genre de mur qui permettrait d’afficher toutes les annonces qu’il voudrait rendre accessibles aux clients.

Afin de ne pas rendre la tâche plus difficile avec des manipulations inutiles, nous avons pris la décisions d’ajouter une fonction supplémentaire à notre plateforme admin qui permettrait à notre client d’encoder des annonces qui, lors de l’enregistrement, seraient affichées directement sur le site.

Lors de l’enregistrement d’une nouvelle annonce, les informations sont inscrites dans la base de données et directement affichées sur la page d’accueil du site afin que cela soit la première chose visible par les visiteurs. Un système d’ancienneté est implémenté afin que seules les x plus récentes soient visibles. 

**Critère d’acceptation**

Pour le patron, l’objectif est rempli si il est dans la possibilité d’afficher sur une page adaptée des informations qu’il faudrait rendre accessible à tout client comme par exemple des promotions, des jours de fermetures, etc.