# ControlValueAccessor

Composant personnalisé avec gestion du formControl simple : https://medium.com/angular-in-depth/dont-reinvent-the-wheel-when-implementing-controlvalueaccessor-a0ed4ad0fafd

Résultat final :

```html
<app-slide-toggle formControlName="automatic">Automatique ?</app-slide-toggle>
```

Exemple : https://github.com/Bludwarf/CodeBank/tree/master/Angular/ControlValueAccessor

# Détection de changements

Détection à l'intérieur d'une propriété (comme un *array* ou un *object*) avec `KeyValueDiffers` : https://stackoverflow.com/a/46330816/1655155.

Ensuite pour rafraichir les *MatTableDataSource*, on peut utiliser cette technique : https://stackoverflow.com/a/49224747/1655155.

Exemple : https://gist.github.com/Bludwarf/1334767e0124f78141f42dfa60e530c8.

Alternative : utiliser uniquement des objets non mutables (comme un [ReadonlyArray](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#a-new-syntax-for-readonlyarray)), pour forcer la création d'une nouvelle instance.

ControlValueAccessor : si on veut détecter une modification sur un control, il ne faut pas affecter directement la valeur du control mais faire appel à la méthode setValue. Exemple :

```typescript
const control = this.formGroup.controls.myControl;
control.setValue(newValue);
control.markAsDirty(); // Pour marquer le formulaire comme modifié par l'utilisateur
```

# Pagination

Récupérer tous les éléments de toutes les pages d'une API : [PageResultUtils](https://github.com/sigrennesmetropole/rudi_portal/blob/main/rudi-application/rudi-application-front-office/angular-project/src/app/shared/utils/page-result-utils.ts)

# Attribut booléen

On peut utiliser un attribut booléen sous cette forme dans le template :

```html
<app-component monAttribut></app-component>
```

Ce qui est équivalent à :

```html
<app-component [monAttribut]="true"></app-component>
```

Dans ce cas, l'attribut a pour valeur la chaîne vide. Cela se traduit comme suit dans le composant :

```ts
    private monAttributBoolean = false;

    @Input() set monAttribut(value: boolean|string) {
        this.monAttributBoolean = value === '' || !!value;
    }

    get monAttribut(): boolean {
        return this.monAttribut;
    }
```

# ExpressionChangedAfterItHasBeenCheckedError

[Article détaillé](https://angularindepth.com/posts/1001/everything-you-need-to-know-about-the-expressionchangedafterithasbeencheckederror-error)

## @ViewChildren

Exemple de code :

```typescript
export class ParentComponent {
    @ViewChildren(ChildComponent)
    children: QueryList<ChildComponent>;
}
```

```html
<app-other-component [otherProperty]="children.length" />
```

L'erreur apparaît parce que la valeur de `otherProperty` change, puisque'au 1er cycle `children` n'est pas encore initialisé, alors qu'au 2e cycle, elle l'est.

### Solution avec `ngAfterViewInit`

Quand un composant parent se base sur ses enfants pour calculer ses propriétés, on peut empêcher l'erreur en déclenchant manuellement la détection de changements, juste après l'initialisation des enfants annotés @ViewChildren.

Exemple :

```typescript
export class ParentComponent implements AfterViewInit {

    @ViewChildren(ChildComponent)
    children: QueryList<ChildComponent>;

    ngAfterViewInit(): void {
        this.changeDetectorRef.detectChanges();
    }

}
```

C'est une des solutions possibles détaillées dans l'article, mais indiquée comme problématique (cf. avant dernière section de l'article).

### Solution avec `OnPush`

[Source](https://stackoverflow.com/questions/56658477/expressionchangedafterithasbeencheckederror-with-viewchildren)
[Doc](https://angular.fr/lifecycle/onpush.html)

```typescript
@Component({
    changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ParentComponent implements AfterContentChecked {

    @ViewChildren(ChildComponent)
    children: QueryList<ChildComponent>;

    ngAfterContentChecked(): void {
        this.changeDetectorRef.markForCheck();
    }

}
```

Solution acceptable ? Ça paraît bizarre de faire un `markForCheck` dans un `ngAfterContentChecked`...

### Solution avec `OnPush` sans `markForCheck`

Si le composant le permet, on peut uniquement changer le mode de détection de changement, sans le déclencher manuellement.

```typescript
@Component({
    changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ParentComponent {

    @ViewChildren(ChildComponent)
    children: QueryList<ChildComponent>;

}
```

# QueryList

Par défaut, QueryList ne gère que les composants concrets. Si on souhaite utiliser une interface ou une classe abstraite, il faut ajouter l'annotation suivante dans chaque composant concret :

```typescript
@Component({
    // ...
    // Indique à Angular que ce composant doit apparaître dans une QueryList<AbstractComponent>
    providers: [{provide: AbstractComponent, useExisting: forwardRef(() => ConcreteComponent)}],
})
export class ConcreteComponent extends AbstractComponent
```

# Karma

Ajouter la config Karma pour `ng test` : 

```json
{
  "projects": {
    "<mon-projet>": {
      "architect": {
        "test": {
          "options": {
            "karmaConfig": "./karma.conf.js"
          }
        }
      }
    }
  }
}
```

[Source](https://stackoverflow.com/a/70424343/1655155)

# Jasmine

Lancer certains tests : 

```bash
ng test --include='**/notes.spec.ts'
```

# setTimeout en boucle

Lancer un évènement setTimeout dans un composant déclenche une détection de changement Angular, qui peut conduire à un boucle sans fin. Dans ce cas utiliser plutôt : 

```typescript
this.ngZone.runOutsideAngular(() => {
  // code...
})
```

- [ ] Différence entre `runOutsideAngular` et `run` ?