# rules

## Héritage de règles de base

Règles de base :

```yml
.default_rules:
  rules:
    - if: $CI_COMMIT_REF_NAME == "develop"
    - if: $CI_COMMIT_REF_NAME == "release/beta"
```

Héritage :

```yml
  rules:
    - !reference [.default_rules, rules]
```

**Attention** : Il faut bien écrire `default_rules` et pas `default-rules` qui ne fonctionne pas.

Voir l'alternative par composition plutôt que par héritage ci-dessous.

## Réutilisation de règles de base

Règles de base : 

```yml
.rules:
  - &rule_only_merge_request
    if: $CI_PIPELINE_SOURCE == "merge_request_event"
  - &rule_only_develop
    if: $CI_COMMIT_BRANCH == "develop"
  - &rule_only_releases
    if: $CI_COMMIT_BRANCH =~ /^release//i
  - &rule_only_tags
    if: $CI_COMMIT_TAG
  - &rule_except_tags
    if: $CI_COMMIT_TAG == null
```

Réutilisation :

```yml
workflow:
  rules:
    - *rule_only_merge_request
    - *rule_only_develop
    - *rule_only_releases
    - *rule_only_tags
```

## changes

```yml
  rules:
    - changes:
        - dossier/**/*
```

**Attention** : ne pas oublier `/**/*` si on souhaite inclure tous les sous-dossiers et leurs sous-dossiers et ainsi de suite.

# Pipelines

Quand on relance un job, les variables GitLab sont bien mises à jour.

# Couverture de test

TODO : reprendre la conf pour afficher la couverture de test dans les diffs d'une MR.

# Surcharge de jobs

Si on souhaite changer uniquement certains attributs d'un job déjà existant, il suffit de le redéfinir et de spécifier uniquement les attributs à modifier. Exemple :

```yml
# Job déjà existant
job:
  stage: ancien-stage
  dependencies: anciennes-dependances

# Surcharge du job
job:
  stage: nouveau-stage
```

On pourra vérifier la "Configuration complète" suivante dans "Éditeur de pipeline" GitLab :

```yml
job:
  stage: nouveau-stage
  dependencies: anciennes-dependances
```

Si on souhaite surcharger plusieurs jobs, on peut utiliser les ancres YAML :

```yml
# Surcharges des éléments
.elements-overrides: &elements-overrides
  stage: nouveau-stage

# Surcharge des jobs
job1: *elements-overrides
job2: *elements-overrides
```

# Voir aussi

- [Pipeline avec Jest](https://gist.github.com/rishitells/3c4536131819cff4eba2c8ab5bbb4570)