# Loop

Exécuter des tâches à partir d'une liste d'éléments :

```yaml
- name: Nom du block (block) # invisible dans les logs Ansible
  block:
    - name: Nom du block # visible dans les logs Ansible
      loop_control:
        loop_var: item
      with_items:
        - task1
        - task2
      vars:
        task:
          name: "{{item}}" # task.name est un exemple, mais item doit correspondre à loop_var
      include_tasks: other_tasks.yml
```

# Modules

Lister les modules disponibles :

```sh
ansible-doc -l
```
