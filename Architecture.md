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
Tout le frontend de l'application est contenu dans la partie **Web App Frontend**. 
Dans le dossier **src**, on peut trouver les dossiers suivants : 
- **Assets**, contenant toutes les images que nous utilisons pour l'application 
- **Components**, pour tous les composants que nous réutilisons dans les pages
- **Pages**, contenant toutes les pages de l'application Web et finalement, un fichier 
- **index.js** nécessaire au lancement de l'application.

Ensuite, nous avons la partie **backend** contenant le dossier **config**, contenant la configuration pour les connexions, le dossier **middleware** permettant de rajouter de la sécurité dans le système de connexion, le dossier **models**, contenant tout les modèles des données qu'on va récupérer, le dossier **routes*, contenant toutes les routes pour accéder au backend. Il y a aussi 2 fichiers: le fichier **index.js** permettant de lancer le backend et le fichier **package.json** contenant toutes les librairies externes qu'on utilise.

Finalement, il y a toute la partie concernant l'application mobile dans le dossier **Mobile App Frontend**. Pour le moment, nous n'avons rien à propos de cela.

###  Expliquer comment votre DB est conçue
Voici à quoi ressemble notre base de données:  
![image](https://user-images.githubusercontent.com/93135833/201037472-d7a87693-41dc-4cb2-bdea-0ce886076f76.png)  
Nous avons plusieurs tables:
- **annonces**: table contenant toutes les informations concernant les annonces:  
  Exemple d'entrée dans la DB:   
  ![image](https://user-images.githubusercontent.com/93135833/201038169-28e0d3cd-61b0-4c0b-aa01-992201bc7789.png)  
- **pets**: table contenant toutes les informations concernant les animaux:  
  Exemple d'entrée dans la DB:   
  ![image](https://user-images.githubusercontent.com/93135833/201038562-d32ad3dc-f52d-40df-b37e-d3b7e41409b2.png) 
- **petsannonces**: table faisant la liaison entre la table **pets** et la table **annonces**:  
  Exemple d'entrée dans la DB:   
  ![image](https://user-images.githubusercontent.com/93135833/201038883-8f094c3b-2c28-4f19-b892-6557274afd43.png)  
- **propositions**: table faisant la liaison entre la table **users** et la table **annonces**: 
  Exemple d'entrée dans la DB:   
  ![image](https://user-images.githubusercontent.com/93135833/201039037-5d01fb43-1eca-4d83-9c8f-ce3fde149849.png)  
- **users**: table contenant toutes les informations concernant les utilisateurs:  
  Exemple d'entrée dans la DB:   
  ![image](https://user-images.githubusercontent.com/93135833/201039225-348f433b-c6d2-4b83-a873-bdb678e4993b.png)  



### Présenter votre API (s'il y en a), avec lien vers la documentation
On utilise Express et plus précisément Sequelize comme ORM (https://sequelize.org/docs/v6/getting-started/) 
### Expliquer tout fonctionnement intéressant au sein de votre projet …

### Quels sont vos configurations ? (Fichiers de config à mettre dans le git, attention aux données sensibles.)

### Ne pas oublier de fournir les SCHEMAS utiles. (DB, UML, électronique, réseau, ..)
Voici le schéma de notre base de données:  
![image](https://user-images.githubusercontent.com/93135833/201041037-7c889e7c-a4ca-49d0-837c-c747573fac86.png)
