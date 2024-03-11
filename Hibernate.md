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
