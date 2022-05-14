# Resource template IDs
🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

Each Sinopia resource template has an ID. Because Sinopia resource templates are RDF resources, this ID is part of the IRI for the resource (a resource with `rdf:type <http://sinopia.io/vocabulary/ResourceTemplate> .`).

![Resource template IDs as shown in the Sinopia Linked Data Editor](images/rt_ids_in_sinopia.png)

For resource templates created using this workflow, these IDs provide important information about the template itself:
- Institution: An institution which "owns" or is responsible for the resource template (for templates created by University of Washington staff, this will be expressed in the ID as "WAU")
- Resource: The type of resource which the template may be used to describe
  - Examples include instances of `rdfs:Class` such as RDA Works, RDA Expressions, RDA Manifestations, and RDA Items
- Format: A specific format which the template has been designed to describe
  - Examples include monographs, maps, or electronic theses and dissertations
  - Depending on the resource that the template will be used to describe, format information may not be applicable ("na" or "default")
- User: Templates may be customized for particular users, in which case a user ID or other identifying information can be included here
  - In other cases, the "user" of a template may be described as "default", or as an institutional unit or department ("CAMS")


...
you'll do this stuff in sinopia_maps
creating a new implementation_set vs. reusing an existing one  
Requesting a new option for resource, etc. RT ID components - ISSUE TEMPLATE
you'll need these components to enter in each `<implementation_set>` that you create or want to reuse


## *NEXT*
... [find the property set or sets containing the properties you need](author_find_prop_set)
