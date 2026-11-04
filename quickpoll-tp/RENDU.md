# Étape 1

Lancer les noeuds (manager et workers) :
local > docker compose up -d

Initialiser le swarm :
manager > docker swarm init
workers > docker swarm join <token>

manager > docker node update --label-add db=true worker1
manager > docker service create --name registry --publish 5000:5000 registry:2
local > ./scripts/build-and-push.sh
local > docker cp . manager:/quickpoll-tp

# Étape 2
Commandes utiles pour cette étape :
manager > docker service log <service> 
manager > docker stack 
manager > docker stack deploy -c stack.yml quickpoll

## Base de donnée non fixe
![img.png](img/2_error1_avant.png)

En l'état, l'image que l'on souhaite récupérer est présente sur la registry précédement créée. 
Or, le stack.yml ne définit pas la récupération de l'image depuis notre registry et chercher à accéder au registry de docker. 
L'erreur occure à ce moment là car nous ne sommes pas connecté à docker hub. 
Pour corriger ce problème, il faut modifier le stack.yml pour que l'image soit récupérée depuis notre registry privé.

Je modifie donc les occurences de : `image: <nom_de_l'image>` par `image: 127.0.0.2:5000/<nom_de_l'image>`

Résultat après modification : 
![img.png](img/2_error1_apres.png)
On observe que l'image est bien récupérée concernant le service api. 

## Deploy manquants
![2_error2_avant.png](img/2_error2_avant.png)
Il faut maintenant corriger stack.yml afin de deploy les autres services.
J'ai mis la bdd sur le worker avec le label db=true.
![img.png](img/2_error2_apres.png)

## Service API se lance avant bdd et plante
![img.png](img/2_error3_avant.png)

J'ai ajouté un retry_policy sur le service api afin qu'il ressaye de se lancer si la bdd n'est pas encore disponible.

## Application non disponible sur le web
![img.png](img/2_solution4.png)

FINALLY
![img.png](img/2_FIN.png)

# Étape 3
Pour que l’API fonctionne quand la base se lance après, on la rend tolérante aux dépendances indisponibles : 
on ajoute un retry avec backoff exponentiel au démarrage, un healthcheck et une politique de redémarrage. 
La bonne réponse architecturale est que les services doivent être résilients par conception : 
ils doivent gérer les erreurs temporaires et attendre que leurs dépendances soient prêtes, 
plutôt que de compter sur l’ordre de lancement d’un orchestrateur.

