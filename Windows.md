# Path

Pour actualiser le PATH. Il faut fermer l'invite commande et fermer aussi la fenêtre Explorer dans laquelle on a ouvert l'invite.

# Registre

## En ligne de commande

Consultation

    reg.exe query "HKLM\Software\etc"

Export (exemple pour sauvegarder les assoc fichiers)

    reg.exe export "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts" "D:\Presets\Windows\FileExts.reg"
    
## Nettoyer le menu contextuel (clic-droit)

    HKEY_CLASSES_ROOT\Directory\background\shellex\ContextMenuHandlers
    
    
# Services

Création :

    sc.exe create <new_service_name> binPath= "<path_to_the_service_executable>"
    
Mais pour mysql :

    mysqladmin -u root shutdown
    mysqld --install

# Clavier avec majuscules accentuées

https://www.01net.com/telecharger/utilitaire/accessibilite/clavier-francais-avec-lettres-accentuees-en-majuscule.html

# Certificats CA

Pour en ajouter un :

- Exécuter `certlm.msc`
- Déplier le magasin *Autorités de certification racines de confiance* > *Certificats*
- Clic droit > *Toutes les tâches* > *Importer...*

# Agent SSH

Activer le service *OpenSSH Authentication Agent*.

# Désinstaller en tant qu'autre utilisateur

## Si appli installé depuis le Windows Store

Démarrer PowerShell en tant qu'autre utilisateur, puis rechercher le programme à désinstaller (exemple : "Edge") avec la commande :

```powershell
Get-AppxPackage *Edge*
```

Noter le `PackageFullName`. Désinstaller avec la commande :

```powershell
Remove-AppxPackage -Package "Microsoft.MicrosoftEdge.Stable_127.0.2651.105_neutral__8wekyb3d8bbwe" -AllUsers
```

# Voir aussi

- [IIS](IIS)