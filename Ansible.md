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
