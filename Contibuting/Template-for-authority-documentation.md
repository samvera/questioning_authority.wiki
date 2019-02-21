## Connecting to _Authority Name_

### Overview

_REPLACE WITH an overview of the new authority._

### Prerequisites

_REPLACE WITH list of prerequisite steps like creating a password, downloading data, database setup, etc._
_OR include the phrase:_ _No additional setup required._

### Accessing via QA

Authority: | REPLACE WITH _authority_abbreviation_ used to access the authority through QA (ex. loc, fast, getty, etc.) |
---------- | ------------

**Subauthorities:**

_REPLACE WITH bulleted list of supported subauthorities.  If a different set of authorities is supported for searching and term fetch, break the list as follows.__  
* **for search:** _List of subauthorities for searching._ 
* **for term:** _List of subauthorities for fetching terms._

_REMOVE THESE INSTRUCTIONS If this authority is also supported under the linked data module for QA, include the following statement._

NOTE: The linked data module for QA also provides access to this authority.  It returns additional data including the URI for terms.  See [[Using-the-Linked-Data-module-to-access-authorities]] for more information.

----

### Example search queries

_REMOVE THESE INSTRUCTIONS Include one or two examples that can be used to test the connection to this authority's *search* API.  Include search across subauthorities if supported.  And include a subauthority example if supported._

#### Example search subauthority `name of subauthority`:

    /qa/search/_authority_abbreviation_/_subauthority_abbreviation_?q=_query_string_

Result:

    _REPLACE WITH example of first two results_   

_REMOVE THESE INSTRUCTIONS It is recommended that you include the URL that the QA request is converted to for accessing the authority natively.  This is helpful for debugging and general understanding of how the data is being produced._

NOTE: The qa request is converted to the following _authority_name_ request.  This is for information only.  You do not need to know this to use QA.

    http://example.url.to.authority.api


----

### Example term fetch request

_REMOVE THESE INSTRUCTIONS Include one or two examples that can be used to test the connection to this authority's *term* API.  Include search across subauthorities if supported.  And include a subauthority example if supported._

#### Example fetch from subauthority `name of subauthority`:

    /qa/show/_authority_abbreviation_/_subauthority_/_id_
    
Result:

    _REPLACE WITH example results (abbreviated if long)_   

_REMOVE THESE INSTRUCTIONS It is recommended that you include the URL that the QA request is converted to for accessing the authority natively.  This is helpful for debugging and general understanding of how the data is being produced._

NOTE: The qa request is converted to the following _authority_name_ request.  This is for information only.  You do not need to know this to use QA.

    http://example.url.to.authority.api

----

### Documentation

_REMOVE THESE INSTRUCTIONS Provide a link to the documentation that was used to build this connection to the authority._

_Authority_name_ documents there API at...  http://example.url.to.authority.documentation
