# Alpha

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

Nous vous remercions de votre coopération.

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


## Fonctionnalité