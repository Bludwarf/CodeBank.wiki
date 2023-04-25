# formControl

Composant personnalisé avec gestion du formControl simple : https://medium.com/angular-in-depth/dont-reinvent-the-wheel-when-implementing-controlvalueaccessor-a0ed4ad0fafd

Exemple :

```html
<app-slide-toggle formControlName="automatic">Automatique ?</app-slide-toggle>
```

```html
<mat-slide-toggle [formControl]="formControl">
  <ng-content></ng-content>
</mat-slide-toggle>
<div id="label">{{valueI18nKey|translate}}</div>
```

```typescript
import {Component, forwardRef, Input, ViewChild} from '@angular/core';
import {ControlContainer, ControlValueAccessor, FormControl, FormControlDirective, NG_VALUE_ACCESSOR} from '@angular/forms';

@Component({
  selector: 'app-slide-toggle',
  templateUrl: './slide-toggle.component.html',
  styleUrls: ['./slide-toggle.component.scss'],
  providers: [
    {
      provide: NG_VALUE_ACCESSOR,
      useExisting: forwardRef(() => SlideToggleComponent),
      multi: true
    }
  ]
})
export class SlideToggleComponent implements ControlValueAccessor {

  @Input()
  formControlName: string;

  @Input()
  i18nKey = 'slideToggle';

  /**
   * @see MatSlideToggle.labelPosition
   */
  @Input()
  labelPosition: 'before' | 'after' = 'before';

  @ViewChild(FormControlDirective)
  formControlDirective: FormControlDirective;

  constructor(
    private controlContainer: ControlContainer,
  ) {
  }

  get formControl(): FormControl {
    return this.controlContainer.control.get(this.formControlName) as FormControl;
  }

  get valueI18nKey(): string {
    return this.i18nKey + '.' + !!this.formControl.value;
  }
  registerOnChange(fn: any): void {
    this.formControlDirective.valueAccessor.registerOnChange(fn);
  }

  registerOnTouched(fn: any): void {
    this.formControlDirective.valueAccessor.registerOnTouched(fn);
  }

  writeValue(obj: any): void {
    this.formControlDirective.valueAccessor.writeValue(obj);
  }
}

```

Source : https://medium.com/angular-in-depth/dont-reinvent-the-wheel-when-implementing-controlvalueaccessor-a0ed4ad0fafd
