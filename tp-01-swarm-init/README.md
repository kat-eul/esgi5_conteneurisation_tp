# Suite des commandes

1. Préparer 3 machines (VMs, cloud ou DinD) avec Docker Engine
![consigne1.png](img/consigne1.png)
2. **`docker swarm init`** sur le Manager
![consigne_2.png](img/consigne_2.png)
3. **`docker swarm join`** sur les 2 Workers avec le worker-token
![consigne_3_node2.png](img/consigne_3_node2.png)
![consigne_3_node3.png](img/consigne_3_node3.png)
4. **`docker service create --name web --replicas 4 nginx`**
![consigne_4.png](img/consigne_4.png)
![consigne_4_node.png](img/consigne_4_node.png)
5. Capturer la répartition initiale
![consigne_5.png](img/consigne_5.png)
6. Arrêter l'un des Workers (shutdown ou arrêt du daemon)
![consigne_6.png](img/consigne_6.png)
7. Capturer l'état du service - Swarm doit avoir replanifié les tâches perdues sur les nœuds restants
![consigne_7.png](img/consigne_7.png)
![consigne_7_node.png](img/consigne_7_node.png)

# Questions
- Comment vous avez simulé la panne (shutdown, kill, docker stop…)
Via la commande 'docker stop <container_name>' sur le worker.
- Analyse : les 4 réplicas ont-ils été restaurés ? En combien de temps ?
Les 4 réplicas ont été restaurés en une dizaine de secondes.
- Que se passerait-il si vous aviez perdu le Manager à la place ?
Si le manager avait été perdu, le swarm est toujours actif mais sans orchestrateur. Les workers continuent à éxécuter leurs services. Si l'un d'entre eux tombe, alors ses services ne serait pas transféré sur l'autre worker.