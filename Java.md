# Ajout de certificats

Pour ajouter un certificat dans un trust store déporté : https://gist.github.com/Bludwarf/17c99471011a11af9e6831ddc4b46cc4

# Utiliser un trust store déporté

Lancer le programme Java avec les paramètres JVM suivants :

```shell
-Djavax.net.ssl.trustStore=C:\Java\truststore.jks
-Djavax.net.ssl.trustStorePassword=changeit
```

**Attention** : il semblerait que le fait de préciser un trustStore spécifique remplace l'utilisation du keyStore de la JRE...

# Dates

- [Conversion LocalDateTime et Date](https://www.baeldung.com/java-date-to-localdate-and-localdatetime)