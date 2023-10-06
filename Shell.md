# Suivi d'un fichier de log avec grep

```sh
tail -f error_log_frparvm37955927_traducteur.log | grep --line-buffered 't_adresse'
```

# Variables

```sh
MOUNT="/bin/mount"
basedir=`dirname $0`
user=$(whoami)
RETOUR=$?
```

# Aperçu de fichier

Première ligne d'un fichier.

```sh
head -n 1 file.txt
```

Dernière ligne d'un fichier

```sh
tail -n 1 file.txt
```

# Installation de package pour une commande

Exemple : si on ne trouve pas la commande `envsubst`, on installe le package `gettext-base` :

```sh
which envsubst || (apt-get update -y && apt-get install gettext-base -y)
```
