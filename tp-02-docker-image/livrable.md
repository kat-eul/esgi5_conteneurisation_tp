# Livrable
## Screenshots
![img.png](img/docker_run_hello-world.png)
![img.png](img/docker_ps.png)
docker build -t monsite:1.0 .
![img.png](img/docker_run.png)
![img.png](img/docker_push.png)

## Questions de validation
1. Quelle différence entre **image** et **conteneur** ? 
Une image est un fichier exécutable qui contient tout le nécessaire pour exécuter une application, tandis qu'un conteneur est une instance en cours d'exécution d'une image.

2. À quoi sert `-p 8081:80` ? Dans quel sens va le mapping ?
Cette commande permet de spécifier le port sur lequel le conteneur sera exposé. Le mapping va du port 8081 de l'hôte vers le port 80 du conteneur.

3. Différence entre `docker run` et `docker start` ?
'docker run' crée un nouveau conteneur à partir d'une image et l'exécute, tandis que 'docker start' démarre un conteneur existant qui a été arrêté.

4. Quelle commande donne la configuration complète d’un conteneur ?
La commande qui permet d'avoir la configuration complète d'un conteneur est `docker inspect <nom_du_conteneur>`.

5. Pourquoi tagger une image avant un `docker push` ?
Tagger un image permet permet d'historiser les version de l'image. 