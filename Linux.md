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

Retrouver un groupe à partir de son id (numérique ou textuel) :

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

Cf. https://gist.github.com/Bludwarf/345f1668ee83f5df0975c392085d61cb.

## OOM-Killer

Processus killés par manque de mémoire : https://www.oracle.com/fr/technical-resources/articles/it-infrastructure/dev-oom-killer.html

Ajustements : https://www.baeldung.com/linux/memory-overcommitment-oom-killer

# Cron

Tous les 1er lundi de chaque mois, à 6h :

```
0 6 */100,1-7 * MON
```
[Source](https://superuser.com/questions/428807/run-a-cron-job-on-the-first-monday-of-every-month)

# Telnet

Une alternative à la commande bien connue :

```shell
telnet <host> <port>
```

Qui indique plus de détails, est celle-ci :

```shell
nc -zv <host> <port>
```
