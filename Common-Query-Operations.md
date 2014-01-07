FluentQuery currently supports the following operations across all collection types:

Operation | Bound | Unbound | Description 
:-------- | :---- | :------ | :---------- 
First     |       |         | Enumerate the first item, ignoring the remainder. 
Skip      |       |         |  Skip will bypass the specified number of items from the start of the enumeration, after which it will enumerate the remaining items as normal.
SkipWhile |       |         |  SkipWhile will bypass items at the start of the enumeration while the supplied Predicate evaluates True. Once the Predicate evaluates false, all remaining items will be enumerated as normal.
Take      |       |         |  Take will enumerate up to the specified number of items, then ignore the remainder.
TakeWhile |       |         |  TakeWhile will continue enumerating items while the supplied Predicate evaluates True, after which it will ignore the remaining items.
Where     |       |         |  Filter the items enumerated to only those that evaluate true when passed into the supplied Predicate 
 
Depending on the type being queried, FluentQuery supports additional query operations. For more details, check out the [Type-specific Operations](type-specific-operations) page
