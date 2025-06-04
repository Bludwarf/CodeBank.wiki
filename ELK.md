# Scripted Fields

Pour debug, on change le type en `Keyword` et on encapsule le code avec :

```
try {
    emit(doc['content.keyword'][0]);
} catch (Exception e) {
    emit(e.toString());
}
```

Garde si champ `message.keyword` existe et valué :

```
if (!doc.containsKey("message.keyword") || doc['message.keyword'].size() == 0) return;
```

Découper le champ `message.keyword` avec `;` :

```
doc['message.keyword'][0].splitOnToken(";");
```

[Syntaxe](https://www.elastic.co/guide/en/elasticsearch/reference/8.3/modules-scripting-expression.html)
[Expression Régulière](https://discuss.elastic.co/t/painless-scripted-fields-with-regex/121430)