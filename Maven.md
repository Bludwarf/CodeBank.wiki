# Modèles de fichiers

Cf [gist](https://gist.github.com/Bludwarf/bf61244c7f691d164a9e8d6dd1c94c34)

# Options de compilation

Compiler uniquement certains projets : 

```sh
mvn compile --projects "projet1,projet2" --also-make --also-make-dependents
```

Lancer les tests sans relancer la compilation : 

```sh
mvn test -Dmaven.source.skip=true -Dmaven.main.skip
```