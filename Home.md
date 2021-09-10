# Bienvenu sur le Wiki 0xp !

Ce wiki est destiné aux étudiant de l'ECM reprenant le projet 0xp pour le Site des Stages-Emplois.

# 1. Mini-Intro

Bonjour les 3As, j'espère que vous découvrez ce wiki dés le debut du projet...

J'ai constitué cette documentation pour vous permettre de prendre en main le système le plus efficacement possible. Hélas, ce projet de documentation que j'ai entrepris dans mon temps libre était trop gros pour moi et il n'y a que la documentation du backend que j'ai eu le temps (et la deter) de terminer. Je vous invite à reprendre ce wiki et a faire par vous-même la partie sur la web-app !

Cela dit je donne quelques exemples de petites tâches à effectuer au début pour prendre en main le système [ici](https://github.com/BaptisteMahe/0xp/wiki#3-quelques-id%C3%A9es-de-premi%C3%A8res-t%C3%A2ches). Alors si vous maîtrisez un minimum git vous ne devrez pas avoir trop peur de commencer les modifications rapidement.

Ne connaissant pas votre niveau je vous invite à aller chercher sur google tout les mots techniques que vous ne comprenez pas.\
Bon projet et bonne 3A !

# 2. L'architecture globale

Globalement on peut séparer le projet en 3 parties :

![struct](https://github.com/BaptisteMahe/0xp/blob/dev/.github/docs/struct.PNG)

Le **FrontEnd** est le code de l'interface client, le site web en somme, il est écrit en Angular. Il permet aux différents utilisateurs de communiquer au **Backend**, un serveur Node.js pour modifier son profil, ajouter ou chercher des offres ou des entreprises (et bien d'autres fonctionnalités). Toutes ces données sont stockées dans la base donnée MongoDB qui communique avec l'API MongoDB.js de Node.

Vous trouverez ces 3 parties détaillées aux pages suivante (et non hélas, seul le BackEnd est détaillé) :
### 1. [Le FrontEnd](./FrontEnd)
### 2. [Le BackEnd](./BackEnd)
### 3. [MongoDB](./MongoDB)
ATTENTION: Le lien MongoDB n'est plus disponible et l'application n'arrivera plus à se connecter à la bdd... Il faut recréer une instance MongoDB avec un compte (vous pouvez le faire gratuitement [ici](https://www.mongodb.com/fr-fr)) et changer le lien dans le back pour la connexion au service.

# 3. Pour bien commencer

La strcture décrite plus haut est **trés classique** dans le milieu des applications web. Je vous recommende fortement de vous familiariser (si ce n'est pas déjà le cas) avec les concepts "Single Page Web Application", "REST API", "Hypertext Transfer Protocol" (HTTP), "Base de donnée orientée document" (MongoDB).

## 1. Bien utiliser ce wiki

**1er conseil : Toujours l'avoir avec soi.**\
Pour bien saisir l'intéret et le fonctionnement des différents composants de l'application je vous conseil d'avoir toujours la page du wiki qui le concerne ouverte à côté au cas où. Au début cela permet de comprendre plus vite et une fois l'application prise en main cela insite à maintenir à jour la documentation pendant des modifications fonctionnelles.

**2ème conseil : Avoir en tête le répertoire.**\
Il est juste sur la droite de l'écran, il permet de naviguer efficacement à travers toute la documentation.

**3ème conseil : Utiliser les liens.**\
Ce wiki est truffé de liens vers le repo, vers de la doc et vers des tutos. Utilisez les pour bien comprendre pars vous-même.

**4ème conseil : Le maintenir à jour**\
Pour les prochains ou les personnes qui vont maintenir l'application, il est toujours intéressant d'avoir une doc à jour. Mettez ce wiki à jour avec vos modifications pour conserver son utilité !

## 2. Gestion de projet

Prendre rapidement contact avec le **Service Entreprise** de l'ECM est trés important. Elles sont trés intéressées par le projet et vous aiderons a bien définir les limites et les objectifs.\
Nous avions personnellement mit un place **un cycle de sprints de 2 semaines** avec une réunion à chaque fin de sprint avec elles. Nous avons pu bien avancé grâce à cela. Je recommande cette méthode. En complément de ça nous avons créer un tableau [Jira](https://www.atlassian.com/fr/software/jira) agile pour la séparation des tâches et le travail en équipe.


## 3. Quelques idées de premières tâches

Vous pouvez tout d'abord jeter un oeil au backlog de notre ancien tableau Jira [ici](https://0xp.atlassian.net/secure/RapidBoard.jspa?rapidView=1&projectKey=ZXP&view=planning.nodetail&issueLimit=100) (Contactez-moi pour que je vous donne l'accés *cf footer*).\
Dans le *bundle* que vous a remis Monsieur Magnani se trouvent un certain nombre d'idées quant aux premières pistes d'améliorations de l'application.\
Quelques idées supplémentaires :
* Commencer par faire tester l'application existante par des entreprises, des élèves et le service entreprise pour partir de leurs remarques.
* Remettre sur pied le module de Matching.
* Mettre en place [un thème Matérial](https://material.angular.io/guide/theming) pour l'application.
* *Essayer* de contacter le CRI pour mise en place du CAS & accès à la base de données réelle des stages.

# 4. Les bases

Nous avons défini **3 types d'utlisateurs** dans l'application :
* **admin** : Il peut gérer les offres postées, en ajouter, ajouter ou modifier les entreprises présentent.
* **student** : Il peut consulter les offres, modifier les informations de son profil, ajouter des avis sur les entreprises.
* **company** : Il peut consulter les offres, modifier les informations de son profil (différentes du profil étudiant) et ajouter et modifier ses offres.

L'arborescence des pages de contenus du site (FrontEnd) :
![arbo](https://github.com/BaptisteMahe/0xp/blob/dev/.github/docs/arbo.jpg)

Les différentes couleurs représentent les accès possibles en fonction du type d'utilisateur avec la légende à gauche.\
Les pages de contenues en rouge sont des pages pas encore fonctionnelles.

Pour le fonctionnement du stockage et vérifications des données à l'aide de MongoDB c'est [ici](./Models-FrontEnd).\
Les différentes strucures de données sont décritent aux pages suivantes :
* [user.model](./user.model)
* [company.model](./company.model)
* [offer.model](./offer.model)
* [sector.model](./sector.model)
* [document.model](./document.model)
* [avis.model](./avis.model)

Pour executer l'application en local, se référer au fichier [README.md](https://github.com/BaptisteMahe/0xp/blob/dev/README.md) du repo.