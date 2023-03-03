# Logs debug

Pour debug les échanges HTTP :

```properties
logging.level.reactor.netty.http.client=debug
logging.level.org.apache.http=DEBUG
```

<script src="https://gist.github.com/Bludwarf/5bd0acd470f426363d4006e62adc72c8.js"></script>

RAF :
- [ ] on a que l'URL de mémoire, ajouter un exemple 
- [ ] l'une des deux propriétés n'a aucun effet, la supprimer dans ce cas
- [ ] sensible à la casse ?