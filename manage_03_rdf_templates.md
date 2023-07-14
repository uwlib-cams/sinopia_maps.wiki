# RDF Sinopia Resource Templates
RDF/XML resource templates are generated during [001_output_publish_load.py](https://github.com/uwlib-cams/sinopia_maps/blob/main/py/001_output_publish_load.py) using [001_01_storage_to_rdfxml.xsl](https://github.com/uwlib-cams/sinopia_maps/blob/main/xsl/001_01_storage_to_rdfxml.xsl) and included stylesheets (see sinopia_maps/xsl/001_*.xsl files).

## Creating blank-node IDs in output RDF/XML templates 
- RDF blank node identifiers are not stable, and will not remain the same following loading of resource templates (RTs) in Sinopia
- These identifiers are constructed the same way across different stylesheet modules to link and order the PTs in a given resource template
- *See also information about the structure and semantics of [resource template IDs](author_04_rt_ids)*

```
concat(uwmaps:prop_iri/@iri => 
    translate('/.#', '') => substring-after('http:'), '_suffix')
```
or
```
concat(uwmaps:prop_iri/@iri => 
    translate('/.#', '') => substring-after('https:'), '_suffix')
```
The suffix used (`_suffix` above) will vary depending on function of a node ID in the output. 

- `_order`
- `_define`
- `_literal_attributes`
- `_uri_attributes`
- `_lookup_attributes`
- `_resource_attributes`

## Creating local identifiers for properties and property implementations in `prop_set` instances
- `prop_set` instances incorporate local identifiers for properties and for property implementations. A property implementation can be defined here as a set of options selected for use of the given property in a particular metadata-creation platform such as Sinopia.
- These local identifiers are generated in [map_storage stylesheets](https://github.com/uwlib-cams/map_storage/tree/main/xsl) for constructing and updating `prop_set` instances. 
- *See [map_storage documentation](https://github.com/uwlib-cams/map_storage/wiki/manage_01_xslt#creating-local-identifiers-for-properties-and-property-implementations-in-prop_set-instances) for further information.*

## Sinopia resource template features not supported by sinopia_maps
- The [resource attribute](http://sinopia.io/vocabulary/hasResourceAttributes) ['suppressible'](http://sinopia.io/vocabulary/resourceAttribute/suppressible) is not supported; suppressible resource templates may not be created from a prop_set at this time.