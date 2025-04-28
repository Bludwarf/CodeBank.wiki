# Typescript

Pour ignorer une règle spécifique (exemple avec la règle ) :

- Retrouver son nom (`rule name`) à partir de son numéro dans la liste : https://github.com/un-ts/eslint-plugin-sonar
- Ajouter un commentaire du type `eslint-disable-next-line` au-dessus de la ligne concernée

Exemple avec la règle [typescript:S6268](https://sonarsource.github.io/rspec/#/rspec/S6268/javascript) :

```ts
// eslint-disable-next-line @typescript-eslint/no-angular-bypass-sanitization
return domSanitizer.bypassSecurityTrustResourceUrl(svgIconSrc);
```

[Source](https://stackoverflow.com/a/67090871/1655155)
[Doc](https://www.webdevtutor.net/blog/typescript-sonar-suppress-warning)

