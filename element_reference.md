
# ELEMENT REFERENCE
DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

## OVERVIEW: SINOPIA_MAPS STRUCTURE
- sinopia_maps - [reference](#sinopia_maps)
    - rts - [reference](#rts)
        - rt - [reference](#rt)
            - institution - [reference](#institution)
            - resource - [reference](#resource)
            - format - [reference](#format)
            - author - [reference](#author)

## OVERVIEW: PROP_SET STRUCTURE
- prop_set
    - prop_set_label - [reference](#prop_set_label)
    - prop - [reference](#prop) / \@localid_prop - [reference](#localid_prop)
        - prop_iri - [reference](#prop_iri)
        - prop_label - [reference](#prop_label)
        - prop_domain - [reference](#prop_domain)
        - prop_domain_includes - [reference](#prop_domain_includes)
        - prop_range - [reference](#prop_range)
        - prop_range_includes - [reference](#prop_range_includes)
        - prop_related_url - [reference](#prop_related_url)
        - sinopia - [reference](#sinopia)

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
### prop_set_label

            
### multiple_prop
        
- The 'multiple_prop' element is used to create a drop-down property list in the property template.
- When using the resource template, users can select from among the drop-down properties for use.
- To include all subproperties of the 'prop' element property in the drop-down, use the 'multiple_prop' > 'all_subprops' child element, and enter the value 'true'.
- To select properties to include in the drop-down, use 'property' elements (as many as needed) to provide property IRIs and labels.
### property
        
- Enter the full, non-prefixed property IRI as the content of the 'property_iri' attribute.
- Enter a property label as the text content of the 'property' element.