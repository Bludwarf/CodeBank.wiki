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

# Erreurs npm install

Exemple 1 :

	npm error Could not resolve dependency:
	npm error dev @angular-devkit/build-angular@"~0.1102.19" from the root project

Tentatives :

- Supprimer le dossier `node_modules/@angular-devkit/build-angular`
- Supprimer le package-lock
