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

|                   | NodeJS | [Mozilla](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Modules) |   |   |
|-------------------|--------|-------------------------------------------------------------------------------|---|---|
| Export par défaut |        | `export default <expr>;`                                                      |   |   |
| Export nommé      |        | `export {<expr> as <id>};`                                                    |   |   |
| Import par défaut |        | `import <expr> from "./module.js";`                                           |   |   |
| Import nommé      |        | `import {<id>} from "./module.js";`                                           |   |   |
