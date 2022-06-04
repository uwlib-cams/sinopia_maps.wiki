# Selecting a `prop_set` instance or instances
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

In order to author a resource template, you'll need to identify a property set or sets (`prop_set` XML instances) containing the properties you wish to use in your resource template.

For more on the design of property sets, see [below](#more-on-propery-sets). To request that properties from additional vocabularies or ontologies be made available for output to Sinopia resource templates, submit an issue request [here](https://github.com/uwlib-cams/map_storage/issues/new?assignees=briesenberg07&labels=add+prop+set&template=add-prop-set.md&title=Requesting+additional+prop_set%28s%29).

## Overview of prop_set instances
- [prop_set_rdaa_p50k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdaa_p50k.xml)
  - For use describing RDA agents
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10002>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdae_p20k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdae_p20k.xml)
  - For use describing RDA expressions
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10006>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdai_p40k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdai_p40k.xml)
  - For use describing RDA items
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10003>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdam_p30k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdam_p30k.xml)
  - For use describing RDA manifestations
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10007>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdan_p80k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdan_p80k.xml)
  - For use describing RDA nomens
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10012>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdap_p70k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdap_p70k.xml)
  - For use describing RDA places
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10009>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdat_p70k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdat_p70k.xml)
  - For use describing RDA timespans
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10010>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdaw_p10k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdaw_p10k.xml)
  - For use describing RDA works
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10001>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdax_p00k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdax_p00k.xml)
  - For use describing RDA entities
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10013>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_dcterms.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_dcterms.xml)
  - Properties with varied `rdfs:domain`s, or without a domain
  - Source is the [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/)
- [prop_set_prov.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_prov.xml)
  - OWL object properties\* for use describing a variety of resources
  - `rdfs:domain`s vary
  - Source is the [PROV Ontology](https://www.w3.org/TR/prov-o/)

### Note
\* Currently only OWL object properties from the PROV Ontology are available for use

## Published property information which is reproduced in `prop_set` instances

```
<prop localid_prop="uwmaps_rdam_p30km_P30276_prop_d5e43">
     <prop_iri iri="[value]"/>
     <prop_label xml:lang="en">[value]</prop_label>
     <prop_domain iri="[value]"/>
     <prop_domain_includes iri="[value]"/>
     <prop_range iri="[value]"/>
     <prop_range_includes iri="[value]"/>
     <prop_related_url/>
     [...]
  </prop>
```

## More on property sets
The `prop_set` (property set) instances provide a place to store implementation information for properties from a variety of source vocabularies. At present, property set sources include the [RDA Registry](https://www.rdaregistry.info/), the [PROV Ontology](https://www.w3.org/TR/prov-o/), and the [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/).  

Property sets store minimal, essential information about each property which is available for use, such as the IRI and label, in `prop` elements within `prop_set` instances. A local identifier is also assigned to each. The grouping of RDF properties into `prop_set` instances is somewhat arbitrary, and has to do with the way in which properties are read from published sources online using XSLT stylesheets (see uwlib-cams / map_storage / xsl / [001_01_build_update.xsl](https://github.com/uwlib-cams/map_storage/blob/main/xsl/001_01_build_update.xsl) and [001_02_source_templates.xsl](https://github.com/uwlib-cams/map_storage/blob/main/xsl/001_02_source_templates.xsl) for details).

Most importantly, property sets are not ontologies or vocabularies, and do not reproduce the structure or semantics of the source ontologies or vocabularies from which properties are taken. Rather, they are a place to store essential information about published RDF properties, alongside the information which is needed to implement these in various metadata application profiles (MAPs). For Sinopia MAPs (resource templates), such information includes whether the property should be required or not, what kind of value should be input (literal, IRI, etc.), and so forth.

Because property sets do not reproduce the semantics of source ontologies (although they do contain helpful information such as the domain and range of properties where available), it is important to note that the responsibility of correctly implementing these properties in MAPs is the responsibility of the MAP author. In the context of Sinopia resource templates, the best example of this is selecting appropriate properties for use in describing the [...]

## *NEXT*
...[entering top-level property information](author_top_level_prop_details)
