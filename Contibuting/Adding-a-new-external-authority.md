## Overview

This documentation addresses adding a new authority that accesses a non-linked data API for an authority.  Not all the authorities have
taken the same implementation approach.  This document attempts to lay out the best practices for adding authorities to maximize the use 
of common method names.

**Table of Contents**

* [Basic Actions](#basic-actions)
* [Understanding Existing Authorities](#understanding-existing-authorities)
  * [Support Classes](#support-classes)
  * [Authorities](#authorities)
* [Checklist for adding an authority](#checklist-of-adding-an-authority) 
  * [Required for all authorities](#required-for-all-authorities)
  * [Supporting Search](#supporting-search)
  * [Supporting Term Fetch (aka Find)](#supporting-term-fetch-aka-find)
  * [Supporting Listing Terms (aka All)](#supporting-listing-terms-aka-all)
  
## Basic Actions

All authorities are trying to support three basic functions...

Action | Route | Method Name | Purpose
------ | ----- | ----------- | -------
search | search | @authority.search | Given a string query, return a set of results with terms matching the query. 
fetch term | show | @authority.find | Given an id or URI, fetch data about a single term.
list terms | terms | @authority.all | Get a list of all terms for an authority.

Not all of these are supported by every authority.  For some, the list of terms is too long to be supported.  For others, the authority's API 
may not support the action. 

## Understanding Existing Authorities

### Support Classes

#### Base

Qa::Authorities::Base
* defines the abstract interface with methods
  * `all`
  * `find(id)`

#### WebServiceBase

Qa::Authorities::WebServiceBase
* defines `json(url)` which calls response(url) and parses the response with `JSON.parse(response)`
* defines `response(url)` which uses `Faraday` to request a response from the url
* defines `attr_accessor :raw_response` (which is not set by either `json` or `response methods`)

### Authorities

#### Assign Fast (aka OCLC FAST)

`Qa::Authorities::AssignFast`
* extend `AuthorityWithSubAuthority`
* extend `AssignFastSubauthority`
* requires `lib/qa/authorities/assign_fast/generic_authority`
* defines `subauthority_for` which creates an instance of `Qa::Authorities::AssignFast::GenericAuthority` for the requested subauthority

`Qa::Authorities::AssignFastSubauthority`
* defines `subauthorities` which returns an array of supported subauthorities
* converts English subauthority name into the required subauthority code to use in the request URL

`Qa::Authorities::AssignFast::GenericAuthority`
* inherits from `Base`
* includes `WebServiceBase`
* defines `attr_reader :subauthority` with @subauthority set in `initialize(subauthority)` method
* **search**
  * defines `search(q)` which uses WebServiceBase's `json(url)` method to access the authority
  * defines `build_query_url(q)` used by `search(q)`
  * defines `private parse_authority_response(raw_response)` used by `search(q)`
  * defines `response(url)` which overrides WebServiceBase's `response(url)`

NOT SUPPORTED
* list terms
* fetch term (unclear whether or not this works; couldn't locate the `find` method)

#### Geonames

`Qa::Authorities::Geonames`
* inherits from `Base`
* includes `WebServiceBase`
* **search**
  * defines `search(q)` which uses WebServiceBase's `json(url)` method to access the authority
  * defines `build_query_url(q)` used by `search(q)`
  * defines `private parse_authority_response(response)` used by `search(q)`
* **find**
  * defines `find(id)` which uses WebServiceBase's `json(url)` method to access the authority
  * defines `find_url(id)` used by `find(id)`

NOT SUPPORTED
* list terms

#### Getty

TBD

#### LOC

`Qa::Authorities::Loc`
* extend `AuthorityWithSubAuthority`
* extend `LocSubauthority`
* requires `lib/qa/authorities/loc/generic_authority`
* defines `subauthority_for` which creates an instance of `Qa::Authorities::Loc::GenericAuthority` for the requested subauthority
* defines `subauthorities` which returns an array of supported subauthority names

`Qa::Authorities::LocSubauthority`
* defines multiple sets of subauthorities and determins the base_url to use based on the type of subauthority

`Qa::Authorities::Loc::GenericAuthority`
* inherits from `Base`
* includes `WebServiceBase`
* defines `attr_reader :subauthority` with @subauthority set in `initialize(subauthority)` method
* **search**
  * defines `search(q)` which uses WebServiceBase's `json(url)` method to access the authority & setting @raw_response
  * defines `build_query_url(q)` used by `search(q)`
  * defines `private parse_authority_response` used by `search(q)` and using @raw_response as the response instead of passing it in
  * defines additional private methods for parsing
  * defines `response(url)` which overrides WebServiceBase's `response(url)`
* **find**
  * defines `find(id)` which uses WebServiceBase's `json(url)` method to access the authority
  * defines `find_url(id)` used by `find(id)`
  
NOT SUPPORTED
* list terms

#### MeSH
 
TBD 
 

## Checklist for adding an authority

### Required for all authorities

TBD

### Supporting Search

#### Required

TBD

#### Optional

TBD


### Supporting Term Fetch (aka Find)

TBD

#### Required

TBD

#### Optional

TBD


### Supporting Listing Terms (aka All)

TBD

#### Required

TBD

#### Optional

TBD

