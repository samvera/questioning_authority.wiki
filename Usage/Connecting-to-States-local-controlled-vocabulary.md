### Overview

The States controlled vocabulary was created as an example of using YAML to define a custom controlled vocabulary.  This doc describes how to setup and use the States vocabulary.

### Prerequisites

Run the generator to install configuration files and an example authority.

    rails generate qa:local:files
    
This creates the file `config/authorities/states.yml`

### Accessing via QA

Authority: | local
---------- | ------------

**Subauthorities:**

* states

----

### Example search queries

#### Example search subauthority `states`:

    /qa/search/local/states?q=Nor

Result:

    [
      {"id":"NC","label":"North Carolina"},
      {"id":"ND","label":"North Dakota"}
    ]

----

### Example term fetch request

#### Example fetch from subauthority `states`:

    /qa/show/local/states/NE
    
Result:

    {"id":"NE","term":"Nebraska"}

----

### Example list all terms

    /qa/terms/local/states
    
Result:

    [{"id":"AL","label":"Alabama","active":true},
     {"id":"AK","label":"Alaska","active":true},
     {"id":"AZ","label":"Arizona","active":true},
     etc.
    ]
    
----

### Documentation

_This is a locally defined controlled vocabulary and does not have any associated documentation._



















### Adding your own authorities

Create an authority file inside your app.

```
app/authorities/qa/authorities/your_authority.rb

```

Write module code with at least a search method.

```ruby
module Qa::Authorities
  class YourAuthority < Qa::Authorities::Base
    # Arguments can be (query) or (query, terms_controller)
    def search(_q)
      # Should return array of hashes with ids, labels, and values(optional)
      { id: '123', label: 'Title', value: 'The Title' }
    end
  end
end
```

### Local Sub-Authorities

#### In YAML files
For simple use cases when you have a few terms that don't change very often.

Run the generator to install configuration files and an example authority.

    rails generate qa:local:files

This will install a sample states authority file that lists all the states in the U.S.  To query it,

    /qa/search/local/states?q=Nor

Results are in JSON.

    [{"id":"NC","label":"North Carolina"},{"id":"ND","label":"North Dakota"}]

The entire list can also be returned using:

    /qa/terms/local/states/

Local authorities are stored as YAML files, one for each sub-authority.  By default, local
authority YAML files are located in `config/authorities/`.  This location can be changed by editing
the `:local_path` entry in `config/authorities.yml`.  Relative paths are assumed to be relative to
`Rails.root`.

Local authority YAML files are named for the sub-authority they represent. The included example "states" sub-authority
is named states.yml.

To create your own local authority, create a .yml file, place it in the configured directory and query it
using the file's name as the sub-authority.  For example, if I create `foo.yml`, I would then search it using:

    /qa/search/local/foo?q=search_term

#### Supported formats

##### List of terms

	terms:
		- Term 1
		- Term 2

##### List of id and term keys and, optionally, active key

	terms:
		- id: id1
		  term: Term 1
		  active: true
		- id: id2
		  term: Term 2
		  active: false

#### Adding your own local sub-authorities

If you'd like to add your own local authority that isn't necessarily backed by yaml, create an initializer and tell the local authority about your custom sub-authority:

```ruby
Qa::Authorities::Local.register_subauthority('names', 'LocalNames')
```

The second argument is a name of a class that represents your local authority. Then when you go to:

    /qa/search/local/names?q=Zoia

You'll be searching with an instance of `LocalNames`

### In database tables

Run the generator to install configuration files and an example authority.

    rails generate qa:local:tables
    rake db:migrate

  **Note: If you are using MYSQL as your database use the MSQL database generator instead**

    rails generate qa:local:tables:mysql
    rake db:migrate

This will create two tables/models Qa::LocalAuthority and Qa::LocalAuthorityEntry. You can then add terms to each:

    language_auth = Qa::LocalAuthority.find_or_create_by(name: 'language')
    Qa::LocalAuthorityEntry.create(local_authority: language_auth,
                                   label: 'French',
                                   uri: 'http://id.loc.gov/vocabulary/languages/fre')
    Qa::LocalAuthorityEntry.create(local_authority: language_auth,
                                   label: 'Uighur',
                                   uri: 'http://id.loc.gov/vocabulary/languages/uig')

Unfortunately, Rails doesn't have a mechanism for adding functional indexes to tables, so if you have a lot of rows, you'll want to add an index:

    CREATE INDEX "index_qa_local_authority_entries_on_lower_label" ON
      "qa_local_authority_entries" (local_authority_id, lower(label))

  **Note: If you are using MYSQL as your database and used the MSQL database gerator we tried to execute the correct SQL to create the virtual fields and indexes for you**

Finall you want register your authority in an initializer:

    Qa::Authorities::Local.register_subauthority('languages', 'Qa::Authorities::Local::TableBasedAuthority')

  **Note: If you are using MYSQL as your database and used the MSQL database gerator register the MysqlTableBasedAuthority instead of the TableBasedAuthority**

Then you can search for

    /qa/search/local/languages?q=Fre

Results are in JSON.

    [{"id":"http://id.loc.gov/vocabulary/languages/fre","label":"French"}]

The entire list (up to the first 1000 terms) can also be returned using:

    /qa/terms/local/languages/

#### Loading RDF data into database tables

 You can use the Qa::Services::RDFAuthorityParser to import rdf files into your database tables.  See the class file, lib/qa/services/rdf_authority_parser.rb, for examples and more information.
 To run the class in your local project you must include `gem 'linkeddata'` into your Gemfile and `require 'linkeddata'` into an initializer or your application.rb

### Medical Subject Headings (MeSH)

Provides autocompletion of [MeSH terms](http://www.nlm.nih.gov/mesh/introduction.html). This
implementation is simple, and only provides *descriptors* and does not implement *qualifiers* (in
the technical MeSH sense of these terms). The terms are stored in a local database, which is then
queried to provide the suggestions.

To use, run the included rake task to copy over the relevant database migrations into your application:

    rake qa:install:migrations

Then, create the tables in your database

    rake db:migrate

Now that you've setup your application to use MeSH terms, you'll now need to load the terms into your
database so you can query them locally.

To import the mesh terms into the local database, first download the MeSH descriptor dump in ASCII
format. You can read about doing this [here](http://www.nlm.nih.gov/mesh/filelist.html). Once you have this file, use the
following rake task to load the terms into your database:

    MESH_FILE=path/to/mesh.txt rake mesh:import

This may take a few minutes to finish.

**Note:** Updating the tables with new terms is currently not supported.

