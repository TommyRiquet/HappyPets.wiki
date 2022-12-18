# Architecture

### Expliquer comment votre projet est construit .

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

Ensuite, nous avons la partie **backend** contenant les dossiers :  
- **config**, contenant la configuration pour les connexions 
- **middleware** permettant de rajouter de la sécurité dans le système de connexion 
- **models**, contenant tous les modèles des données qu'on va récupérer 
- **routes**, contenant toutes les routes pour accéder au backend. 
- **index.js** permettant de lancer le backend 
- **package.json** contenant toutes les librairies externes qu'on utilise.

Il y a également la partie concernant l'application mobile dans le dossier **Mobile App Frontend** qui n'est, pour l'instant, pas encore implémentée. 

###  Expliquer comment votre DB est conçue
Voici à quoi ressemble notre base de données:  
  
![image](https://user-images.githubusercontent.com/93135833/201037472-d7a87693-41dc-4cb2-bdea-0ce886076f76.png)  
  
Nous avons plusieurs tables:

- **annonces**: table contenant toutes les informations concernant les annonces: 
  
  ![image](https://user-images.githubusercontent.com/93135833/201038169-28e0d3cd-61b0-4c0b-aa01-992201bc7789.png) 
 
- **pets**: table contenant toutes les informations concernant les animaux:   
  
  ![image](https://user-images.githubusercontent.com/93135833/201038562-d32ad3dc-f52d-40df-b37e-d3b7e41409b2.png) 

- **petsannonces**: table faisant la liaison entre la table **pets** et la table **annonces**:  
  
  ![image](https://user-images.githubusercontent.com/93135833/201038883-8f094c3b-2c28-4f19-b892-6557274afd43.png) 
 
- **propositions**: table faisant la liaison entre la table **users** et la table **annonces**: 

  ![image](https://user-images.githubusercontent.com/93135833/201039037-5d01fb43-1eca-4d83-9c8f-ce3fde149849.png) 
 
- **users**: table contenant toutes les informations concernant les utilisateurs:    

  ![image](https://user-images.githubusercontent.com/93135833/201039225-348f433b-c6d2-4b83-a873-bdb678e4993b.png)  

Voici le schéma de notre base de données: 
 
![Qtpets](https://user-images.githubusercontent.com/62069633/208316780-48b8d3a7-cf60-4346-8339-6e570957db92.png)


### Présenter votre API (s'il y en a), avec lien vers la documentation 

On a utilisé Express pour générer notre structure de fichiers de notre application backend et on utilise [Sequelize](https://sequelize.org/docs/v6/getting-started/) comme ORM pour simplifier la communication avec la base de données 

| Models  |  Relation(s) | Commentaire |
|---|---|---|
| Annonces  |  HasMany(Propositions) - belongsToMany(Pets) | Une annonce sur le site web|
|  Pets |  belongsTo(Users) - belongsToMany(Annonces)  |   L'animal d'un utilisateur  |
|  Users |  HasMany(Propositions) - hasMany(Pets)  |      Un utilisateur   |
|  Propositions |  belongsTo(Users) - belongsTo(Annonces)  | Une propositions sur le site web |  
  
  
[Lien vers la documentation de l'API](https://github.com/TommyRiquet/ProjetIntegration/wiki/Documentation-de-L'API)  
  

### Quels sont vos configurations ?
Configuration du Backend : [config.json](https://github.com/TommyRiquet/ProjetIntegration/tree/main/backend/config)

| Secret | Commentaire |
|---|---|
| TEST_DB_USERNAME | Le nom d'utilisateur utilisé pour la connexion avec la DB |
| TEST_DB_DATABASE | Le nom de la base de donnée à laquelle on se connecte |
| TEST_DB_HOST | L'hôte à laquelle on se connecte |
| TEST_DB_PASSWORD | Le mot de passe de la DB |

### Captures d'écrans
Voici les captures d'écrans des éléments utilisant beaucoup la DB   
**Page Mon Profil**  
![image](https://user-images.githubusercontent.com/93135833/206406855-cf73eba7-ed6f-4b37-9233-7e3d8e8df39b.png)  
**Page Annonces**  
![image](https://user-images.githubusercontent.com/93135833/206407388-292caeeb-6331-4d48-bd77-8ac028c5ab8d.png)  
**Page Propositions**  
![image](https://user-images.githubusercontent.com/93135833/206407526-8e33e7f8-c8cb-4915-86ca-2c9e9ef53747.png)  




