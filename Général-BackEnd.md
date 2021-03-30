# Les connaissances générales nécessaires pour travailler avec le BackEnd 0xp

# [NodeJs](https://nodejs.org/en/docs/)

Node.js est une application qui interprète le javascript un peu comme un navigateur web mais sans l'aspect rendu graphique. C'est cette application que l'on utilise pour faire tourner le BackEnd.\
Cette application est trés semblable à Python que vous devez connaitre sauf qu'elle n'interprète pas du *Python (.py)* mais bien du *Javascript (.js)*.

[Lien installation](https://nodejs.org/en)\
[Lien tuto](https://www.youtube.com/watch?v=zb3Qk8SG5Ms&list=PL4cUxeGkcC9jsz4LDYc6kv3ymONOKxwBU&ab_channel=TheNetNinja)

# [Npm](https://docs.npmjs.com/)

Le **Node Package Manager** est ce que *pip* est à *Python* mais pour NodeJs. Il sert principalement à gérer les différentes dépendances (packages) d'un projet NodeJs.\
Il faut savoir pour ce qui est des librairies annexes Node fait différemment de Python et installe toujours les librairies en local dans le projet. On peut les voir dans le dossier **back-node/node_modules** du projets une fois la commande `npm install` exécutée.

Quelques points importants sur npm :
* `npm install` : cette commande, si elle est exécutée dans un dossier avec un fichier [package.json](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/package.json), va installer automatiquement toutes les dépendances référencées dans ce fichier dans le dossier *node_modules*
* `npm install <package_name>` : permet d'installer une dépendence spécifique de NodeJs. (Rajouter `--save` pour sauvegarder cette dépendance dans le *package.json*)
* `npm run <script_name>` : permet d'exécuter des scripts persos définis dans le [package.json](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/package.json#L6). Dans le backend nous avons définis les scripts suivants :
  * `dev` : run le serveur avec [Nodemon](https://www.digitalocean.com/community/tutorials/workflow-nodemon-fr) sur le port **3000**. Idéal pour le développement. *cf [server.js](./Général-BackEnd#serverjs)*
  * `setup` : run le setup pour mettre à jours les [jsonSchema](https://docs.mongodb.com/manual/reference/operator/query/jsonSchema/) de la base de données. *cf [setup.js](./Général-BackEnd#setupjs)*
  * `prod` : run le serveur sur le port 10411 (le port qui m'était attribué sur l'ovh de centrale). Si vous voulez installer le serveur sur un autre système, ce script est à modifier.
  * `deploy` : *cf [CI - CD](./CI-CD-&-Unit-Testing)*

[Lien installation](https://www.npmjs.com/get-npm) (Normalement il s'installe automatiquement avec NodeJs)\
[Lien tuto](https://www.youtube.com/watch?v=bdHE2wHT-gQ&list=PL4cUxeGkcC9jsz4LDYc6kv3ymONOKxwBU&index=5&ab_channel=TheNetNinja)

# MongoDB

Ici on va paler de 2 choses différentes mais trés liées : **MongoDB** la base données en ligne qui stocke nos données et **MongoDB.js** qui est l'API qu'on utilise dans le BackEnd pour communiquer avec la base de données.

1. [MongoDB](https://www.mongodb.com/fr)

MongoDB est une base de données en ligne orientée documents. Cela signifie qu'il y a trés peu de structure imposées aux informations que l'on stocke. Chaque donnée est représentée par un enssemble de paires clef/valeur comme dans du json.\
Chaque type de document est stocké dans une *collection* sur lesquelles nous avons installé des systèmes de vérification avec le fichiers [setup.js](./Général-BackEnd#setupjs) et les différents [modèles](./Models-BackEnd).

Nous utilisons aussi le système [GridFS](https://www.freecodecamp.org/news/gridfs-making-file-uploading-to-mongodb) de MongoDB pour stocker des fichiers de tailles moyennes (pour les PDF des offres).

Le cluster 0xp se trouve à cette [adresse](https://cloud.mongodb.com/v2/5ddfe09e79358eb7608584f5#clusters/detail/0xp). Il faut un compte + demandez moi de vous ajouter pour y accéder. 

2. [MongoDB.js](http://mongodb.github.io/node-mongodb-native/3.6/api/)

C'est l'API que l'on utilise pour communiquer avec la base de données depuis le BackEnd. C'est une dépendance NodeJS installée à l'aide de npm.\
Je ne vais pas détailler son utilisation ici. Vous avez la doc en cliquant sur le titre et nous verrons les détails de l'utilisation dans les fichiers [server.js](./Général-BackEnd#serverjs), [setup.js](./Général-BackEnd#setupjs) et les [contrôleurs](./Controllers-BackEnd).

[Lien tuto MongoDB](https://www.youtube.com/watch?v=9OPP_1eAENg&list=PL4cUxeGkcC9jpvoYriLI0bY8DOgWZfi6u&ab_channel=TheNetNinja)\
[Lien tuto MongoDB.js](https://www.youtube.com/watch?v=M9Fs-CCe0Jo&ab_channel=HusseinNasser)

# [Express](https://expressjs.com/fr/)

Express est une librairie javascript qui simplifie énormément la création de REST API avec NodeJs.\
On l'utilise dans tout le BackEnd (sauf pour le setup) avec la variable [app](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js#L5) dans le server.js et la variable [router](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/controllers/OfferController.js#L2) dans les contrôleurs.

[Lien tuto](https://www.youtube.com/watch?v=JlgKybraoy4&ab_channel=ProgramWithErik)

# [server.js](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js)

C'est le script du serveur NodeJs. Il contient les logiques générales du BakcEnd :
* [Import](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js#L7L12) et [application](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js#L27L32) des logiques spécifiques aux différents types de données associées à leurs routes. (Ces logiques sont définis dans les contrôleurs)
* Gestion des erreurs [404](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js#L34L40) (route not found) et [500](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js#L42L48) (internal server error)
* Permission des accès en *[cross origin](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js#L17L23)* (pour accpeter les requêtes du FrontEnd).
* [Connexion](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js#L51L59) à la base de données.
* [Lancement](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js#L60L61) du serveur HTTP.

# [setup.js](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js)

Ce script nous permet de mettre à jour les différents jsonSchemas appliqués aux collections de la base MongoDB.\
Ces jsonSchemas sont définis dans le dossier [back-node/models](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/models) du projet et importés [ici](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js#L1L6).\
Pour plus d'informations sur les jsonSchema c'est [ici](https://docs.mongodb.com/manual/reference/operator/query/jsonSchema/).

Ce script n'a vocation à être éxecuté que lorsque l'on souhaite modifier les modèles de la base donnée : pour **ajouter/modifier/supprimer** un champ à un modèle. Il s'exécute avec la commande npm `npm run setup`.
* On se connecte à la MongoDB avec la fonction [connect()](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js#L12L19).
* [applySingleSchema()](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js#L21L32) utilise la fonction [db.command()](http://mongodb.github.io/node-mongodb-native/3.6/api/Admin.html#command) qui permet d'envoyer une commande à la base de données. Ici la commande ajoute le schema en argument à la collection dont le nom match le 3ème argument.
* [applyAllSchemas()](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js#L33L45) applique tous les jsonSchema importés aux collections correspondantes.