In addition to the [Common Query operations](common-query-operations), FluentQuery supports operations specific to the type being queried.

For querying chars (say, in a String, or a TList&lt;char>, the additional operations are:

Operation | [Bound](bound-vs-unbound-queries) | [Unbound](bound-vs-unbound-queries) | [Terminating](terminating-operations) | Description 
:-------- | :---- | :------ | :---------- | :----------  
Matches         | Yes   | Yes     |             | Enumerates items that match the supplied Char. Can be either case-sensitive or insensive, but is insensitive by default.
IsControl       | Yes   | Yes     |             | Enumerates items that are Unicode control characters
IsDigit         | Yes   | Yes     |             | Enumerates items that are Unicode digits  
IsHighSurrogate | Yes   | Yes     |             | Enumerates items that are Unicode high surrogates
IsInArray       | Yes   | Yes     |             | Enumerates only items that are also found in a supplied Array of Char 
IsLetter        | Yes   | Yes     |             | Enumerates items that are Unicode letters 
IsLetterOrDigit | Yes   | Yes     |             | Enumerates items that are Unicode digits or letters 
IsLower         | Yes   | Yes     |             | Enumerates items that are lower case 
IsLowSurrogate  | Yes   | Yes     |             | Enumerates items that are Unicode low surrogates 
IsNumber        | Yes   | Yes     |             | Enumerates items that are Unicode numbers 
IsPunctuation   | Yes   | Yes     |             | Enumerates items that are Unicode punctuation characters 
IsSeparator     | Yes   | Yes     |             | Enumerates items that are Unicode separator characters 
IsSurrogate     | Yes   | Yes     |             | Enumerates items that are Unicode surrogates 
IsSymbol        | Yes   | Yes     |             | Enumerates items that are Unicode symbols 
IsUpper         | Yes   | Yes     |             | Enumerates items that are upper case 
IsWhitespace    | Yes   | Yes     |             | Enumerates items that are Unicode whitespace characters 
ToAString | Yes   |         | Yes         | Returns a String containing the Chars that match the query  
Predicate |       | Yes     | Yes         | Returns a [TPredicate&lt;Char>](http://docwiki.embarcadero.com/Libraries/en/System.SysUtils.TPredicate) encapsulating the Unbound Query logic.  
