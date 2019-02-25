_NAME THE FILE: Connecting-to-AUTHORITY-NAME.md_

### Overview

_REPLACE WITH an overview of the new authority._

### Prerequisites

_REPLACE WITH list of prerequisite steps like creating a password, downloading data, database setup, etc._
_OR include the phrase:_ _No additional setup required._

### Accessing via QA

Authority: | REPLACE WITH _AUTHORITY_ABBREVIATION_ used to access the authority through QA (ex. loc, fast, getty, etc.) |
---------- | ------------

**Subauthorities:**

_REPLACE WITH bulleted list of supported subauthorities._  
_OR If a different set of authorities is supported for searching and term fetch, break the list as follows.__  

* **for search:** _List of subauthorities for searching._ 
* **for term:** _List of subauthorities for fetching terms._

_OR If there are no subauthorities, include the phrase:_ _None supported_

_REMOVE THESE INSTRUCTIONS If this authority is also supported under the linked data module for QA, include the following statement._

NOTE: The linked data module for QA also provides access to this authority.  It returns additional data including the URI for terms.  See [[Using-the-Linked-Data-module-to-access-authorities]] for more information.

----

### Example search queries

_REMOVE THESE INSTRUCTIONS Include one or two examples that can be used to test the connection to this authority's *search* API.  Include search across subauthorities if supported.  And include a subauthority example if supported._

#### Example search subauthority `_SUBAUTHORITY_NAME_`:

    /qa/search/_AUTHORITY_ABBREVIATION_/_SUBAUTHORITY__?q=_query_string_

Result:

    _REPLACE WITH example of first two results_   

_REMOVE THESE INSTRUCTIONS It is recommended that you include the URL that the QA request is converted to for accessing the authority natively.  This is helpful for debugging and general understanding of how the data is being produced._

NOTE: The qa request is converted to the following _AUTHORITY_NAME_ request.  This is for information only.  You do not need to know this to use QA.

    http://example.url.to.authority.api


----

### Example term fetch request

_REMOVE THESE INSTRUCTIONS Include one or two examples that can be used to test the connection to this authority's *term* API.  Include a subauthority example if supported._

#### Example fetch from subauthority `_SUBAUTHORITY_NAME_`:

    /qa/show/_AUTHORITY_ABBREVIATION_/_SUBAUTHORITY_/_id_
    
Result:

    _REPLACE WITH example results (abbreviated if long)_   

_REMOVE THESE INSTRUCTIONS It is recommended that you include the URL that the QA request is converted to for accessing the authority natively.  This is helpful for debugging and general understanding of how the data is being produced._

NOTE: The qa request is converted to the following _AUTHORITY_NAME_ request.  This is for information only.  You do not need to know this to use QA.

    http://example.url.to.authority.api

----

### Example list all terms

_REMOVE THESE INSTRUCTIONS Include an example that lists all terms if supported._
_OR include phase_...  _Not supported_

    /qa/show/_AUTHORITY_ABBREVIATION_/_SUBAUTHORITY_/_id_
    
Result:

    _REPLACE WITH example results (abbreviated if long)_   

----

### Documentation

_REMOVE THESE INSTRUCTIONS Provide a link to the documentation that was used to build this connection to the authority._

_Authority_name_ documents there API at...  http://example.url.to.authority.documentation
