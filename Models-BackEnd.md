# Les modèles de données définis dans le BackEnd

Ces modèles sont définis dans le dossier [back-node/models](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/).\
Cliquez sur les titres pour accéder aux fichiers correspondants.\
Ces modèles définissent les structures des différentes données de l'application dans la base de données MongoDB. Ils sont formater en [JsonSchema](https://json-schema.org/) pour convenir aux standars de MongoDB.\
On trouve strictement un modèle par collection (sur MongoDB) sauf pour **user** qui est un **anyOf** des 3 types d'utilisateurs (admin, student, company).\
Dans le setup.js on précise [ici](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js#L25) que ces schémas doivent être strictement respectés pour que la base accepte des nouvelles données.

# [user.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/user.model.js)

Il contient 3 modèles distincts :
* UserAdminModel
* UserStudentModel 
* UserCompanyModel 

Ces 3 modèles sont fusionnés dans 

# [company.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/company.model.js)
 
# [offer.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/offer.model.js)

# [select.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/select.model.js)

# [document.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/document.model.js)

# [avis.model](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models/avis.model.js)
