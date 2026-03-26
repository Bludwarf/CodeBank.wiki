# Certificats

## Commandes diverses

Ajouter un certificat au keystore :

```bash
keytool -importcert -trustcacerts -file ~/monCertif.cer -alias monAlias -noprompt -keystore "/usr/lib/jvm/jre7/lib/security/cacerts" -storepass changeit
```

Vérifier la présence d'un certificat via son numéro de série (celui affiché dans Windows) (cf. [page SSL](https://github.com/Bludwarf/CodeBank/wiki/SSL#v%C3%A9rification) pour le numéro de série OpenSSL) :

```
#                                                             ←——— Chemin du magasin ——→             ←————— Numéro de série recherché ——————→
keytool -list -v -trustcacerts -storepass changeit -keystore ".\jre\lib\security\cacerts" | grep -i "541b5ea867269664c5016033fa5ffa05a6b07dce"
```

Lister les certificats :

```bash
keytool -list -trustcacerts -keystore "/usr/lib/jvm/jre7/lib/security/cacerts" -storepass changeit
```

Exporter un certificat :

```bash
keytool -export -alias monAlias -keystore "/usr/lib/jvm/jre7/lib/security/cacerts" -rfc -file ~/monCertif.cer
```

Supprimer un certificat du keystore :

```bash
keytool -delete -noprompt -alias monAlias -keystore "/usr/lib/jvm/jre7/lib/security/cacerts" -storepass changeit
```


## Ajout de certificats

Pour ajouter un certificat dans un trust store déporté : https://gist.github.com/Bludwarf/17c99471011a11af9e6831ddc4b46cc4

## Utiliser un trust store déporté

Lancer le programme Java avec les paramètres JVM suivants :

```shell
-Djavax.net.ssl.trustStore=C:\Java\truststore.jks
-Djavax.net.ssl.trustStorePassword=changeit
```

**Attention** : il semblerait que le fait de préciser un trustStore spécifique remplace l'utilisation du keyStore de la JRE... Et ce, même si le fichier est introuvable ! De plus, il faut faire attention si le répertoire home de l'utilisateur qui lance un `service unit` (systemctl) n'existe pas. Cela peut perturber le chargement du keystore.

# Dates

- [Conversion LocalDateTime et Date](https://www.baeldung.com/java-date-to-localdate-and-localdatetime)