# Import

```typescript
import * as object from 'object.json'; // Importe le JSON mais ajoute également une propriété "default" avec tout le JSON répété
import      object from 'object.json'; // Importe le JSON sans la propriété "default", mais nécessite "allowSyntheticDefaultImports" ou TypeScript@2.7
```

# Type Guard

```typescript
export function isEditable(filter: Filter): filter is Editable {
    return 'edit' in filter;
}
```

# Voir aussi

- [Sonar](Sonar)
