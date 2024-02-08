# Logs debug

Pour debug les échanges HTTP :

```properties
logging.level.reactor.netty.http.client=debug
logging.level.org.apache.http=DEBUG
```

https://gist.github.com/Bludwarf/5bd0acd470f426363d4006e62adc72c8

RAF :
- [ ] on a que l'URL de mémoire, ajouter un exemple 
- [ ] l'une des deux propriétés n'a aucun effet, la supprimer dans ce cas
- [ ] sensible à la casse ?

# Authent

Méthode qui ajoute l'authent quand on utilise un WebClient : org.springframework.security.oauth2.client.AuthorizedClientServiceReactiveOAuth2AuthorizedClientManager#createAuthorizationContext

# Transactions

![tx](https://docs.spring.io/spring-framework/reference/_images/tx.png)

[Source](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-decl-explained.html)

Pour afficher le statut de la transaction courante liée au @Transactional :

```java
TransactionAspectSupport.currentTransactionStatus()
```

# Jackson

## Dates

Spring définit un ObjectMapper par défaut qui se configure avec le fichier de propriétés mais aussi avec du code.

Exemples de propriétés :

```properties
spring.jackson.date-format=yyyy-MM-dd'T'HH:mm:ss.SSSXXX
# Déjà à false par défaut dans Spring
spring.jackson.serialization.write-dates-as-timestamps=false
```

Exemple de code :

```java
@Configuration
@RequiredArgsConstructor
public class JacksonConfig {

    @Bean
    public Jackson2ObjectMapperBuilderCustomizer jsonCustomizer() {
        return builder -> builder
                .timeZone(TimeZone.getTimeZone("UTC"))
                ;
    }
}
```
