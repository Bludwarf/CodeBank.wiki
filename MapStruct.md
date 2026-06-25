# Builder

Attention quand on utilise un `@Builder` de Lombok, MapStruct se met à utiliser les builders générés par Lombok.

Cela peut poser plusieurs problèmes :

- les getters "transient" (qui n'apparaissent pas dans les champs, donc pas non plus dans le builder) sont ignorés
- les méthodes annotées `@AfterMapping` ne sont plus appelées car la `@MappingTarget` n'est plus de type `T` mais de type `T.TBuilder`

Si on ne souhaite pas prendre en compte les builders Lombok dans MapStruct, il faut ajouter l'annotation suivante au mapper : 

```java
@Mapper(builder = @Builder(disableBuilder = true))
```

# Conflits avec Lombok

```xml
<!-- Pour éviter les conflits entre Lombok et MapStruct (typiquement boolean/Boolean) -->
<path>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok-mapstruct-binding</artifactId>
    <version>0.2.0</version>
</path>
```