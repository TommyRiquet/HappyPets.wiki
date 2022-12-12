# Devops

## Automatisation des Tests
Nous avons actuellement deux workflows qui s'exécutent lorsqu'une pull request est soumise et lors d'un push sur la branche main.  
Nous utilisons les Github Actions pour automatiser les tests, ceux-ci exécutent deux [fichiers .yml](https://github.com/TommyRiquet/ProjetIntegration/tree/main/.github/workflows).

| Nom | Fonction | Version|
|---|---|---|
| BackendTests | Lancement des tests du Backend | node 16.x/18.x |
| FrontendTests | Lancement des tests du Frontend | node 16.x/18.x |

Exemple :  
![image](https://user-images.githubusercontent.com/71312500/206266305-74c07390-0575-4df4-b1b2-be45a5680237.png)
### Structure des fichiers yml
#### [Fichier test-backend.yml](https://github.com/TommyRiquet/ProjetIntegration/blob/main/.github/workflows/test-backend.yml)
```yml
###
# Nom du fichier
name: BackendTests 
###

###
# Trigger du fichier
on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]
###

jobs:
  test:

    ###
    # Evènement d'exécution 
    runs-on: ubuntu-latest
    ###

    strategy:
      matrix:

        ###
        # Version de NodeJs utilisé
        node-version: [16.x, 18.x]
        ###

    steps:
    - uses: actions/checkout@v3
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
        cache-dependency-path: 'backend/package.json'
      
      ###
      # Modificaion du fichier de config pour y ajouter les Github Secrets
    - run: sed -i "s/root/${{ secrets.TEST_DB_USERNAME }}/g" ./backend/config/config.json
    - run: sed -i "s/null/\"${{ secrets.TEST_DB_PASSWORD }}\"/g" ./backend/config/config.json
    - run: sed -i "s/qtpets/${{ secrets.TEST_DB_DATABASE }}/g" ./backend/config/config.json
    - run: sed -i "s/localhost/${{ secrets.TEST_DB_HOST }}/g" ./backend/config/config.json
      ###

      ###
      # Installation des dépendances du dossier backend
    - run: npm i
      working-directory: 'backend/'
     ###

      ###
      # Lancement des tests dans le dossier backend
    - run: npm test
      working-directory: 'backend/'
     ###
```
   

#### [Fichier test-frontend.yml](https://github.com/TommyRiquet/ProjetIntegration/blob/main/.github/workflows/test-frontend.yml)
```yml
###
# Nom du fichier
name: FrontendTests
###

###
# Trigger du fichier
on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]
###

jobs:
  test:

    ###
    # Evènement d'exécution 
    runs-on: ubuntu-latest
    ###

    strategy:
      matrix:

        ###
        # Version de NodeJs utilisé
        node-version: [16.x, 18.x]
        ###

    steps:
    - uses: actions/checkout@v3
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
        cache-dependency-path: 'backend/package.json'

      ###
      # Installation des dépendances du dossier Web App Frontend
    - run: npm i
      working-directory: 'Web App Frontend/'
     ###

      ###
      # Lancement des tests dans le dossier Web App Frontend
    - run: npm test
      working-directory: 'Web App Frontend/'
     ###
```



## Github Secrets
Nous avons utilisé 4 Github Secrets dans le cadre de notre projet;
|Nom|Utilité|
|---|---|
|TEST_DB_DATABASE|Nom de la base de données|
|TEST_DB_HOST|Nom de l'hôte|
|TEST_DB_PASSWORD|Mot de passe de la base de données|
|TEST_DB_USERNAME|Nom d'utilisateur pour la base de données|

![image](https://user-images.githubusercontent.com/71312500/206268258-81d3a183-30bd-4606-a0cc-3a86816bbf12.png)


## Github Template
Pour faciliter notre utilisation de Github, j'ai crée 3 templates que nous utilisons pour la rédaction de nos Issues ([Voir ici](https://github.com/TommyRiquet/ProjetIntegration/tree/main/.github/ISSUE_TEMPLATE)).  
Celles-ci permettent de garder la même structure d'issues dans les cas cités ci-dessous.  

![image](https://user-images.githubusercontent.com/71312500/206268696-74050b7c-2c94-4ac9-81df-e25fe99dd39e.png)  

|Nom|Utilité|
|---|---|
|Rapport de Bug|Lorsqu'on découvre un bug|
|Tâche Technique|Une tâche technique|
|User Story|Un besoin client|


## Déploiement Continu
### Déploiement du Frontend
Nous avons utilisé Netlify pour le déploiement du Frontend.  
<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/71312500/206270083-210b8e9f-ac4e-4b5f-b5ae-9ab032e9f0d1.png)

</details>
Son utilisation est très simple et facile à mettre en place.  
La seule modification qu'il fallait apporter était l'url de requête du backend, celle-ci étant dans le fichier de configuration du Frontend.  
Un simple petit script avant le lancement du build ferait l'affaire.  

[config.json](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/config.json) : fichier de configuration frontend    
[netlify.toml](https://github.com/TommyRiquet/ProjetIntegration/blob/main/netlify.toml) : fichier de configuration de netlify   

``` sh
sed -i 's|http://localhost:3001|<URL-BACKEND>|g' src/config.json | npm run build
```

### Déploiement du Backend
Nous avons utilisé DigitalOcean pour le déploiement du Backend.  

<details>
<summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/71312500/206272225-29622cd0-b836-4885-b1c5-5bb5751a53ce.png)

</details>
Pour le bon fonctionnement du déploiement, nous avons besoin de 5 variables d'environnement;

|Nom|Utilité|
|---|---|
|NODE_ENV| le mode d'execution de l'application (ici "production")|
|PROD_DB_DATABASE|Nom de la base de données de production|
|PROD_DB_HOST|Nom de l'hôte|
|PROD_DB_PASSWORD|Mot de passe de la base de données de production|
|PROD_DB_USERNAME|Nom d'utilisateur pour la base de données de production|
  
Et d'un petit script pour ajouter tout cela aux fichiers  
##### Script yml
``` yml
envs:
- key: PROD_DB_USERNAME
  scope: RUN_AND_BUILD_TIME
  type: SECRET
  value: EV[1:+GhcSI8JdOrqR+tSEuSkoSg9Grxctkua:9Qr504GtDr2nFKua0gt21NtllRcHIX2AmVU=]
- key: PROD_DB_PASSWORD
  scope: RUN_AND_BUILD_TIME
  type: SECRET
  value: EV[1:rQNjqsfVGvtmQ83F3Z9URaiRVFuQKOS7:xTYqTZnPkMXWqh35JmEQSHBSC7B/0v/9oys=]
- key: PROD_DB_HOST
  scope: RUN_AND_BUILD_TIME
  type: SECRET
  value: EV[1:4UHtYwE86WfDrx6WacaWzUxA0adQAE2t:RNAt1ITHEt+1ns6cCTqjDZNc9ZW0DkXn/SDsTMw1v3ct2XHLxS0y/rw=]
- key: PROD_DB_DATABASE
  scope: RUN_AND_BUILD_TIME
  type: SECRET
  value: EV[1:e5jf2mrt0wk1PcUifkBAA8yDDev9JdYs:HSB1i0QAk66mvTDjwPRNHODlIglNZ58iFgw=]
- key: NODE_ENV
  scope: RUN_AND_BUILD_TIME
  value: production
name: happy-pets-backend
region: ams
services:
- build_command: |-
    #!/bin/bash
    sed -i "s/root/$PROD_DB_USERNAME/g" config/config.json
    sed -i "s/null/\"$PROD_DB_PASSWORD\"/g" config/config.json
    sed -i "s/qtpets/$PROD_DB_DATABASE/g" config/config.json
    sed -i "s/localhost/$PROD_DB_HOST/g" config/config.json
  environment_slug: node-js
  github:
    branch: main
    deploy_on_push: true
    repo: TommyRiquet/ProjetIntegration
  http_port: 3001
  instance_count: 1
  instance_size_slug: basic-xxs
  name: projetintegration-backend
  routes:
  - path: /
  run_command: npm start
  source_dir: backend

```

