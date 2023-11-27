# Alpha

Lien vers le dépot Alpha: https://github.com/HeimerichHans/Meetchi/tree/Prototype_Alpha_0.1.0.0

## Avis Important : Veuillez lire attentivement avant de procéder

L'utilisation de cette application nécessite une connexion sécurisée avec les services Firebase pour garantir la confidentialité et la sécurité de vos données, ainsi que pour permettre l'utilisation de nos services. Nous tenons à vous informer que le processus de compilation indépendante de l'APK n'est pas pris en charge par Firebase et peut entraîner des erreurs d'authentification.

Il est impératif d'ajouter le SHA1 approprié aux autorisations Firebase. Le non-respect de cette étape peut entraîner l'impossibilité de se connecter à l'application.

Pour ce faire, veuillez suivre les étapes ci-dessous :

1. Ouvrez le projet compilé avec Gradle.

![image](https://github.com/HeimerichHans/Meetchi/assets/119802995/b62b853b-49a8-4bfb-88da-adacec3625e1)

2. Accédez à l'interface Gradle.

![Sans titre](https://github.com/HeimerichHans/Meetchi/assets/119802995/a2398910-d49e-4efc-be54-b66bf3ba82fe)

3. Exécutez la commande suivante : gradle signingReport.

![image](https://github.com/HeimerichHans/Meetchi/assets/119802995/ed28db70-1e32-46c7-9343-68134f02d08a)

Une fois le SHA1 obtenu, il est nécessaire de nous le faire parvenir afin que nous puissions l'ajouter au service Firebase.

Un APK pré-compilé à était mis à disposition: https://github.com/HeimerichHans/Meetchi/blob/Prototype_Alpha_0.1.0.0/meetchi.zip

Nous vous remercions de votre compréhension.

## Évolution du concept d’application

### Actualité à la page d'acceuil

![Capture2](https://github.com/HeimerichHans/Meetchi/assets/46050340/69d888a5-7665-4295-a484-e1d1f3775af1)

Nous avons supprimé les actualités dans la page d'accueil. Cette fonctionnalité n'était présente que pour les utilisateurs non identifié. Cela ajoute d'une par des étapes à l'inscription / connexion mais aussi de la frustration du fait des étapes supplémentaires. 

### Multiplicité des types de connexion

L'ancienne page de connexion:  
![Capture](https://github.com/HeimerichHans/Meetchi/assets/46050340/41b2a806-07b5-45c7-b1c5-e17f719ab69f)

Devient:  
![meetchi_connexion](https://github.com/HeimerichHans/Meetchi/assets/46050340/2b320bf1-223d-4001-b06b-41752f45785b)

Afin de permettre aux utilisateurs une facilité de connexion à notre application nous avons décider d'ajouter plusieurs systèmes d'authentification:
* authentification Google
* authentification Facebook
* authentification par mail / mot de passe

Les options incluent désormais l'authentification Google, qui permet aux utilisateurs de se connecter rapidement via leurs comptes Google existants, simplifiant ainsi le processus d'accès à notre plateforme. De même, l'authentification Facebook offre une alternative pratique, permettant aux utilisateurs de s'authentifier à travers leurs profils Facebook sans avoir à créer de nouveaux identifiants. Pour ceux qui préfèrent une méthode plus classique, nous maintenons également l'authentification par mail/mot de passe, offrant ainsi une solution sécurisée et polyvalente. Cette diversité d'options vise à répondre aux préférences individuelles des utilisateurs, favorisant une adoption plus large de notre application tout en garantissant la sécurité et la commodité de l'expérience de connexion.

### Passage de PostgreSQL à Firebase

![postgres-firebase2](https://github.com/HeimerichHans/Meetchi/assets/46050340/acb6e066-2747-4d6a-91fe-acd9b56a23c9)

Ce changement a été motivé par la nécessité d'optimiser la gestion des données et d'améliorer la performance globale de l'application. En abandonnant la structure traditionnelle de base de données relationnelle offerte par PostgreSQL, nous avons adopté Firebase. Cette transition nous a permis de simplifier notre architecture, de gagner en agilité, et d'offrir une expérience utilisateur plus réactive et fluide. Firebase nous a également fourni des outils robustes pour l'authentification des utilisateurs, la gestion des fichiers, et d'autres fonctionnalités clés, renforçant ainsi notre capacité à fournir une application mobile performante et innovante.

Base de données SQL : https://github.com/HeimerichHans/Meetchi_BDD/tree/develop

Wiki de la base de données : https://github.com/HeimerichHans/Meetchi_BDD/wiki

## Fonctionnalités

A ce jour nous avons développé ces différentes fonctionnalités:
* Création de l'interface de connexion (Google / Facebook / mail - mot de passe)
* Création de l'interface d'inscription
* Création d'un SplashScreen (au démarrage de l'application)
* Création de la barre de navigation (BottomNavigationBar)
* Ajout d'un bouton de déconnexion
* Modification des informations du profil

| Connexion | Connexion/Inscription | Inscription| Navigation|
|---------|---------|---------|---------|
| <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/3a5ad758-aec9-49cb-9659-a3886d5a8ecd" width="200">|<img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/d9f6111b-4413-4827-80a7-1dba7bc87578" width="200">   | <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/f37740c1-8c3a-42a9-bfea-f70b32c5f913" width="200"> |  <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/54af2342-1afd-4ee2-8ad0-3c77dd9e4078" width="200">|
| <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/7cd780c2-a6c1-435a-b82b-67eb234136d0" width="200">| <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/133715ff-04e5-42a0-b130-85c8c17cbcc2" width="200">  | <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/ea292cc2-1325-424e-a933-33451359bb24" width="200">  | <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/29ddfe12-697a-4b6d-b0d9-a4d32e201147" width="200">|
| <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/8e34a370-f22d-4669-8d8b-395a4a2c328a" width="200"> | | <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/7d27c0f1-40bb-4166-b286-265650565e1e" width="200"> | <img src="https://github.com/HeimerichHans/Meetchi/assets/46050340/e7de7569-e280-4f6b-abbd-6816441209b6" width="200">|


