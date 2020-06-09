FluentQuery currently supports querying over the following types of containers:

* Anything with a TEnumerator&lt;T>, such as TList&lt;T>, TObjectList&lt;T>, etc 
* [Strings](string-query-operations) in a TStrings, such as TStringList, etc
* [Chars](char-query-operations) in a String
* [Pointers](pointer-query-operations) in a TList
* [Integers](integer-query-operations) in a generic container, such as a TList<Integer>, etc
* [Integers](integer-query-operations) in a [Range](integer-range)
* Components on a Form
* Records in a TDataset
* Files in a Directory (or sub-directories)
* JSON

Additional containers are being added as required, but this should cover a lot of common cases.