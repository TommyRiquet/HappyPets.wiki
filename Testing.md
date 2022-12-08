# Testing

### Test unitaires + code covergae

- Test de la page [register](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Pages/Register/Register.test.js) nous testons la validité des inputs.

- Test de la page [DetailAnnonce](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Pages/DetailAnnonce/DetailAnnonce.test.js) nous testons la validité de l'API ainsi que l'affichage des modal.

- Test de la page [CreatePets](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Pages/CreatePet/CreatePet.test.js) nous testons la validité des inputs.

- Test de la page [Annonces](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Pages/Annonces/Annonces.test.js) nous testons la validité de l'API et le bon render de la page.

- Test du composant [UserCard](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Components/UserCard/UserCard.test.js) nous testons la validité du composant quand on lui donne des props.

- Test du composant [AnimalCard](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Components/AnimalCard/AnimalCard.test.js) nous testons la validité du composant quand on lui donne des props.

- Test du composant [CustomNavbar](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Components/CustomNavbar/CustomNavbar.test.js) nous testons la validité du composant quand on lui donne des paramètres.

- Test de la composant [Report](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Components/Report/Report.test.js) nous testons la validité de l'API et le bon render du composant.

- Test de la page [ReturnButton](https://github.com/TommyRiquet/ProjetIntegration/blob/main/Web%20App%20Frontend/src/Components/ReturnButton/ReturnButton.test.js) nous testons la validité du fonctionnement du button et le bon render.

- Code [coverage](https://cdn.discordapp.com/attachments/1020036547254439969/1042415990706814997/image.png)

### Tests d'intégration 

- Test pour tester la validité des routes backend [Admin ](https://github.com/TommyRiquet/ProjetIntegration/blob/main/backend/test/Admin.test.js)

- Test pour tester la validité des routes backend [Annonces ](https://github.com/TommyRiquet/ProjetIntegration/blob/main/backend/test/Annonces.test.js)

- Test pour tester la validité des routes backend [Pets](https://github.com/TommyRiquet/ProjetIntegration/blob/main/backend/test/Pets.test.js)

- Test pour tester la validité des routes backend [Propositions ](https://github.com/TommyRiquet/ProjetIntegration/blob/main/backend/test/Propositions.test.js)

- Test pour tester la validité des routes backend [Users ](https://github.com/TommyRiquet/ProjetIntegration/blob/main/backend/test/Users.test.js)

- code [coverage](https://cdn.discordapp.com/attachments/664115739648720906/1050330294068183100/image.png)

### Tests End 2 End 


### Bilan  (Qu'avez-vous réalisé comme tests ? Quand ? Comment ? De Quel type ? Que lest votre point de vue ? )

Les tests réalisés test pas mal de chose cela va de l'API, aux inputs , au montage de composent, les props et les paramètres.<br>
Pour réaliser les tests nous avons tout d'abord fait des tests avec des valeurs ou situations où tout devrait fonctionner normalement.<br>
Ensuite nous sommes passer au cas où cela ne devrait pas fonctionner dans ce cas-ci nous avons essayé de nous mettre à la place de l'utilisateur et d'imaginer ce qu'il pourrait entrer d'incorrect.<br>
Certains tests on été pensés avant mais la plus part ont été réaliser après que le code est été écrit.<br>
Mon point de vue est que les tests backend sont les plus importants car avec un backend solide il ne devrait pas arriver trop de problèmes.<br>
Bien sùr il faut également faire attention aux inputs et autres.