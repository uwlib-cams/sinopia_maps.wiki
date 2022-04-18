# prop_set to RDF/XML template XSLT transformation details
...
## 🚧 notes 🚧
*I promise to organize these later*
## Create `rdf:nodeID`s the same way in different templates to order/connect PTs
Use an attribute value template for the `rdf:nodeID`:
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
