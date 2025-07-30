# Jinja

Tuto : https://jinja.palletsprojects.com/en/3.0.x/templates/

## Conditions

```jinja2
{% if VAR is defined %}Si variable définie{% endif %}
{% if VAR is defined and VAR %}Si variable définie et true{% endif %}
```

## Ajout conditionnel de bloc

Pour ajouter des blocs séparés par une seule ligne (même si on les enchaîne) :

- [ ] TODO : ajoute systématiquement une nouvelle ligne pour chaque bloc conditionnel => faut-il ajouter une ligne vide dans les templates ?
  - Même en remplaçant `+%}` par `%}` et en ajoutant deux lignes vides en fin de template

```jinja2
    Bloc avant.

{% if COND1 %}{%+ include 'template1.j2' +%}{% endif +%}
{% if COND2 %}{%+ include 'template2.j2' +%}{% endif +%}

    Bloc après.
```

Exemple de template :

```jinja2
(avec ou sans ligne vide au début)
    Contenu indenté.
(avec ou sans ligne vide à la fin)
```

# Variables

## Nommage

Éviter d'utiliser des objets YAML pour les variables, car en cas de surcharge d'une seule propriété d'un objet, toutes les autres propriétés sont vidées.

Les variables de groupe s'appliquent pour tous les groupes dont fait partie la machine. Si on souhaite appliquer un seul groupe, il faut affecter un faux nom de machine dans le fichier hosts.ini :

```ini
[nom-du-groupe-1]
nom-de-machine-nom-bidon-1 ansible_host=nom-de-machine

[nom-du-groupe-2]
nom-de-machine-nom-bidon-2 ansible_host=nom-de-machine
```

## Initialisation

Depuis une variable d'environnement, avec valeur par défaut :

```yaml
VARIABLE_AVEC_VALEUR_PAR_DEFAUT: "{{ lookup('ansible.builtin.env', 'VARIABLE_D_ENVIRONNEMENT', default=VARIABLE_CONTENANT_LA_VALEUR_PAR_DEFAUT) }}"
```

Idem avec la valeur par défaut préfixée :

```yaml
VARIABLE_AVEC_VALEUR_PAR_DEFAUT: "{{ lookup('ansible.builtin.env', 'VARIABLE_D_ENVIRONNEMENT', default='PREFIXE_VALEUR_PAR_DEFAUT'+VARIABLE_CONTENANT_LA_VALEUR_PAR_DEFAUT) }}"
```

## Booléens

Affecter la valeur `true` ou `false` à une variable, suffit à la rendre booléenne. Le pipe `bool` n'est pas nécessaire.

## vars VS defaults

Si un rôle est réutilisé plusieurs fois, ses defaults sont écrasées si on l'appelle au moins une fois avec des vars. Dans ce cas, il faut l'appeler partout avec des vars.

Exemple :

```bash
├── apache
│   ├── meta
│   │       main.yml avec allow_duplicates: true
│   ├── defaults
│   │       main.yml avec x=0
├───app1
│   ├── meta
│   │       main.yml : dependencies[].role: apache sans vars
├───app2
│   ├── meta
│   │       main.yml : dependencies[].role: apache avec vars.x=2
```

Créera deux version des tâches apache mais avec x=2 dans les deux versions.

Pour avoir respectivement x=1 et x=2 : 

```bash
├── app1
│   ├── meta
│   │       main.yml : dependencies[].role: apache avec vars.x=1
```

# Loop

Exécuter des tâches à partir d'une liste d'éléments :

```yaml
- name: Nom du block (block) # invisible dans les logs Ansible (optionnel)
  block:
    - name: Nom du block # visible dans les logs Ansible
      loop:
        - task1
        - task2
      vars:
        task:
          name: "{{item}}" # Permet d'utiliser {{task.name}} plutôt que {{item}} dans other_tasks.yml
      include_tasks: other_tasks.yml
```

# Modules

Lister les modules disponibles :

```sh
ansible-doc -l
```

# DEBUG

En ligne : http://jinja.quantprogramming.com/

Dans un playbook :

```yaml
    - name: DEBUG
      debug:
        msg: une_variable = {{ une_variable }}
      when: une_variable is defined
    - debug: var=inventory_hostname
    - debug: var=ansible_host
    - debug: var=hostvars
```

Avec certaines variables :

```yaml
    - debug:
        var: listed_variables
        verbosity: 1 # Exécuté uniquement si on lance le playbook Ansible avec "-v"
      vars:
        listed_variables:
          MA_VARIABLE: "{{MA_VARIABLE}}"
```

# Activer un site Apache

```yaml
  tasks:
    - name: Activation du site Apache
      shell: a2ensite {{APACHE_CONF}}
      register: a2ensite_result
      # Valeurs possibles renvoyées dans a2ensite_result.stdout :
      # - Site [***] already enabled
      # - Enabling site [***].\\nTo activate the new configuration, you need to run:\\n  systemctl reload apache2
      changed_when: "'reload' in a2ensite_result.stdout"
      notify: Rechargement Apache

  handlers:
    - name: Rechargement Apache
      service:
        name: apache2
        state: reloaded
```

# Exemples

```yaml
- name: Dézipper avec les bonnes permissions sur les dossiers
  unarchive:
    src: /tmp/zip-distant.zip
    remote_src: true # Le ZIP se trouve sur l'hôte
    dest: /opt/zip-distant/
    mode: u=rwX,g=rX,o=rX
```

```yaml
- name: Import de tâches sous condition et avec passage de variables
  when: VARIABLE_BOOLEENNE
  import_tasks:
    file: tasks/autres-taches.yml
  vars:
    VARIABLE_A_PASSER: valeur
```

# Attendre la disponibilité d'une URL

```yaml

- name: Attente de la disponibilité de l'URL localhost:9200
  uri:
    url: 'http://localhost:9200/'
    user: monUser
    password: "{{MON_MOT_DE_PASSE}}"
    return_content: yes
    validate_certs: no
    status_code:
      - 200
  until: uri_output.status == 200
  retries: 30 # On attend 30 * 10 secondes soit 5 minutes
  delay: 10 # secondes
  register: uri_output
  when: not ansible_check_mode # Cette tâche ne fonctionne pas en mode check
```

# Chemins

Ansible se comporte plutôt mal si on utilise des chemins relatifs qui sortent du dossier courant. Le plus simple est d'utiliser des chemins relatifs aux dossiers attendues (comme `files` ou `templates`). Même si on réutilise le rôle dans un rôle, dans un rôle, le chemin sera bien résolu.

# Voir aussi

- [Les mots-clés pour un Playbook](https://docs.ansible.com/ansible/latest/reference_appendices/playbooks_keywords.html)
- Outils visuels pour comparer les résultats du mode diff:
  - https://megatops.github.io/PatchViewer/
  - https://diffy.org/
  - Outil intéressant pour préparer le diff avant visualisation (suppression des espaces) : combinediff (à tester)

## Plugins

- [assert](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/assert_module.html) : assertions
- [copy](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html) : copie de fichiers
- [import_tasks](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/import_tasks_module.html) : import de tâches
- [replace](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/replace_module.html) : remplacement dans un fichier (sed)
- [shell](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/sh_shell.html) : commandes shell
- [unarchive](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/unarchive_module.html) : décompression d'archive ZIP