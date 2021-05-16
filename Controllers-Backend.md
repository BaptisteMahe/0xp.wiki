# Les contrôleurs de données définis dans le BackEnd !

Alors, un contrôleur qu'est-ce que c'est ?\
Et bien c'est un objet, ici un **express.Router()**, dans lequel on va encapsuler la logique de *contrôle* de notre modèle (cf [définition des modèles](https://github.com/BaptisteMahe/0xp/wiki/Models-BackEnd)) et la route d'accès à cette logique dans notre REST API. Petit tuto sur les [Restful Controller](https://lo-victoria.com/build-a-rest-api-with-nodejs-routes-and-controllers).\
Globalement nos contrôleurs vont définir un certain nombre de méthodes (GET, POST, PUT, DELETE...) que le Front va pouvoir accéder grâce à des requêtes HTTP.

Une fois de plus je ne vais pas détailler chaque ligne de code mais simplement faire un résumé un peu global des fonctionnalités des contrôleurs. Pour bien comprendre, y'a pas de secret, il faut se plonger dans le code (cliquez sur les titres).

# [User](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js)

Ce contrôleur gère les logiques du modèle [User](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/user.model.js).\
A noter que la principale difficulté de ces logiques est la séparation des différents types d'utilisateurs.\
Ce contrôleur sert nottament à (liste non exhaustive):
* [POST 'users/authenticate'](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L28L32): Authentifier un utilisateur lors de sa connexion.
* [POST 'users/register'](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L34L70): Enregistrer un nouvel utilisateur.
* [PUT 'users/:id'](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L72L80): Update les informations d'un utilisateur.

Notes: On utilise [ici](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/UserController.js#L99) (sûrement assez mal et à moitié) les Json Web Token pour l'authentification des utilisateurs.

# [Company](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/CompanyController.js)

Ce contrôleur gère les logiques du modèle [Company](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/company.model.js).\

# [Offer](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js)

Ce contrôleur gère les logiques du modèle [Offer](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/offer.model.js).\

# [Select](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/SelectController.js)

Ce contrôleur gère les logiques des modèles [Sector](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/sector.model.js) et [Domain](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/domain.model.js).\

# [Document](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/DocumentController.js)

Ce contrôleur gère les logiques concernant les [PDF des offres](https://github.com/BaptisteMahe/0xp/wiki/Models-BackEnd#gridfs-et-la-gestion-des-fichiers).\

# [Avis](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/AvisController.js)

Ce contrôleur gère les logiques du modèle [Avis](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/avis.model.js).\
