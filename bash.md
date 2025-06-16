# Arguments

```bash
"${*: -1}" # Dernier argument
${*%${!#}} # Tous les arguments sauf le dernier
```
[Source](https://stackoverflow.com/a/11217798/1655155)
[Source](https://stackoverflow.com/a/33271194/1655155)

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
