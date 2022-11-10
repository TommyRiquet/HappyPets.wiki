# Architecture

### Expliquer comment votre projet est construit (ajouter des points si utile).

### Structure de fichiers
```
ProjetIntegration
├─ README.md
│
├─ backend
│  ├─ config
│  │   └─ config.json
│  ├─ middleware
│  │   └─ ...
│  ├─ models
│  │   └─ ...
│  ├─ routes
│  │   └─ ...
│  ├─ index.js
│  └─ package.json
│
├─ Web App Frontend
│  ├─ public
│  │   └─ index.html
│  ├─ src
│  │   ├─ Assets
│  │   │  └─ ...
│  │   ├─ Components
│  │   │  └─ ...
│  │   ├─ Pages
│  │   │  └─ ...
│  │   └─ index.js
│  │
│  └─ package.json
│
└─ Mobile App Frontend
   ├─ android
   │   ├─ app
   │   │  └─ ...
   │   ├─ gradle
   │   │  └─ ...
   │   └─ ...
   ├─ ios
   │   ├─ test
   │   │  └─ ...
   │   ├─ test.xcodeproj
   │   │  └─ ...
   │   └─ ...
   ├─ index.js
   ├─ App.js
   └─ package.json

  ```


### Expliquer comment votre application est structurée
Nous avons donc toute la partie **Web App Frontend** qui contient tout le frontend de notre application web. Dans le dossier **src**, on peut trouver un dossier **Assets**, contenant tout les images pour l'application, le dossier **Components**, pour tout les composants qu'on utilise dans plusieurs pages, le dossier **Pages**, contenant toutes les pages de notre application Web et finalement, un fichier index.js qui va lancer notre application.

Ensuite, nous avons la partie **backend** contenant le dossier **config**, contenant la configuration pour les connexions, le dossier **middleware** permettant de rajouter de la sécurité dans le système de connexion, le dossier **models**, contenant tout les modèles des données qu'on va récupérer, le dossier **routes*, contenant toutes les routes pour accéder au backend. Il y a aussi 2 fichiers: le fichier **index.js** permettant de lancer le backend et le fichier **package.json** contenant toutes les librairies externes qu'on utilise.

Finalement, il y a toute la partie concernant l'application mobile dans le dossier **Mobile App Frontend**. Pour le moment, nous n'avons rien à propos de cela.

###  Expliquer comment votre DB est concue

### Présenter votre API (s'il y en a), avec lien vers la documentation

### Expliquer tout fonctionnement intéressant au sein de votre projet …

### Quels sont vos configurations ? (Fichiers de config à mettre dans le git, attention aux données sensibles.)

### Ne pas oublier de fournir les SCHEMAS utiles. (DB, UML, électronique, réseau, ..)
