# Tous ce qu'il faut savoir sur le BackEnd 0xp

Le BackEnd c'est la partie caché des sites Web. C'est un serveur qui tourne en continue à l'écoute des différentes demandent des utilisateurs sur le site. Ici il est réaliser à l'aide de **NodeJs** ainsi que la librairie **Express.js** conçu pour simplifier la création de REST API avec NodeJs.

![rest-api](https://github.com/BaptisteMahe/0xp/blob/dev/.github/docs/rest-api.png)\
*Schéma exemple du principe de REST API*

## Résumé de la section

Ces informations concernent les fichiers contenus dans le dossier [back-node](https://github.com/BaptisteMahe/0xp/tree/dev/back-node) du projet.

### [Général](./Général-BackEnd)

On a les principes fondamentaux de l'application. Sur l'intéret et l'utilisation de **Nodejs**.\
Avec quelques liens vers des tutos sympas, on ne peut que bien comprendre le BackEnd aprés !\
On a aussi l'explication des deux dépendences majeures du BackEnd à savoir **MongoDB** et **Express.js**.\
Les deux fichiers javascript présents dans l'application **server.js** et **setup.js** y sont aussi expliqués.

### [Models](./Models-BackEnd)
Cette partie contient la description des différents modèles de données définis dans le dossier [back-node/controllers](https://github.com/BaptisteMahe/0xp/tree/dev/back-node/controllers) du projet.\
Ces modèles sont importés dans le [setup.js](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/setup.js) pour être transmient aux réglages de la base de données grâce à l'API MongoDB.js.\
Vous verrez qu'ils sont cohérents avec [les modèles définis dans le Frontend](./Models-FrontEnd)

### [Controllers](./Controllers-BackEnd)
Ici on va parler des fichiers présants dans le dossier [back-node/controllers](https://github.com/BaptisteMahe/0xp/tree/dev/back-node/controllers) du projet.\
Ce sont ces scripts javascript importés dans le fichier [server.js](https://github.com/BaptisteMahe/0xp/blob/dev/back-node/server.js) qui vont définir les règles de modifications et de stockage des données qui passent par le BackEnd.