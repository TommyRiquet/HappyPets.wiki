# Méthodologie

### Quelles bonnes pratiques avez-vous décidé ensemble d'utiliser pour travailler ? 
#### Pratiques Agiles
Pour le choix de la méthodologie, nous avons décidé de mettre en avant notre cours de gestion de projet en utilisant de bonnes pratiques Agiles pour permettre à notre groupe d'atteindre ses objectifs, tout en restant centré sur l'humain et la communication.


### SCRUM  
#### Déroulement du projet
![image](https://user-images.githubusercontent.com/71312500/200071768-46c42bd3-f81a-419c-8c1a-7db921d2da23.png) 
<center>https://www.tuleap.org/fr/agile/comprendre-methode-agile-scrum-10-minutes</center>  

Dans le cadre de ce projet, il nous est demandé de travailler par Sprint, en respectant un maximum la méthode Scrum.  
Nous avons donc élu un Product Owner, qui sert d'intermédiaire entre le client et l'équipe de développement, ainsi qu'un Scrum Master qui s'occupe de suivre le bon déroulement de la méthode Scrum en impliquant chaque membre du groupe.  

##### Organisation du projet
###### Scrum Board  
Pour respecter un maximum la méthode Scrum, nous avons mis en place un Scrum Board sur Github à l'aide de Github Project, dans lequel nous pouvons consulter le Backlog, le Sprint Backlog, les tâches en cours d'implémentation, les tâches en cours de review, et celles qui sont terminées.  
La colonne New contient les User Stories qui ne sont pas encore achevées.  
![image](https://user-images.githubusercontent.com/71312500/200072802-7419eeed-9eb4-40d5-aab3-d62f36cee0c9.png)  
###### Labels
Pour améliorer l'organisation du Scrum Board, nous avons mis en place un système de Labels.  
Chacun servant à identifier l'issue, que ce soit un bug, une User Story ou une tâche technique.  
Nous avons aussi ajouté un Label pour chaque Sprint, pour mieux retrouver les User Stories terminées lors du ditsprint
![image](https://user-images.githubusercontent.com/71312500/200073177-9966e7f0-5044-4c71-9a60-6863c4ef9f51.png)  


### Comment votre code est-il organisé ? Quel linter est utilisé ?  
#### Organisation du code
```
ProjetIntegration
├─ README.md
│
├─ backend
│  ├─ config
│  │   └─ config.json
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
#### Linter
Nous avons choisi ESLint comme Linter pour notre code car nous l'avons déjà tous utilisé.    
![image](https://user-images.githubusercontent.com/71312500/200076968-72b52bb3-fedb-4499-896d-113128455fea.png)

### Comment votre git est-il utilisé ?
![18133](https://user-images.githubusercontent.com/71312500/200077220-039a1335-8e66-46ef-bb5a-bb85d689cf2b.png)
![01 What is git rebase](https://user-images.githubusercontent.com/71312500/200078171-f0d47c92-d462-4381-866d-2cf99e774936.svg)  
<center>https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase</center>



Afin de gérer au mieux notre Git, nous avons décidé d'utiliser des rebases pour permettre à notre historique sur Github d'être linéaire et facilement compréhensible pour une personne externe à notre projet.  
Nous travaillons chacun sur une branche personnelle à notre nom et utilisons des rebases lorsque nous mergeons vers la branche "dev". Les commits de chacun doivent être approuvés par quelqu'un d'autre grâce à une pull request.  
Pour la branche 'main', nous avons convenu d'utiliser des squashs pour chacun des sprints terminés afin de mieux rassembler le code.  








#### Sources
###### https://www.tuleap.org/fr/agile/comprendre-methode-agile-scrum-10-minutes
###### https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase










