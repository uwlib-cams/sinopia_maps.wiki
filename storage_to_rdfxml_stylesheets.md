# prop_set to RDF/XML template XSLT transformation details
...
## 🚧 notes 🚧
*I promise to organize these later*
- Creating `rdf:nodeID`s

```
rdf:nodeID="{concat($prop/uwmaps:prop_iri/@iri =>
translate('/.#', '') => substring-after('http:'),
'_suffix_here')}"
```
  - suffixes include:
    - `_define`
    - `_order`
    - ...
