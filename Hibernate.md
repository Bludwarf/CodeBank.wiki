# Join

Pour avoir :

| Table A | Table B |
|---------|---------|
| id      | a_id    |

A.java :

```java
@Id
ID id;

@OneToOne
@PrimaryKeyJoinColumn
B b;
```

B.java :

```java
@Id
ID id;
```

# NamingStrategy

Pour configurer en `snake_case` avec Spring Data JPA >= 2.2.1 :

```properties
spring.jpa.properties.hibernate.physical_naming_strategy=org.hibernate.boot.model.naming.CamelCaseToUnderscoresNamingStrategy
```
[Source](https://vladmihalcea.com/hibernate-physical-naming-strategy/) [Source](https://stackoverflow.com/a/61891400/1655155)
