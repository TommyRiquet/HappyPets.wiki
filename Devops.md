# Devops

## Ce que vous avez réalisé dans le cadre du cours de Mr Castiaux… ou même en dehors ! (Déploiement automatisé et continu, tests automatiques, …)

### Automatisation des Tests
Nous avons actuellement deux workflows qui s'exécutent lorsqu'une pull request est soumise et lors d'un push sur la branche main.  
Nous utilisons les Github Actions pour automatiser les tests, ceux-ci exécutent deux [fichiers .yml](https://github.com/TommyRiquet/ProjetIntegration/tree/main/.github/workflows).

| Nom | Fonction | Version|
|---|---|---|
| BackendTests | Lancement des tests du Backend | node 16.x/18.x |
| FrontendTests | Lancement des tests du Frontend | node 16.x/18.x |

Exemple :  
![image](https://user-images.githubusercontent.com/71312500/206266305-74c07390-0575-4df4-b1b2-be45a5680237.png)
#### Structure des fichiers yml
##### [Fichier test-backend.yml](https://github.com/TommyRiquet/ProjetIntegration/blob/main/.github/workflows/test-backend.yml)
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
   

##### [Fichier test-frontend.yml](https://github.com/TommyRiquet/ProjetIntegration/blob/main/.github/workflows/test-frontend.yml)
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



### Github Secrets
Nous avons utilisé 4 Github Secrets dans le cadre de notre projet;
|Nom|Utilité|
|---|---|
|TEST_DB_DATABASE||
|TEST_DB_DATABASE||
|TEST_DB_DATABASE||
![image](https://user-images.githubusercontent.com/71312500/206268258-81d3a183-30bd-4606-a0cc-3a86816bbf12.png)





