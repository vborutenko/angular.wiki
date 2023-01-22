if multiple form values are emitted by the valueChanges observable in quick succession and the save operation takes some time to complete:

* should we wait for one save request to complete before doing another save? - **CONCATMAP** - sequential saves
* should we do multiple saves in parallel? - **MERGEMAP** - parallel saves
* should we cancel an ongoing save and start a new one? **SWITCHMAP**
* should we ignore new save attempts while one is already ongoing? **ExhaustMap**