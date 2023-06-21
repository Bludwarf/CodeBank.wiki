# Connexion interactive à un conteneur

```bash
sudo docker exec -it <CONTAINER_NAME> /bin/bash
```

# Logs

Surveiller la taille des logs :

```bash
watch ls -lh /var/lib/docker/containers/*/*.log
```