# Liste des sites

```shell
apachectl -S
```

# Liste des modules

```shell
apachectl -M
```

# Redirection

Redirection d'une URL front vers un serveur back :

```apacheconf
<VirtualHost *:80>
    ServerName front.local

    <Location /api/>
        ProxyPass http://localhost/ # "/api/" devient "/" donc les URL front /api/x/y sont traduites en /x/y vers le back
        ProxyPassReverse http://localhost/
        ProxyPreserveHost On # Pour éviter que le proxy n'écrase le header Host
        RequestHeader set Host "back.local" # Correspond au ServerName dans la conf Apache du back, pour qu'Apache retrouve le bon serveur virtuel
    </Location>
</VirtualHost>
```