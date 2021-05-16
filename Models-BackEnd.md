# Les modèles de données définis dans le BackEnd

Ces modèles sont définis dans le dossier [back-node/models](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/).\
Cliquez sur les titres pour accéder aux fichiers correspondants.\
Ces modèles définissent les structures des différentes données de l'application dans la base de données MongoDB. Ils sont formatés en [JsonSchema](https://json-schema.org/) pour convenir aux standars de MongoDB.\
On trouve strictement un modèle par collection (sur MongoDB) sauf pour **user** qui est un **anyOf** des 3 types d'utilisateurs (admin, student, company).\
Dans le setup.js on précise [ici](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js#L25) que ces schémas doivent être strictement respectés pour que la base accepte des nouvelles données.

Je ne vais pas détailler toutes les propriétés de chaque modèle. En regardant dans les différents fichiers vous trouverez pour chaque propriété un champ *description* qui précise si ce champ est *requis* ou non, son type ainsi qu'un petite phrase de description du champ.\
Tous les modèles ont un champ *_id* qui représente l'identifiant unique (généré automatiquement par MongoDB et de type ObjectId) de cet objet dans sa collection.

# [user.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/user.model.js)

Il contient 3 modèles distincts :
* UserAdminModel, **type = "admin"** : Modèle pour l'utilisateur Administrateur. (Gestion des offres / des avis / des entreprises...) 
* UserStudentModel, **type = "student"** : Modèle pour l'utilisateur Élève. (Exploration des offres)
* UserCompanyModel, **type = "company"** : Modèle pour l'utilisateur Entreprise. (Déposition d'offres)

Ces 3 modèles sont fusionnés dans [setup.js](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js#L42L44) pour que la collection users de MongoDb accepte ces 3 modèles quand un utilisateur est enregistré ou modififé.

# [company.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/company.model.js)

Un modèle représentant une entreprise dans la BDD. Pas grand chose à dire ici, il suffit de lire les descriptions pour bien comprendre.\
Note: Vous vous posez sûrement la question de la différence entre un utilisateur de type *UserCompany* et une *Company*... Trés bonne question ! Et bien pour comprendre il faut savoir qu'il y a 2 manières de déposer une offre sur la plateforme : 
1. L'entreprise avec SON compte (un utilisateur de type UserCompany) dépose une offre.
2. c'est l'admin qui, contacté par l'entreprise, dépose une offre en son nom donc ici pas d'utilisateur de type UserCompany mais il faut bien l'entreprise soit référencé dans la plateforme car on peut y trouver une de ses offre.
 
# [offer.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/offer.model.js)

Ce modèle représente une offre dans la BDD. C'est le plus lourd et le plus complexe mais comme pour les autres les descriptions devraient suffire pour bien comprendre.\
Attention cependant aux différents *Array* d'objets.

# les modèles [domain.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/domain.model.js) et [sector.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/sector.model.js)

Ce sont des modèles de base de type **{_id: ObjectId, display: string}** qui représentent les différents secteurs d'activités et domaines des entreprises présentent sur la plateforme. Pour l'instant pour en ajouter il faut passer par l'interface MonoDB. Mais à l'avenir il serait intéréssant de pouvoir en ajouter dans le Front.\
Note: Ces modèles correspondent au modèle [SelectOption](https://github.com/BaptisteMahe/0xp/blob/dev/front-angular/src/models/SelectOption.ts) dans le Front.

# [avis.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/avis.model.js)

Modèle de base. Regarder les descriptions...\
Note: utilisation des propriétés *minimum* et *maximum* de JsonSchema.

# [GridFs](https://docs.mongodb.com/manual/core/gridfs/) et la gestion des fichiers

Nous utilisons le système *GridFs* de MongoDB pour le stockage des PDF des offres. Les fichiers sont stockés dans les collections [fs.chuncks](https://cloud.mongodb.com/v2/5ddfe09e79358eb7608584f5#metrics/replicaSet/5f6a270ae99f513b596e3976/explorer/0xpDB/fs.chunks/find) et [fs.files](https://cloud.mongodb.com/v2/5ddfe09e79358eb7608584f5#metrics/replicaSet/5f6a270ae99f513b596e3976/explorer/0xpDB/fs.files/find).\
Cf [DocumentController.js](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/DocumentController.js) pour la gestion de ces fichiers.