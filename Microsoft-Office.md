# Word

## Mappage XML

### Créer

Créer un fichier XML avec un namespace

```xml
<MesProperties xmlns="MesProperties">
    <MaPropriete>Valeur de ma propriété</MaPropriete>
</MesProperties>
```

Dans Word :

- Onglet Développeur
- Volet Mappage XML
- (Ajouter une nouvelle partie)
- Importer le fichier XML

### Modifier

- Ouvrir Visual Studio
- Ajouter l'outil "XML Package Editor Power Tool"
- Glisser le fichier Word docx dans Visual Studio (vide)
- Ouvrir le 1er fichier : customXml/item1.xml

### Utiliser

- Ajouter un contrôle, par exemple "Contrôle du contenu de texte brut"
- Clic droit sur l'élément XML dans le Volet Mappage XML
- Choisir : Mapper vers le contrôle de contenu sélectionné
