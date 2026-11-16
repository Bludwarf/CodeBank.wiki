# Regex

Récupérer toutes les occurences :

```javascript
[... "my-string".matchAll(/my-regex/g)] // -> Array<Array<string>> : Tableau de matches
```

# QueryParams/URLSearchParams

```javascript
const queryParams = new URLSearchParams({
	paramName: paramStringValue,
});
```

# Modules

|                   | NodeJS                              | [Mozilla](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Modules) |
|-------------------|-------------------------------------|-------------------------------------------------------------------------------|
| Acronyme          | CJS pour Common.js Modules          | ESM pour ES Modules (modules natifs à ECMAScript)                             |
| Extensions NodeJS | *.js ou *.cjs                       | *.js ou *.mjs                                                                 |
| Type package.json | `commonjs`                          | `module`                                                                      |
| Export par défaut | `module.exports = <expr>;`          | `export default <expr>;`                                                      |
| Export nommé      | `module.exports = {<id>}`           | `export {<id>};`                                                              |
| Export nommé 2    | `module.exports = {<id>: <expr>}`   |                                                                               |
| Export renommé    | `module.exports = {<id2>: <id>}`    | `export {<id> as <id2>};`                                                     |
| Import par défaut | `const <id> = require('./module');` | `import <expr> from "./module.js";`                                           |
| Import nommé      | `const {<id>} = require('./module');` | `import {<id>} from "./module.js";`                                         |
| Import renommé    | `const {<id>: <i2>} = require('./module');` | `import {<id> as <id2>} from "./module.js";`                          |

Dans le package.json, on peut également fournir l'attribut type : "module" ou "commonjs".

## Standalone : option 1

Pour inclure un fichier js standalone (sans gestion des modules) avec NodeJS :

```js
require('./lib')();
```

Avec lib.js :

```js
if (typeof module !== 'undefined') {
    module.exports = function() {
        this.MaClasse = MaClasse;
    }
}
```
[Source](https://stackoverflow.com/a/28066576/1655155)

## Standalone : option 2

On peut également remplacer les déclarations par des expressions. Donc l'exemple de l'option 1 devient :

```js
require('./lib');
```

Avec lib.js :

```js
MaClasse = class {} // On a transformé la déclaration de fonction en expression fonctionnelle
```

## Standalone : option 3

Encore une [autre manière](https://stackoverflow.com/a/55929736/1655155), qui nécessite de bien comprendre le [hoisting](https://stackoverflow.com/a/9467181/1655155).

## Standalone : build

Réponses très intéressantes sur le build : https://stackoverflow.com/a/58042841/1655155 et https://stackoverflow.com/a/60175555/1655155

# jsdoc

[Type paramétré](https://github.com/google/closure-compiler/wiki/Generic-Types)

# Test unitaire avec jest + jQuery

```bash
npm install --save-dev jest-environment-jsdom
```

[Source](https://jestjs.io/docs/tutorial-jquery) [Source](https://jestjs.io/docs/configuration#testenvironment-string)

```javascript
/**
 * @jest-environment jsdom
 */

const {readFileSync} = require("fs");
window.$ = require('jquery');

test(`maFonction`, () => {

    loadPage('/issues/18704');
    expect(maFonction).toEqual(monAttendu)

})

function loadPage(path) {
    document.body.innerHTML = readFileSync('./test-resources/pages' + path + '.html').toString()
}

```

# Fetch

Récupérer un asset :

```javascript
/**
 * @param assetPath {string} chemin relatif au dossier <code>assets</code>, sans séparateur en préfixe
 */
export function fetchAssetFile(assetPath) {
    return fetch(`${document.baseURI}assets/${assetPath}`)
}
```

# Redirection

Attention avant d'ouvrir une popup a bien penser au `baseURI` (surtout dans GitHub Pages).

- ✅ Complet avec baseURI : `${document.baseURI}dossier/fichier`
- ✅ Relatif : `fichier`
- ✅ Relatif : `../autre-dossier/fichier`
- ❌ Absolu : `/dossier/fichier`
