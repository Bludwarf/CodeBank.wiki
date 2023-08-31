# Redirection

Redirection d'une URL front vers un serveur back :

```xml
<VirtualHost *:80>
    ServerName front.local

    <Location /api/>
        ProxyPass http://localhost/ # Les URL front /api/x/y seront traduites en /x/y vers le back
        ProxyPassReverse http://localhost/
        ProxyPreserveHost On # Pour éviter que ProxyPass écrase le header Host
        RequestHeader set Host "back.local" # Correspond au ServerName dans la conf Apache du back
    </Location>
</VirtualHost>
```