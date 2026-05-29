# Configuration par défaut

```bash
git config --global user.name Bludwarf
git config --global user.email bludwarf@gmail.com
git config --global rebase.autosquash true
git config --global pull.rebase true
git config --global core.autocrlf true
git config --system core.longpaths true
```

Modifs pour du pro :

```bash
git config --global user.name "Mathieu LAVIGNE"
git config --global user.email mathieu.lavigne@ma-boite.com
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

## Débloquer un commit

Si le parent reste bloqué sur un commit du sous-module :

1. Côté sous-module : Commiter une modif bidon sur le sous-module
2. Côté parent : Mettre à jour le parent avec `git submodule update --remote`
3. Côté parent : Commiter le commit du sous-module référencé par le parent

Si toujours bloqué : 

1. Changer le mode de checkout du projet de `fetch` à `clone` dans `/-/settings/ci_cd#js-general-pipeline-settings`
2. Vider le cache des Runners (aucun effet apparemment)
3. Relancer le job
4. Comment revenir à l'état nominal ?

# Diff

Pour comparer les modifications de deux commits (et pas les états comme le fait `git diff`) : 

```bash
diff <(git log -p -1 old_commits) <(git log -p -1 new_commits)
```
[Source](https://stackoverflow.com/a/17793943/1655155)
