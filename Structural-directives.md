Structural directives are directives which change the DOM layout by adding and removing DOM elements.




```
import {
  Directive,
  Input,
  OnInit,
  TemplateRef,
  ViewContainerRef,
} from '@angular/core';

@Directive({
  selector: '[csdIf]',
})
export class IfDirective implements OnInit {
  @Input() csdIf: boolean = false;

  constructor(
    private templateRef: TemplateRef<unknown>,  //template (content inside template)
    private vcr: ViewContainerRef // ref to view container
  ) {}

  ngOnInit(): void {
    if (this.csdIf) {
      this.vcr.createEmbeddedView(this.templateRef); // add as a sibling
    } else {
      this.vcr.clear();
    }
  }
}

<h2 *csdIf="true">My visible conditional header</h2> ==>

<ng-template [csdIf]="true">
  <h2 >My visible conditional header</h2>
</ng-template>

```
