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
| Export par défaut | `module.exports = <expr>;`          | `export default <expr>;`                                                      |
| Export nommé      |                                     | `export {<expr> as <id>};`                                                    |
| Import par défaut | `const <id> = require('./module');` | `import <expr> from "./module.js";`                                           |
| Import nommé      |                                     | `import {<id>} from "./module.js";`                                           |

Pour inclure un fichier sans gestion des modules avec NodeJS :

```js
const fs = require('fs');

eval(fs.readFileSync('lib.js').toString()); // source : https://stackoverflow.com/a/5809968/1655155
```

# jsdoc

[Type paramétré](https://github.com/google/closure-compiler/wiki/Generic-Types)