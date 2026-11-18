# Usage

```sh
function usage() {
  echo "ma_fonction <monParamètre1> <monParamètre2>" >&2
  exit 1
}
```

# Suivi d'un fichier de log avec grep

```sh
tail -f error_log_frparvm37955927_traducteur.log | grep --line-buffered 't_adresse'
```

# Variables

```sh
MOUNT="/bin/mount"
basedir=`dirname $0`
JAR_NAME=$(basename -- "$JAR_PATH")
user=$(whoami)
RETOUR=$?
VAR=${!VARNAME} # Déclaration de variable avec un nom dynamique
ESCAPED_MULTILINE="${MULTILINE//$'\n'/\\n}" # Échappement des sauts de ligne contenu dans une variable (uniquement le premier si / au lieu de //)

"${1:?Erreur: le 1er paramètre est obligatoire}"
"${*: -1}" # Dernier argument
${*%${!#}} # Tous les arguments sauf le dernier

versionWithoutSnapshot="${version%%-SNAPSHOT}" # Suppression de suffixe
```

[Source](https://stackoverflow.com/a/11217798/1655155)
[Source](https://stackoverflow.com/a/33271194/1655155)

Vérification de variables :

```sh
if [ -z "$VAR" ]; then echo "Chaîne vide"; exit 1; fi
```

Autres conditions :

```sh
[[ $VAR == *"Sous chaîne"* ]]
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

# Installation de package

Installer le package `gettext`, si on ne trouve pas la commande `envsubst` :

```sh
which envsubst || (apt-get update -y && apt-get install gettext -y)
```

Pour Alpine :

```sh
which envsubst || (apk update && apk add gettext)
```

# Chemin

Boucler sur un chemin avec wildcards :

```bash
# Exemple : "dossier/*/fichier.txt"
local files
files=$*
if [ -z "$files" ]; then usage; fi

for file in $files; do
  echo "$file"
done
```

Si le chemin contient `**` : 

```bash
shopt -s globstar # Pour activer la recherche de fichier via **
```
[Source](https://askubuntu.com/a/1287138/941246)

# Lecture de fichier

Ligne par ligne :

```bash
while IFS="" read -r line || [ -n "$line" ]; do
    printf 'Ligne : %s\n' "$line"
  done <"$file"
```
[Source](https://stackoverflow.com/a/1521498/1655155).

# Fonctions

## Paramètres

```bash
  local OPTIND o save_jar_only
  save_jar_only=false
  while getopts ":j" o; do
    case "${o}" in
    j)
      save_jar_only=true
      ;;
    *)
      foo_usage
      ;;
    esac
  done
  shift $((OPTIND - 1))
```

## Retour booléen

Exemple avec une fonction qui teste si une chaîne apparaît dans un fichier :

```sh
# Déclaration de la fonction
function pom_contains_version {
  grep "<version>$1</version>" pom.xml --silent
}

# Utilisation de la fonction
if pom_contains_version "develop"; then # Le if se base sur le code retour de la fonction : $?
  # ...
fi
```

# Erreurs

Dans les exemples, on renvoie un statut 1, mais tout nombre différent de 0 est possible.

Lancer une erreur depuis une fonction :

```sh
echo "Impossible de trouver la version de develop sur GitLab" >&2
exit 1
```

Détecter une erreur lors du dernier appel de fonction :

```sh
if [ $? -ne 0 ]; then exit 1; fi
```