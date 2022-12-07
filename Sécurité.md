# Sécurité

## Hashage des mots de passes

Pour éviter toute fuite de mot de passes ces derniers sont tout d'abord hasher dans le frontend en sha256 avec du sel puis serra rehasher dans le backend avec bcrypt du sel. Grâce à ce procéder on empêche la récupération de mot de passe lors d'attaques de type man in the middle car il ne pourra récupérer que le premier hash du mot de passe mais ne pourra pas s'en servir lors d'une requête de connexion.

## Proxy et connexions

Pour apporter de la protection supplémentaire nous avons installer un Reverse-Proxy qui serra le seul à pouvoir communiquer avec notre application. Cela nous permettra d'anonymiser notre application et d'installer divers services tel qu'un pare-feu, une connexion https et fail2ban. Si la requête passe nos sécurité elle pourra accéder à notre frontend hoster sur Netlify. Netlify aura ensuite une connexion exclusive à notre backend qui lui même aura une connexion exclusive à notre base de données.

## 