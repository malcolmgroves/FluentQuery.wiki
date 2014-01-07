In addition to the [Common Query operations](common-query-operations), FluentQuery supports operations specific to the type being queried.

For querying Pointers (say, in a TList, or a TList&lt;Pointer>, the additional operations are:

Operation | [Bound](bound-vs-unbound-queries) | [Unbound](bound-vs-unbound-queries) | [Terminating](terminating-operations) | Description 
:-------- | :---- | :------ | :---------- | :----------  
IsAssigned| Yes   | Yes     |             | Enumerates non-nil items. 
