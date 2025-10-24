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

La charge affichée en haut à droite, indique plus ou moins le nombre de processeurs utilisés à 100 % sur les minutes écoulées (1, 5, 15).

Exemple : `load average: 0,98, 3,65, 9,16` indique qu'on utilise 1 processeur entier sur la dernière minute et 9,16 sur les 15 dernières minutes.

[Source](https://www.digitalocean.com/community/tutorials/load-average-in-linux)

Voir la section `lscpu` ci-dessous.

# lscpu

```bash
lscpu
```

Exemple pour une VM :

```
Architecture :                            x86_64
  Mode(s) opératoire(s) des processeurs : 32-bit, 64-bit
  Tailles des adresses:                   46 bits physical, 48 bits virtual
  Boutisme :                              Little Endian
Processeur(s) :                           1
  Liste de processeur(s) en ligne :       0
Identifiant constructeur :                GenuineIntel
  Nom de modèle :                         Intel Xeon Processor (Cascadelake)
    Famille de processeur :               6
    Modèle :                              85
    Thread(s) par cœur :                  1
    Cœur(s) par socket :                  1
    Socket(s) :                           1
```

Exemple pour un PC de dev :

```
Architecture:            x86_64
  CPU op-mode(s):        32-bit, 64-bit
  Address sizes:         39 bits physical, 48 bits virtual
  Byte Order:            Little Endian
CPU(s):                  8
  On-line CPU(s) list:   0-7
Vendor ID:               GenuineIntel
  Model name:            Intel(R) Core(TM) i7-10610U CPU @ 1.80GHz
    CPU family:          6
    Model:               142
    Thread(s) per core:  2
    Core(s) per socket:  4
    Socket(s):           1
```

Pour rappel : 

- `processor` : composant physique connecté à la carte mère
- `core` : plusieurs sur un même processeur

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

# Ports

Une alternative à la commande bien connue :

```shell
telnet <host> <port>
```

Qui indique plus de détails, est celle-ci :

```shell
nc -zv <host> <port>
```

Vérifier le processus qui écoute un certain port (exemple : "80") : 

```shell
netstat -ltnp | grep -w ':80'
```
