# Regex

Récupérer toutes les occurences :

```javascript
[... "my-string".matchAll(/my-regex/g)] // -> Array<Array<string>> : Tableau de matches
```

# QueryParams/URLSearchParams

```javascript
const queryParams = new URLSearchParams({
	'paramName': paramStringValue,
});
```
