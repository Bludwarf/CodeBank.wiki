# SEARCH_PATH

Attention à ne pas mettre de quotes dans la valeur du `SEARCH_PATH`.

```sql
ALTER ROLE "mon-utilisateur" set SEARCH_PATH = "$user", "mon-schema", public;
```
