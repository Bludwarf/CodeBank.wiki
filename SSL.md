# Signature de certificat

[post](https://stackoverflow.com/a/21340898/1655155)

# Tester une connexion SSL

Pour afficher le certificat serveur :

```bash
openssl s_client -showcerts -connect server.com:443
```

Pour tester son certificat et sa clé privée clients : 

```bash
openssl s_client -connect server.com:443 \
    -cert client.crt \
    -key client.key \
    -CAfile backend-ca.crt
```

# Vérification

Vérifier un certificat  :

```bash
openssl verify cert.pem
```

Afficher les détails d'un certificat :

```bash
openssl x509 -in cert.pem -noout -text
```

# Voir aussi

- [Crypto](Crypto)