# Configuration par défaut

```bash
git config user.name "Mathieu LAVIGNE"
git config user.email mathieu.lavigne@ma-boite.com
# TODO auto squash
# TODO auto CRLF
```

# Sous modules

Initialisation :

```bash
git submodule add --branch master --name mon-sous-module git@mon.gitlab.fr:mon-groupe/mon-sous-module.git dossier-pour-mon-sous-module
```

## Configuration avec GitLab

Pour se mettre à jour automatiquement sur la pointe de la branche référencée :

```yml
    # Configuration des sous-modules git. Chaque sous-module doit respecter les critères suivants :
    #   1. Être déclaré avec une URL relative dans le fichier ".gitmodules"
    #   2. Autoriser le jeton de job CI du projet parent (cf. /-/settings/ci_cd puis "Accès au Jeton" dans GitLab)
    GIT_SUBMODULE_STRATEGY: recursive # fetch des sous-modules git
    GIT_SUBMODULE_FORCE_HTTPS: "true" # Pour éviter des erreurs avec le git clone en SSH
    GIT_SUBMODULE_UPDATE_FLAGS: --remote # update des sous-modules git
```