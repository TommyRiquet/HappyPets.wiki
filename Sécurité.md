# Sécurité

## Hashage des mots de passes

Pour éviter toutes fuites de mot de passes ces derniers sont tout d'abord hasher dans le frontend en sha256 avec du sel puis serra rehasher dans le backend avec bcrypt du sel. Grâce à ce procédé, on empêche la récupération de mot de passe lors d'attaques de type man in the middle car il ne pourra récupérer que le premier hash du mot de passe mais ne pourra pas s'en servir lors d'une requête de connexion.

## Proxy et connexions

Pour apporter de la protection supplémentaire nous avons installé un Reverse-Proxy qui sera le seul à pouvoir communiquer avec notre application. Cela nous permettra d'anonymiser notre application et d'installer divers services tel qu'un pare-feu, une connexion https et fail2ban. Si la requête passe nos sécurités elle pourra accéder à notre frontend hosté sur Netlify. Netlify aura ensuite une connexion exclusive à notre backend qui lui-même aura une connexion exclusive à notre base de données.

## Capcha

Nous avons décider d'installer un Capcha pour permettre de réduire la quantité de spams sur notre site et parce qu'ils sont  une barrière efficace contre les attaques automatiques. Cela nous permettra de différencier automatiquement les utilisateurs humain des machines qui nous attaqueraient. Pour cela on a plusieurs choix qui nous sont possible, comme une case a cochée, une suite de caractères a réécrire ou un différentiation d'images.