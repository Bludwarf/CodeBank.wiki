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

# Transaction imbriquées

Attention aux transactions imbriquées, il faut s'assurer que les entités sont bien refresh avant de retourner dans la transaction parente.

Pour cela on appelle l'`EntityManager` :

```
save()    Marque l'entité comme dirty
flush()   Exécute le SQL UPDATE en DB
refresh() Relit la DB → @Formula calculées (uniquement si on manipule un objet déclaré commun entre les deux transactions)
clear()   Vide entièrement le contexte de persistance. Les entités deviennent détachées.
```

Pour savoir si une entité est non détachée :

```java
entityManager.contains(entity);
```

Pour avoir le nom de la transaction courante (en général, le nom qualifié de la méthode qui l'a créée) :

```java
TransactionSynchronizationManager.getCurrentTransactionName();
```

# Transaction silently rolled back (Spring)

Erreur :

```
org.springframework.transaction.UnexpectedRollbackException: Transaction silently rolled back because it has been marked as rollback-only
```

Provoquée par la méthode `org.springframework.transaction.interceptor.TransactionAspectSupport#commitTransactionAfterReturning` dans laquelle on peut ajouter un point d'arrêt pour voir quelle méthode a créé la transaction.

Pour détecter à quel moment la transaction est marquée `rollback-only` ajouter un point d'arrêt sur la méthode `org.hibernate.engine.transaction.internal.TransactionImpl#setRollbackOnly`. [source](https://stackoverflow.com/a/32585515/1655155)

[Guide](https://vcfvct.wordpress.com/2016/12/15/spring-nested-transactional-rollback-only/).

Une manière de corriger le problème est de créer un autre service/composant qui crée une nouvelle transaction isolée de la 1ère avec le code :

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
```

On peut également créer une nouvelle transaction programmatiquement :

```java
val transactionTemplate = new TransactionTemplate(platformTransactionManager);
transactionTemplate.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRES_NEW);
transactionTemplate.executeWithoutResult(status -> {
    try {
        // Code qui nécessite une nouvelle transaction
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
});
```

[Source](https://stackoverflow.com/a/3037041/1655155)

[Doc Spring](https://docs.spring.io/spring-framework/docs/3.0.x/spring-framework-reference/html/transaction.html#transaction-programmatic)

# Logs

```properties
# Pour logger les requêtes SQL
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE
```

[Source](https://www.baeldung.com/sql-logging-spring-boot#2-via-loggers)

- Créateur de la requête SQL : hibernate-core-6.5.3.Final-sources.jar!/org/hibernate/query/sqm/internal/ConcreteSqmSelectQueryPlan.java:130
- Logs `Hibernate: ` : `hibernate-core-6.5.3.Final-sources.jar!/org/hibernate/engine/jdbc/internal/StatementPreparerImpl.java:174 : jdbcServices.getSqlStatementLogger().logStatement( sql );`

# Mapping avec enum

Pour mapper un enum côté Java avec un VARCHAR côté BDD.

## Solution 1

Si le nom de l'enum correspond exactement à la valeur en BDD :

```java
@Enumerated(EnumType.STRING)
private MonEnum monChamp;
```

## Solution 2

Si on veut séparer nom de l'enum et valeur en BDD :

1. Faire un enum avec une valeur String
2. Ajouter un convertisseur

```java
@Converter(autoApply = true)
public class MonEnumConverter implements AttributeConverter<MonEnum, String> {
    // ...
}
```

Attention, pour un champ annotée `@Id` ou `@Version` il faut indiquer explicitement le *Converter* à utiliser avec :

```java
@Id
@Convert(converter = MonEnumConverter.class)
private MonEnum id;
```

# Verrou

Pour empêcher des lectures et écritures d'une valeur en parallèle.

Côté service, on démarrer une nouvelle transaction, pour que chaque thread voie un état à jour de la BDD :

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public long nextValueFor(long id) {
    val entity = repo.requireById(id);
    val value = entity.nextValue();
    repo.save(entity);
    return value;
}
```

Côté CrudRepository (interface) :

```java
@Lock(LockModeType.PESSIMISTIC_WRITE) // Correspond à une requête SQL du type `SELECT ... FOR UPDATE` : prend un verrou jusqu'à la fin de la transaction
Optional<Entity> findById(long id);

/// Rien à voir avec le lock : on veut juste s'assurer que l'entité existe
@Nonnull
default Entity requireById(long id) {
    return findById(id).orElseThrow();
}
```

**Attention** : poser un `@Lock` sur une méthode non-abstraite n'a aucun effet !

# Voir aussi

- [SimpleJpaRepositorySpy](../../blob/master/Java/Spring/JPA/SimpleJpaRepositorySpy.java) : pour capturer les requêtes HQL