# Builder

Attention quand on utilise un `@Builder` de Lombok, MapStruct se met à utiliser les builders générés par Lombok. Si on ne souhaite pas qu'il le fasse il faut ajouter l'annotation suivante au mapper : 

```java
@Mapper(builder = @Builder(disableBuilder = true))
```
