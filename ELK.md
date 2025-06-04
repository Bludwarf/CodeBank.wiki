# Scripted Fields

Pour debug, on change le type en `Keyword` et on encapsule le code avec :

```java
try {
    emit(doc['content.keyword'][0]);
} catch (Exception e) {
    emit(e.toString());
}
```

Garde si champ `message.keyword` existe et valué :

```java
if (!doc.containsKey("message.keyword") || doc['message.keyword'].size() == 0) return;
```

Découper le champ `message.keyword` avec `;` :

```java
doc['message.keyword'][0].splitOnToken(";");
```

[Langage](https://www.elastic.co/guide/en/elasticsearch/reference/8.3/modules-scripting-painless.html)
[Syntaxe](https://www.elastic.co/guide/en/elasticsearch/reference/8.3/modules-scripting-expression.html)

## RegEx

[Forum](https://discuss.elastic.co/t/painless-scripted-fields-with-regex/121430)

Exemple : récupérer un id dans une URL :

```java
try {
    def content = doc['content.keyword'][0];
    def m = /"\/v1\/accounts\/(.+?)"/.matcher(content);
    if (m.find()) {
        emit(m.group(1));
    }
} catch (Exception e) {
    emit(e.toString());
}
```
