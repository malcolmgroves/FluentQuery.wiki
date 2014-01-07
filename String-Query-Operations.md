In addition to the [Common Query operations](common-query-operations), FluentQuery supports operations specific to the type being queried.

For querying strings (say, in a TStrings, or a TList&lt;Strings>, the additional operations are:

Operation | [Bound](bound-vs-unbound-queries) | [Unbound](bound-vs-unbound-queries) | [Terminating](terminating-operations) | Description 
:-------- | :---- | :------ | :---------- | :----------  
Matches   | Yes   | Yes     |             | Enumerates items that match the supplied string. 
Contains  | Yes   | Yes     |             | Enumerates items that contain the supplied string. 
StartsWith| Yes   | Yes     |             | Enumerates items that start with the supplied string. 
EndsWith  | Yes   | Yes     |             | Enumerates items that end with the supplied string. 
ToTStrings| Yes   |         | Yes         | Returns a TStrings object containing the Strings that match the query  
Predicate |       | Yes     | Yes         | Returns a [TPredicate&lt;String>](http://docwiki.embarcadero.com/Libraries/en/System.SysUtils.TPredicate) encapsulating the Unbound Query logic.  

Note, all String Query Operations can be either case-sensitive or case-insensitive, but are case-insensitive by default.