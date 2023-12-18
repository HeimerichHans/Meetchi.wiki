# Version finale de l'application Meetchi.

Lien vers le dépot Finale: https://github.com/HeimerichHans/Meetchi/tree/Version_Finale

## Évolution du concept d’application

Pendant la période qui s'est écoulée entre la phase alpha et la version finale, aucune évolution conceptuelle n'a été entreprise, l'accent ayant été mis exclusivement sur le développement exhaustif des fonctionnalités préalablement définies.

## Fonctionnalités

### [MTC-28] Ajout interface de Swipe

L'intégration d'une Card avec des effets d'offset qui ce mette à jour sur chaque recomposition.

![Capture d'écran 2023-12-17 225535](https://github.com/HeimerichHans/Meetchi/assets/119802995/e65feb80-f6fc-4480-aae3-7a28b0109ca9)

### [MTC-39] Page d'attente d'acceptation et notification Swipe droite

Intégration de l'envoie d'une notification à un autre utilisateur par une requête POST au service FCM.

![image](https://github.com/HeimerichHans/Meetchi/assets/119802995/2f4fc7b2-901a-4e94-8cbc-23a6ad70f13c)

### [MTC-38] Ajout activité photo avec upload sur firebase storage
L'une des fonctionnalités développée a été d'intégrer l'API CameraX à notre application et d'envoyer l'image prise au serveur, dans le cas ici , firebase storage.
L'image ci-dessous montre l'intégration de l'image avant l'upload sur le seveur:

![unnamed](https://github.com/HeimerichHans/Meetchi/assets/46050340/ab4394fb-128f-4fb4-af31-0696a297f4db)

Archivage des photos dans Firebase Storage:  

![unnamed](https://github.com/HeimerichHans/Meetchi/assets/46050340/f34df934-fec7-4368-90d8-73b1e1610ef1)