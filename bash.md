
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
