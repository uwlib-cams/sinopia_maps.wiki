# Resource template IDs
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

Each Sinopia resource template has an ID. Because Sinopia resource templates are RDF resources (`rdf:type <http://sinopia.io/vocabulary/ResourceTemplate>`), this ID is part of the resource IRI for the resource.

![Resource template IDs as shown in the Sinopia Linked Data Editor](images/rt_ids_in_sinopia.png)

For resource templates created using this workflow, these IDs provide important information about the template itself. These are structured as follows (see details below):

```
UWSINOPIA:[institution]:[resource]:[format]:[user]
```

## Resource template ID components
- See `$rt_id` details in sinopia_maps > [#36](https://github.com/uwlib-cams/sinopia_maps/issues/36)
- Authoring a new template will require the addition of enumerations to the [sinopia_maps schemas](https://github.com/uwlib-cams/sinopia_maps/tree/main/xsd); to create a new RT ID submit an [issue request](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=xsd&template=new-rt-id.md&title=new+RT+ID+-+requesting+schema+updates) which includes each RT ID component below

### `UWSINOPIA`
- Identifies templates produced using [map_storage](https://github.com/uwlib-cams/map_storage) > `prop_set` instances and [sinopia_maps](https://github.com/uwlib-cams/sinopia_maps) tools

### Institution
- An institution which "owns" or is responsible for the resource template
- For templates created by University of Washington staff, `WAU`

### Resource
- A label in English for the type of resource which template may be used to describe
- Examples include instances of `rdfs:Class` such as RDA Works, RDA Expressions, RDA Manifestations, and RDA Items
- These labels are not taken from source vocabularies, rather they are intended to clearly identify the class which a given template may be used to describe
- These are constructed as `[preferred prefix - lowercase][rdfs:label (en) for class - capitalize]`
- For example:
  - rdaWork
  - rdaNomen
  - provBundle

### Format
- A specific format which the template has been designed to describe
- Examples include "monograph", "map", or "electronic thesis or dissertation"
- Depending on the resource that the template will be used to describe, format information may not be applicable ("na" or "default")

### User
- Templates may be authored or customized by users, in which case a user ID will be used here
- In other cases, RT "user" may be an institutional unit or department ("CAMS"), "default", etc.


...
you'll do this stuff in sinopia_maps
creating a new implementation_set vs. reusing an existing one  
Requesting a new option for resource, etc. RT ID components - ISSUE TEMPLATE
you'll need these components to enter in each `<implementation_set>` that you create or want to reuse


## *NEXT*
... [find the property set or sets containing the properties you need](author_find_prop_set)
