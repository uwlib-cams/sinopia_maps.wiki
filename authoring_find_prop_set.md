# Selecting a `prop_set` instance or instances
🚧🚧🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)* 🚧🚧🚧

In order to author a resource template, you'll need to identify the property set or sets (`prop_set` XML instances) where the properties you wish to implement are. For more on the design of property sets, see [below](). To request that properties from additional vocabularies or ontologies be made available for output to Sinopia resource templates, submit an issue request [here]().

## Overview of prop_set instances
- [prop_set_rdaw_p10k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdaw_p10k.xml)

## More on property sets
The `prop_set` (property set) instances provide a place to store implementation information for properties from a variety of source vocabularies. At present, property set sources include the [RDA Registry](https://www.rdaregistry.info/), the [PROV Ontology](https://www.w3.org/TR/prov-o/), and the [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/).  

Property sets store minimal, essential information about each property which is available for use, such as the IRI and label, in `prop` elements within `prop_set` instances. A local identifier is also assigned to each. The grouping of RDF properties into `prop_set` instances is somewhat arbitrary, and has to do with the way in which properties are read from published sources online using XSLT stylesheets (see uwlib-cams/map_storage/xsl/[001_01_build_update.xsl](https://github.com/uwlib-cams/map_storage/blob/main/xsl/001_01_build_update.xsl) and [001_02_source_templates.xsl](https://github.com/uwlib-cams/map_storage/blob/main/xsl/001_02_source_templates.xsl) for details).

Most importantly, property sets are not ontologies or vocabularies, and do not reproduce the structure of source ontologies or vocabularies. They are simply a place to store essential information about published RDF properties alongside information about how these are implemented in various metadata application profiles.
