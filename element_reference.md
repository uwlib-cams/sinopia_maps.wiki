
# ELEMENT REFERENCE
DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

## OVERVIEW: SINOPIA_MAPS STRUCTURE
- [sinopia_maps](#sinopia_maps)
    - [rts](#rts)
        - [rt](#rt)
            - [institution](#institution)
            - [resource](#resource)
            - [format](#format)
            - [user](#user)
            - [author](#author)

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
            
## ELEMENT DETAILS - SINOPIA_MAPS

### sinopia_maps
- Root element of the `sinopia_maps.xml` instance

### rts
- No text content; contains multiple `rt` elements

### rt
- No text content; contains resource template information

- `institution`, `resource`, `format`, and `user` contents are output as contents of resource template ID
### institution
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### resource
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### format
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### user 
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### author
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            

## ELEMENT DETAILS - PROP_SET

### prop_set
- Root element of the `prop_set_[...].xml` instance

### prop_set_label
            
- For RDA property sets:
- These options correspond to documents published at the RDA Registry detailing RDA/RDF properties for use with a given domain.
- Most property-set labels will be self-explanatory, but note that...
- The 'rdax_p00k' property set includes properties for use with the class 'RDA Entity'.
- For other property sets:
- The 'dcterms' property set includes the Dublin Core Terms.

- *back to [top](#element-reference)*
                                
### prop_iri
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### prop_label
            
- Use this element to enter the literal value or text string which should appear in the resource template as a default value, label, etc.

- *back to [top](#element-reference)*
                                
### prop_domain
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### prop_domain_includes
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### prop_range
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### prop_range_includes
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### prop_related_url
            
- Use the prop_related_url element to provide a web address where information related to the property may be found.
- This should be information which is relevant to and supports correct usage of the property.

- *back to [top](#element-reference)*
                                
### sinopia
            

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### 
            

- **ERROR** - NO MATCH, given schema name
                
### 
            

- **ERROR** - NO MATCH, given schema name
                
### 
            

- **ERROR** - NO MATCH, given schema name
                
### 
            

- **ERROR** - NO MATCH, given schema name
                
### 
            

- **ERROR** - NO MATCH, given schema name
                


...
...
...
            
### multiple_prop
        

- *schema annotations currently under construction*

- *back to [top](#element-reference)*
                            
### property_selection
        
- Enter the full, non-prefixed property IRI as the content of the 'property_iri' attribute.
- Enter a property label as the text content of the 'property' element.

- *back to [top](#element-reference)*
                                