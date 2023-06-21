# Connexion interactive à un conteneur

```bash
sudo docker exec -it <CONTAINER_NAME> /bin/bash
```

# Logs

Surveiller la taille des logs :

```bash
watch ls -lh /var/lib/docker/containers/*/*.log*
```

Rotation des logs : https://medium.com/free-code-camp/how-to-setup-log-rotation-for-a-docker-container-a508093912b2

Dans la solution proposée, il n'est pas nécessaire de préciser le `driver` si on utilise déjà celui par défaut, à savoir `json-file`.
