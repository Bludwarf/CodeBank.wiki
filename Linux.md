# Utilisateurs et groupe

Ajouter un groupe :

```shell
groupadd <groupe>
```

Ajouter un utilisateur :

```shell
useradd --gid <groupe> <utilisateur>
```

Ajouter un groupe à utilisateur :

```shell
usermod --gid <groupe> <utilisateur>
```

Retrouver un utilisateur à partir de son id :

```shell
id <id>
```

Retrouver un groupe à partir de son id :

```shell
getent group <id>
```

Supprimer un utilisateur :

```shell
userdel <utilisateur>
```

Supprimer un groupe :

```shell
groupdel <groupe>
```
# Disque

Stats globales :

```shell
df -h
```

Utilisation d'un dossier :

```shell
du -h | sort -rh | more
```

Idem par fichier :

```shell
ls -lhS | more
```

# Processus

## Liste

```shell
top
```

Réglages :

- `f`, choisir la colonne à trier puis `s` puis `q`
- `x` pour mettre en valeur la colonne triée
- `o` puis `UTIL.=monuser` puis filtrer sur le user (`=` pour supprimer tous les filtres)
- `E` pour changer les unités dans l'en-tête
- `e` pour changer les unités dans le tableau
- `X` puis `-1` pour mettre la largeur des colonnes en auto
- `W` pour sauvegarder ces réglages
- `i` pour afficher uniquement les processus actifs

## Écrire dans un fichier

Créer le script ps.sh :

```shell
# Écrit les 10 tâches les plus consommatrices de mémoire dans un fichier de log
sudo ps -ax -o pid,%cpu,rss,user --sort=-rss | head -n11 | tail -n10 | sed "s/^/$(date '+%Y-%m-%d %H:%M:%S'): /" >> ps.log

# Limite la taille du fichier de log
tail -n1000 ps.log | sponge ps.log
```

Ajouter le cron : `* * * * * ~/ps.sh`

## OOM-Killer

Processus killés par manque de mémoire : https://www.oracle.com/fr/technical-resources/articles/it-infrastructure/dev-oom-killer.html
