
# ELEMENT REFERENCE
DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

## OVERVIEW: SINOPIA_MAPS STRUCTURE
- [sinopia_maps](#sinopia_maps)
    - [rts](#rts)
        - [rt](#rt)
            - [institution](#institution)
            - [resource](#resource)
            - [format](#format)
            - [author(#author)

## OVERVIEW: PROP_SET STRUCTURE
- [prop_set](#prop_set)
    - [prop_set_label](#prop_set_label)
    - [prop](#prop) / [\@localid_prop](#localid_prop)
        - [prop_iri](#prop_iri)
        - [prop_label](#prop_label)
        - [prop_domain](#prop_domain)
        - [prop_domain_includes](#prop_domain_includes)
        - [prop_range](#prop_range)
        - [prop_range_includes](#prop_range_includes)
        - [prop_related_url](#prop_related_url)
        - [sinopia](#sinopia)
            - [implementation_set](#implementation_set) / [\@localid_implementation_set](#localid_implementation_set)
                - [resource](#resource)
                - [format](#format)
                - [user](#user)
                - [form_order](#form_order)
                - [multiple_prop](#multiple_prop)
                    - [all_subprops](#all_subprops)
                    - [property_selection](#property_selection)
                - [remark_url](#remark_url)
                - [remark](#remark)
                - [language_suppressed](#language_suppressed)
                - [required](#required)
                - [repeatable](#repeatable)
                - [literal_pt](#literal_pt)
                    - [date_default](#date_default)
                    - [userId_default](#userId_default)
                    - [default_literal](#default_literal)
                    - [validation_datatype](#validation_datatype)
                    - [validation_regex](#validation_regex)
                - [uri_pt](#uri_pt)
                    - [default_uri](#default_uri) / [\@iri](#iri)
                    - [default_uri_label](#default_uri_label) / [\@xml:lang](#xml_lang)
                - [lookup_pt](#lookup_pt)
                    - [authorities](#authorities)
                        - [authority_urn](#authority_urn)
                    - [lookup_default_iri](#lookup_default_iri) / [\@iri](#iri)
                    - [lookup_default_iri_label](#lookup_default_iri_label) / [\@xml:lang](#xml_lang)
                - [nested_resource_pt](#nested_resource_pt)
                    - [rt_id](#rt_id)
            
## ELEMENT DETAILS

### prop_set
- Root element of the instance

### prop_set_label
            
- For RDA property sets:
- These options correspond to documents published at the RDA Registry detailing RDA/RDF properties for use with a given domain.
- Most property-set labels will be self-explanatory, but note that...
- The 'rdax_p00k' property set includes properties for use with the class 'RDA Entity'.
- For other property sets:
- The 'dcterms' property set includes the Dublin Core Terms.
### prop
            
- The prop element is used to store information about published RDF properties, as well as information about how to implement them in a variety of application profiles.
- The former information is provided in child elements such as prop_iri, prop_label, etc.
- The latter information is provided in platform-specific elements and child elements, such as the sinopia element and its child elements.
...
...
...
            
### multiple_prop
        
- The 'multiple_prop' element is used to create a drop-down property list in the property template.
- When using the resource template, users can select from among the drop-down properties for use.
- To include all subproperties of the 'prop' element property in the drop-down, use the 'multiple_prop' > 'all_subprops' child element, and enter the value 'true'.
- To select properties to include in the drop-down, use 'property' elements (as many as needed) to provide property IRIs and labels.
### property_selection
        
- Enter the full, non-prefixed property IRI as the content of the 'property_iri' attribute.
- Enter a property label as the text content of the 'property' element.