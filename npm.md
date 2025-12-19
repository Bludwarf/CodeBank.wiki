# Mise à jour de paquets

```bash
npm audit fix
npm update --include=dev
```

Si la commande `update` ne met pas à jour les versions dans le package-lock.json, dans ce cas, supprimer le fichier puis faire un `npm install`.

Pour vérifier les versions d'un package : https://semver.npmjs.com/.

On peut aussi vérifier les packages inutilisées ou "désuets" avec :

```bash
npx npm-check
```

# Ancienne version Node

Ajouter l'option `--lockfile-version 1` pour builder pour une ancienne version de Node (Node < 14? et npm < 7).

# Erreur ERESOLVE

Cf. [Migration Angular](Angular#erreur-eresolve)
