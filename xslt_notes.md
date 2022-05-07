# `sinopia_maps` XSLT notes
🚧🚧🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)* 🚧🚧🚧
## Creating identifiers
### `@rdf:nodeID` values in output RDF/XML templates
These identifiers are constructed the same way in different templates to create blank nodes which order/connect the property templates in a given resource template. Stylesheets use an attribute value template for the `rdf:nodeID` having the same basic pattern:
```
{concat($prop_set_property_element/uwmaps:prop_iri/@iri => translate('/.#', '') => substring-after('http:'),
'_suffix')}"
```
- suffixes include:
  - `_define`
  - `_order`
  - `_literal_attributes`
  - `_uri_attributes`
  - `_lookup_attributes`
  - `_resource_attributes`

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
