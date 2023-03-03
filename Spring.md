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

