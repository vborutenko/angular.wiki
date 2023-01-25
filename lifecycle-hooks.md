* ngAfterViewInit

Can get access to ViewChild. In init hoook , it is undefined. 
- static - false  - in ngAfterViewInit
- static - true - in inInit. But cannot be any <app-child *ngIf="shouldShow"></app-child>

