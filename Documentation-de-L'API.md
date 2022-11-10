# Documentation de l'API
## Annonces

### Routes /annonces
```
GET /annonces?limit={limit}&offset={offset}&typePet={typePet[0]}&typeAnnonce={typeAnnonce[0]}&DogFriendly={BOOLEAN}&CatFriendly={BOOLEAN}&KidFriendly={BOOLEAN}
```
Method : 'GET'  
Route principal de /annonces pour récupérer les annonces.  
@return {Array} - Tableau d'annonces  
  
@query {Number} limit - Nombre d'annonces à retourner  
@query {Number} offset - Nombre d'annonces à sauter  
@query {String} typePet - Recherche par type d'animal  
@query {String} typeAnnonce - Recherche par type d'annonce  
@query {String} DogFriendly - Recherche par appréciation de l'animal pour les autres chiens  
@query {String} CatFriendly - Recherche par appréciation de l'animal pour les autres chats   
@query {String} KidFriendly - Recherche par appréciation de l'animal pour les enfants  



### Routes /annonces/amount
```
GET /annonces/amount
```
Method : 'GET'  
Route pour récupérer la taille des annonces.  
@return {Array.length} - Taille du Tableau d'annonces  
  



### Routes /annonces/detailAnnonce
```
GET /annonces/detailAnnonce
```
Method : 'GET'  
Route pour récupérer la taille des annonces.  
@return {string} - Details de l'Annonce 
  
@query {Number} id - id de l'annonce à retourner  




### Routes /annonces/me
```
GET /annonces/me
```
Method : 'GET'  
Route pour récuperer les annonces d'un utilisateur 
@return {Array} List Annonce - Liste des annonces d'un utilisateur
    
@query {Number} limit - Nombre d'annonces à retourner  
@query {Number} offset - Nombre d'annonces à sauter  

### Routes /annonces/
```
POST /annonces/
```
Method : 'POST'  
Route pour créer un nouvelle annonce  
@return {number} status - Statut de la requête  
    
@body {Object} annonce - annonce à créer  






## Pets

### Routes /pets/
```
GET /pets/
```
Method : 'GET'  
Route pour récupérer la entièreté des animaux.  
@return {Array} - Liste des animaux 
  

### Routes /pets/
```
POST /pets/
```
Method : 'POST'  
Route pour créer un animal.  
@return {Object} - l'animal crée 
  






## Propositions

### Routes /propositions/
```
GET /propositions/
```
Method : 'GET'  
Route pour récupérer les propositions
@return {Array} List Propositions - Liste des propositions
    
@query {Number} offset - Nombre d'annonces à sauter  



### Routes /propositions/annonce
```
GET /propositions/annonce
```
Method : 'GET'  
Route pour récupérer les propositions d'une annonce
@return {Array} List Propositions - Liste des propositions
    
@query {Number} id - id de l'annonce 
@query {Number} offset - Nombre d'annonces à sauter  

  






## Users

### Routes /users/info
```
GET /users/info
```
Method : 'GET'  
Route pour récupérer les propositions
@return {Object} User - Info de l'utilisateur
    
@query {Number} id - id du User


### Routes /checkemail/:email
```
GET /checkemail/:email
```
Method : 'GET'  
Route pour vérifier si l'email existe dans la db
@return {BOOLEAN} UserExist - Si true, email existe
    
@query {string} email - email du User



