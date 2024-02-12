Doc : https://jinja.palletsprojects.com/en/3.0.x/templates/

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

# Loop

Exécuter des tâches à partir d'une liste d'éléments :

```yaml
- name: Nom du block (block) # invisible dans les logs Ansible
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