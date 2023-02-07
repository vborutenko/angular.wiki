_ViewContainerRef is - A DOM element (container) where I can put your newly component as a sibling to this element.

```
import { Component, OnInit, ViewChild, ViewContainerRef } from '@angular/core';

@Component({
  selector: 'vcr',
  template: `
    <div #container>
      <span>Hello from first div of component</span>
    </div>

    <div>
      <span>Hello from the second div of the component</span>
    </div>
    <button (click)="onAddToHostClick()">Add to host</button>
    <button (click)="onAddToContainerClick()">Add to container</button>
    <ng-template #tpl>
      <h1>Some template to insert</h1>
    </ng-template>
  `,
})
export class VcrComponent implements OnInit {
  @ViewChild('container',  { read: ViewContainerRef }) container: any;
  @ViewChild('tpl') tpl : any;

  constructor(
    private vcr: ViewContainerRef
  ) {
  }

  ngOnInit(): void {
  }

  onAddToHostClick() {
    this.vcr.createEmbeddedView(this.tpl)
  }

  onAddToContainerClick() {
    this.container.createEmbeddedView(this.tpl)
  }
}


```