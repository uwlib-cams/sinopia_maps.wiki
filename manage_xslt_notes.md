# `sinopia_maps` XSLT notes
🚧🚧🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)* 🚧🚧🚧

## Resource Template ID components

### Institution
- See schema element NEED LINK

### Resource
- See schema element NEED LINK
- These strings are local labels for instances of `rdf:Type`
- construct as follows:

```
[preferred prefix - all lowercase][rdfs:label (en) for class - capitalize]
```
- For example:
  - rdaWork
  - rdaNomen
  - provBundle
- Prefix lookup available at [prefix.cc](http://prefix.cc/)

### Format
- See schema element NEED LINK

### User
- See schema element NEED LINK

## Creating blank-node IDs and local identifiers for properties and property implementations

### `@rdf:nodeID` values in output RDF/XML templates
These identifiers are constructed the same way in different templates to create blank nodes which order/connect the property templates in a given resource template. Stylesheets use an attribute value template for the `rdf:nodeID` having the same basic pattern:
```
{concat($prop_set_property_element/uwmaps:prop_iri/@iri => translate('/.#', '') => substring-after('http:'), '_suffix')}"
```
Suffixes include:
- `_define`
- `_order`
- `_literal_attributes`
- `_uri_attributes`
- `_lookup_attributes`
- `_resource_attributes`

The attribute value template differs slightly in the stylesheet outputting resource-template metadata. In this stylesheet, the first `prop` element (according to the sort performed [here]()) must be selected:
```
{concat($sorted_properties[position() = 1]/uwmaps:prop_iri/@iri => translate('/.#', '') => substring-after('http:'), '_order')}
```

EXAMPLES:
- NEED EXAMPLE nodeID values


### `@localid_prop` values in `prop_set` instances
#### RDA Registry properties
```
[update and add here]
```
#### Dublin Core Terms
```
[update and add here]
```
#### PROV-O OWL Object Properties
```
[update and add here]
```

### `@localid_implementation_set` values in `prop_set` instances
🚧 Still subject to change (see [map_storage #17](https://github.com/uwlib-cams/map_storage/issues/17))
