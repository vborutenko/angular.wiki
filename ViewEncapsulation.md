**ViewEncapsulation.Emulated** 

- global styles apply to component 
- the styles that are defined in the @component's stylesheet are applied to this component only
- if need the styles to be aplied to child component or dynamic element , we need to add - ```:host ::ng-deep```


**ViewEncapsulation.ShadowDom**

- global styles are not applied to component 

- the styles that are defined in the @component's stylesheet are applied to this component only

