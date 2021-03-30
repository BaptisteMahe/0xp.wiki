# Les connaissances générales nécessaires pour travailler avec le BackEnd 0xp

# NodeJs

Node.js est une application qui interprète le javascript un peu comme un navigateur web mais sans l'aspect rendu graphique. C'est cette application que l'on utilise pour faire tourner le BackEnd.


[Lien installation](https://nodejs.org/en)\
[Lien tuto](https://www.youtube.com/watch?v=zb3Qk8SG5Ms&list=PL4cUxeGkcC9jsz4LDYc6kv3ymONOKxwBU&ab_channel=TheNetNinja)

# Npm

Le **Node Package Manager** est ce que *pip* est à *Python* mais pour NodeJs. Il sert principalement à gérer les différentes dépendances (packages) d'un projet NodeJs.\
Il faut savoir pour ce qui est des librairies annexes Node fait différemment de Python et installe toujours les librairies en local dans le projet. On peut les voir dans le dossier **back-node/node_modules** du projets une fois la commande `npm install` exécutée.

Quelques points importants sur npm :
* `npm install` : cette commande, si elle est exécutée dans un dossier avec un fichier [package.json](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/package.json), va installer automatiquement toutes les dépendances référencées dans ce fichier dans le dossier *node_modules*
* `npm install <package_name>` : permet d'installer une dépendence spécifique de NodeJs. (Rajouter `--save` pour sauvegarder cette dépendance dans le *package.json*)
* `npm run <script_name>` : permet d'exécuter des scripts persos définis dans le [package.json](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/package.json#L6). Dans le backend nous avons définis les scripts suivants :
  * `dev` : run le serveur avec [Nodemon](https://www.digitalocean.com/community/tutorials/workflow-nodemon-fr) sur le port **3000**. Idéal pour le développement. *cf [server.js](./Général-BackEnd#serverjs)*
  * `setup` : run le setup pour mettre à jours les [jsonSchema] *cf [setup.js](./Général-BackEnd#setupjs)*(https://docs.mongodb.com/manual/reference/operator/query/jsonSchema/) de la base de données.
  * `prod` : run le serveur sur le port 10411 (le port qui m'était attribué sur l'ovh de centrale). Si vous voulez installer le serveur sur un autre système, ce script est à modifier.
  * `deploy` : *cf [CI - CD](./CI-CD-&-Unit-Testing)*

[Lien installation](https://www.npmjs.com/get-npm) (Normalement il s'installe automatiquement avec NodeJs)\
[Lien tuto](https://www.youtube.com/watch?v=bdHE2wHT-gQ&list=PL4cUxeGkcC9jsz4LDYc6kv3ymONOKxwBU&index=5&ab_channel=TheNetNinja)

# MongoDB

[Lien installation]()\
[Lien tuto]()

# Express

[Lien installation]()\
[Lien tuto]()

# server.js

# setup.js