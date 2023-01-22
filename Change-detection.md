1. With ONPUSH strategy, Angular will only update the component if one or more of these conditions happens:

 * The input reference changed
 * An event from the component or one of its children.
 * Async pipe linked to the template emits a new value.
 * Manually triggered the change detection

2. with OnPush strategy, the change detector is only triggered if the data passed on @Input() **has a new reference**
3. Be mindful that the following actions do not trigger the change detection with OnPush change detection strategy:

* setTimeout
* setInterval
* Promises
* Any RxJS observable subscription