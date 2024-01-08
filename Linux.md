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
