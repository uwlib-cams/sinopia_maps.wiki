
# ELEMENT REFERENCE
DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

## OVERVIEW: SINOPIA_MAPS STRUCTURE
- [sinopia_maps](#sinopia_maps)
    - [rts](#rts)
        - [rt](#rt)
            - [institution](#institution)
            - [resource](#resource)
            - [suppressible](#suppressible)
            - [optional_class](#optional_class)
            - [format](#format)
            - [user](#user)
            - [author](#author)

## OVERVIEW: PROP_SET STRUCTURE
- [prop_set](#prop_set)
    - [prop_set_label](#prop_set_label)
    - [prop](#prop) / [\@localid_prop](#localid_prop)
        - [prop_iri](#prop_iri) / [\@iri](#iri)
        - [prop_label](#prop_label)
        - [prop_domain](#prop_domain) / [\@iri](#iri)
        - [prop_domain_includes](#prop_domain_includes) / [\@iri](#iri)
        - [prop_range](#prop_range) / [\@iri](#iri)
        - [prop_range_includes](#prop_range_includes) / [\@iri](#iri)
        - [prop_related_url](#prop_related_url) / [\@iri](#iri)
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
                - [remark](#remark) / [\@xml:lang](#xmllang)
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
                    - [default_uri_label](#default_uri_label) / [\@xml:lang](#xmllang)
                - [lookup_pt](#lookup_pt)
                    - [authorities](#authorities)
                        - [authority_urn](#authority_urn)
                    - [lookup_default_iri](#lookup_default_iri) / [\@iri](#iri)
                    - [lookup_default_iri_label](#lookup_default_iri_label) / [\@xml:lang](#xmllang)
                - [nested_resource_pt](#nested_resource_pt)
                    - [rt_id](#rt_id)
            
## ELEMENT DETAILS - SINOPIA_MAPS

### sinopia_maps
- Root element of the `sinopia_maps.xml` instance
*back to [top](#element-reference)*
        
### rts
- No text content; contains multiple `rt` elements
*back to [top](#element-reference)*
        
### rt
- No text content; contains resource template information
- `institution`, `resource`, `format`, and `user` contents are output as contents of resource template ID
*back to [top](#element-reference)*
        
### institution
- ***REQUIRED***
                
- ***NOT REPEATABLE***
                
### resource
### optional_class
### format
### user
### author

## ELEMENT DETAILS - PROP_SET

### prop_set
- Root element of the `prop_set_[...].xml` instance
- No text content; contains multiple `prop` elements
*back to [top](#element-reference)*
        
### prop
- No text content
*back to [top](#element-reference)*
        
### \@localid_prop
### prop_set_label
### prop_iri
### \@iri
### prop_label
### \@xml:lang
- `xml:lang` attribute values: RDF language tags will be pulled from prop_sets as-is, so lang tags should be taken from the IANA Language Subtag Registry.
- For English-language text (for example, when providing) default literal values) use "en".
- For literal values without linguistic content (for example, when providing a default date or numeric value), use "zxx", or use the language_suppressed element.
*back to [top](#element-reference)*
        
### prop_domain
### prop_domain_includes
### prop_range
### prop_range_includes
### prop_related_url
### sinopia
### implementation_set
### resource
### format
### user
### form_order
### multiple_prop
### all_subprops
- When the `multiple_prop` > `all_subprops` element is entered, all properties existing the source document which are subproperties of the `prop` element's property will be output as options in the property template.
- [! NOTE 2022-05-13] Tthe `all_subprops` element may only be used in RDA Registry prop_set instances.
*back to [top](#element-reference)*
        
### property_selection
### remark_url
### remark
### language_suppressed
- To indicate that any value provided for a given property template will not have linguistic content, enter the `language_suppressed` element with value 'true' or '1'.
*back to [top](#element-reference)*
        
### required
- To indicate that a value must be provided for a given property template, enter the `required` element with value 'true' or '1'.
*back to [top](#element-reference)*
        
### repeatable
### \@ordered
- To indicate that the order of multiple values for a repeatable property should be preserved, use the `ordered` attribute with value 'true' or '1'.
*back to [top](#element-reference)*
        
### literal_pt
### date_default
### userId_default
### default_literal
### validation_datatype
### validation_regex
### uri_pt
### default_uri
### default_uri_label
### lookup_pt
### authorities
### authority_urn
### lookup_default_iri
### lookup_default_iri_label
### nested_resource_pt
### rt_id