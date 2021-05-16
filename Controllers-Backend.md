# Les contrôleurs de données définis dans le BackEnd !

Alors, un contrôleur qu'est-ce que c'est ?\
Et bien c'est un objet, ici un **express.Router()**, dans lequel on va encapsuler la logique de *contrôle* de notre modèle (cf [définition des modèles](https://github.com/BaptisteMahe/0xp/wiki/Models-BackEnd)) et la route d'accès à cette logique dans notre REST API. Petit tuto sur les [Restful Controller](https://lo-victoria.com/build-a-rest-api-with-nodejs-routes-and-controllers).\
Globalement nos contrôleurs vont définir un certain nombre de méthodes (GET, POST, PUT, DELETE...) que le Front va pouvoir accéder grâce à des requêtes HTTP.

Une fois de plus je ne vais pas détailler chaque ligne de code mais simplement faire un résumé un peu global des fonctionnalités des contrôleurs. Pour bien comprendre, y'a pas de secret, il faut se plonger dans le code (cliquez sur les titres).

Note: On retrouvera régulièrement la fonction `formatPropertiesTypes(...)` définie dans les contrôleurs ([OfferController](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L80), [CompanyController](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/CompanyController.js#L57) et [UserController](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L84)). Elle permet de setup les bons formats dans les propriétés des objets reçu du Front pour qu'ils soient accepter par MongoDB. Exemple : `offer._id = ObjectId(offer._id)`.

# [User](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js)

Ce contrôleur gère les logiques du modèle [User](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/user.model.js).\
A noter que la principale difficulté de ces logiques est la séparation des différents types d'utilisateurs.\
Ce contrôleur sert nottament à (je liste ici seulement les routes les moins triviales):
* [`POST 'users/authenticate'`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L28L32): Authentifier un utilisateur lors de sa connexion.
* [`POST 'users/register'`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L34L70): Enregistrer un nouvel utilisateur.
* [`PUT 'users/:id'`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L72L80): Update les informations d'un utilisateur.

Notes: On utilise [ici](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L99) (sûrement assez mal et à moitié) les Json Web Token pour la connexion des utilisateurs.

# [Company](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/CompanyController.js)

Ce contrôleur gère les logiques du modèle [Company](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/company.model.js).\
Les quatres premières routes sont assez triviales. On remarquera que la dernière: [`PUT 'companies/:id'`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/CompanyController.js#L35L53) est un peu plus conséquente. En effet lors de la mise à jour d'une entreprise il faut mettre à jour la propriété *company* de toutes les offres de cette entreprise.

# [Offer](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js)

Ce contrôleur gère les logiques du modèle [Offer](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/offer.model.js).\
En plus des routes de bases on en a un certains nombre de plus rares:
* [`GET 'offers/exportAsCsv/'`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L21L30): Cette route uniquement accéssible pour l'administrateur va permettre exporter toutes les offres de la BDD dans un fichier CSV. Le fichier est construit dans le Back, dans la fonction [`exportOffersAsCsv()`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L155L175) et [directement envoyé](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L26L27) à l'utilisateur sans que l'appli Angular n'ai rien à faire.
* [`GET 'offers/validate/:id'`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L51L55): Cette route est accéssible aussi uniquement par l'administrateur et lui permet de valider une offre poster par une entreprise.
* [`POST 'offers/filter'`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L63L68): Cette route est appelée par n'importe quel utilisateur souhaitant filtrer les offres sur la page *offers*. La fonction [`buildQuery(filter)`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L105L153) construit la requête selon [les standards de MongoDB](https://docs.mongodb.com/manual/tutorial/query-documents/) et l'envoi à la BDD. On renvoi ensuite le résultat au Front.
* [`GET 'offers/addView/:id'`](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L70L76): Cette route est activée à chaque fois qu'un utilisateur visite le détail d'une offre. Elle ajoute une vue au compteur de l'offre.

# [Select](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/SelectController.js)

Ce contrôleur gère les logiques des modèles [Sector](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/sector.model.js) et [Domain](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/domain.model.js).\

# [Document](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/DocumentController.js)

Ce contrôleur gère les logiques concernant les [PDF des offres](https://github.com/BaptisteMahe/0xp/wiki/Models-BackEnd#gridfs-et-la-gestion-des-fichiers).\

# [Avis](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/AvisController.js)

Ce contrôleur gère les logiques du modèle [Avis](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/avis.model.js).\
