# Ajout de certificats

Pour ajouter un certificat dans un trustStore : https://gist.github.com/Bludwarf/17c99471011a11af9e6831ddc4b46cc4

# Utiliser un trust store déporté

Lancer le programme Java est les paramètres JVM suivants :

```shell
-Djavax.net.ssl.trustStore=C:\Java\trustStore.jks
-Djavax.net.ssl.trustStorePassword=changeit
```
