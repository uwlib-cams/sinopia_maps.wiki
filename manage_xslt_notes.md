# `sinopia_maps` XSLT notes
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

## Creating blank-node IDs in output RDF/XML templates 
- While blank node identifiers are not stable, and should not be expected to remain the same following loading of resource templates (RTs) in Sinopia, it is important to understand how they are constructed in output RTs so that the ordering of property templates (PTs) can function properly
- *See also information about the structure and semantics of [resource template IDs](author_rt_ids)*

### `@rdf:nodeID` values in output RDF/XML templates
- These identifiers are constructed the same way across different stylesheet modules to link and order the PTs in a given resource template
- Stylesheets use attribute value templates having the same basic pattern to construct `rdf:nodeID` values
- This uses a portion of the property IRI--with slashes, hashes, and periods stripped--as part of the node ID
```
rdf:nodeID="{concat(uwmaps:prop_iri/@iri => 
    translate('/.#', '') => substring-after('http:'), '_suffix')}"
```
The suffix used (`_suffix` above) will vary depending on position of a node ID in the output RT:
    - `_define`
    - `_order`
    - `_literal_attributes`
    - `_uri_attributes`
    - `_lookup_attributes`
    - `_resource_attributes`

The attribute value template differs slightly in the [stylesheet outputting resource-template metadata](https://github.com/uwlib-cams/sinopia_maps/blob/main/xsl/001_02_rt_metadata.xsl). The first or top property to appear in the RT must be selected here:
```
rdf:nodeID="{concat($sorted_properties[position() = 1]/uwmaps:prop_iri/@iri => 
    translate('/.#', '') => substring-after('http:'), '_order')}"
```

## Creating local identifiers for properties and property implementations in `prop_set` instances
- `prop_set` instances incorporate local identifiers for properties and for property implementations. A property implementation can be defined here as a set of options selected for use of the given property in a particular metadata-creation platform such as Sinopia.
- These local identifiers are generated in [map_storage stylesheets](https://github.com/uwlib-cams/map_storage/tree/main/xsl) for constructing and updating `prop_set` instances. *Please see [map_storage documentation](https://github.com/uwlib-cams/map_storage/wiki/manage_xslt_notes) for further information.*
