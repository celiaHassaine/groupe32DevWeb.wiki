## US → 1.1.2. <br>
**Rappel:** En tant que patron de la boulangerie, je souhaite mettre à disposition des clients un catalogue des produits que je propose avec leur prix, afin qu’ils puissent prendre connaissance de ce qui est proposé par la boulangerie et le prix pour ainsi fluidifier l’activité dans le magasin.

****Fonctionnement et détails****

Cette us possède une partie du menu bien à elle, l’onglet « nos produits » permet de se rendre sur la liste de toutes les catégories de produits de la boulangerie comme par exemple les pain, les couques, la fine boulangerie, etc. Ne seront affichés par la suite, que les produits appartenant à la catégorie sélectionnée par le visiteur. Les prix seront, comme demandé, indiqué sous le nom du produit. 

La marchandise et les catégories sont encodés dans une base de données et modifiable via la plateforme admin qui sera accessible au patron. Pourquoi cette accessibilité? 

Dans le cas ou ce dernier fait une modification des prix en magasin, il doit avoir la possibilité de le faire pour le site aussi. Lui donné accès à cette plateforme lui permettra alors de gérer lui même ce qui doit être adapter et affiché dans le catalogue. Cela lui donne donc les moyens de modifier mais aussi de supprimer ou d’ajouter des éléments.

Toutes les modifications de la part du patron sur la plateforme admin, seront aussi appliquées dans la base de données ainsi que sur l’affichage du catalogue. Exemple, le patron ajoute un nouveau pain dans la catégorie Pain, les données du nouveau produit seront insérer dans la base de données et le nouveau pain apparaîtra avec son prix sur le site.

**Critère d’acceptation**

Pour le patron de la boulangerie, l’objectif est remplit à partir du moment ou le client peut voir les produits proposés en magasin sur le site. Nous avons donc voulu y ajouter le moyen qu’il puisse lui même faire les modifications sans devoir faire appel à nos services.

## US → 1.2.2.<br>
**Rappel**: En tant que patron de la boulangerie, je souhaite mettre à disposition un menu reprenant les sandwichs disponibles en permanence ainsi que les éditions limitées et les compositions, afin que les clients puissent réfléchir à leur envie avant de venir le chercher et/ou les réserver par téléphone.

**Fonctionnement et détails**

Pour notre client, il était important que ses clients puissent voir, quand ils le veulent, les différents sandwich proposé en semaine. Nous avons alors décidé d’adapter notre catalogue(Voir la première US) afin que ce dernier contienne une première catégorie contenant les sandwich disponible chaque semaine. Une seconde catégorie, contenant les sandwich exclusif/temporaires. 

Le fonctionnement est similaire au niveau des données des sandwichs, que pour le catalogue. C’est à dire, les modifications apporté par le patron dans la partie admin seront appliqués aussi sur le site et dans la base de données. 

****Critère d’acceptation****

Pour le patron, l’objectif est remplit si les différents sandwichs sont accessible facilement et part tous sur le site.


## US → 1.3.2. <br>
**Rappel:** En tant que patron de la boulangerie, je souhaite avoir une page où poster toutes les informations et communications à destination des clients, afin de transmettre d’éventuelles promotions ou messages importants comme par exemple un changement d’horaire temporaire.

**Fonctionnement et détails**

La communication d’informations avec ses clients, est un point important pour le patron de la boulangerie. Il veut donc pouvoir comme sur certains site, avoir un genre de mur ou afficher toutes les annonces qu’il voudrait rendre accessible aux clients.

Afin de ne pas l’embrouiller avec des manipulations inutiles, nous avons prit la décisions d’ajouter une fonction supplémentaire à notre plateforme admin qui permettrait à notre client, d’encoder des annonces qui lors de l’enregistrement, serait affichées directement sur le site.

Lors de l’enregistrement d’une nouvelle annonce, les infos sont inscrites dans la base de données et directement affichées sur la page d’accueil du site afin que cela soit la première chose visible par les visiteurs. Un système d’ancienneté est implémenté afin que seule les x plus récente soient affichées. 

**Critère d’acceptation**

Pour le patron, l’objectif est remplis si il est dans la possibilité d’afficher sur une page adapter des informations qu’il faudrait rendre accessible à tout client comme par exemple des promotions, des jours de fermetures, etc.