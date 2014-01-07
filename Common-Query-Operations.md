FluentQuery currently supports the following operations across all collection types:

Operation | [Bound](wiki/bound-vs-unbound-queries) | [Unbound](wiki/bound-vs-unbound-queries) | Description 
:-------- | :---- | :------ | :---------- 
First     | Yes   | Yes     | Enumerate the first item, ignoring the remainder. 
Skip      | Yes   | Yes     |  Skip will bypass the specified number of items from the start of the enumeration, after which it will enumerate the remaining items as normal.
SkipWhile | Ye    | Yes     |  SkipWhile will bypass items at the start of the enumeration while the supplied Predicate evaluates True. Once the Predicate evaluates false, all remaining items will be enumerated as normal.
Take      | Yes   | Yes     |  Take will enumerate up to the specified number of items, then ignore the remainder.
TakeWhile | Yes   | Yes     |  TakeWhile will continue enumerating items while the supplied Predicate evaluates True, after which it will ignore the remaining items.
Where     | Yes   | Yes     |  Filter the items enumerated to only those that evaluate true when passed into the supplied Predicate 
 
Depending on the type being queried, FluentQuery supports additional query operations. For more details, check out the [Type-specific Operations](type-specific-operations) page
