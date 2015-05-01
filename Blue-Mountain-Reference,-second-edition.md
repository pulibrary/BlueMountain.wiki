# Blue Mountain Identifiers, URIs, and Naming Conventions
Blue Mountain is a _database_ of magazines: that is, it is a system that links information together. In order to link information about specific objects -- magazine titles, issues, and so on -- Blue Mountain must assign a _unique identifier_ to each one. (This is a well-known feature of information science.) Doing so allows us -- programs and people -- to refer to these things unambiguously.

Blue Mountain adopts the [Universal Resource Name](http://en.wikipedia.org/wiki/Uniform_Resource_Name) conventions to compose unique identifiers for _titles_ and _issues_, as well as for the metadata records (METS and MODS) used to encode information about them.

Blue Mountain assigns a URI to each magazine, magazine issue, METS record, and MODS record it maintains. We have developed a convention for composing these URIs. Formally, the convention can be expressed like this:

```bnf
  <BMTNPREFIX>   ::=   "urn:PUL:bluemountain"
  <BMTNID>       ::=   "bmtn" <a-z><a-z><a-z>
  <DATESTRING>   ::=   CCYY-MM-DD | CCYY-MM | CCYY
  <ISSUEINDEX>   ::=   <0-9><0-9>
  <ISSUANCE>     ::=   <DATESTRING> "_" <ISSUEINDEX>
  <ISSUEID>       ::=   <BMTNID> "_" <ISSUANCE>

  <TITLEURI>     ::=   <BMTNPREFIX> ":" <BMTNID>
  <ISSUEURI>     ::=   <BMTNPREFIX> ":" <ISSUEID>
   
  <TITLEMETSURI> ::=   <BMTNPREFIX> ":td:" <BMTNID>
  <ISSUEMETSURI> ::=   <BMTNPREFIX> ":td:" <ISSUEID>

  <TITLEMODSURI> ::=   <BMTNPREFIX> ":dmd:" <BMTNID>
  <ISSUEMODSURI> ::=   <BMTNPREFIX> ":dmd:" <ISSUEID>
```

Let's take a more discursive look at this syntax.

## Blue Mountain Prefix
The _Blue Mountain Prefix_ is a fixed string that follows the functional requirements specified in [RFC 1737](http://tools.ietf.org/html/rfc1737)