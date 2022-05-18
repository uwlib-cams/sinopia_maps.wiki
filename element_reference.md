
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
- *back to [top](#element-reference)*
        
### rts
- No text content; contains multiple `rt` elements
- *back to [top](#element-reference)*
        
### rt
- No text content; contains resource template information
- `institution`, `resource`, `format`, and `user` contents are output as contents of resource template ID
- *back to [top](#element-reference)*
        
### institution

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### resource
- Elements with this type are used in multiple places in both `prop_set` instances and in brief resource-template descriptions in `sinopia_maps.xml`.
- When creating a new resource-template description in `sinopia_maps.xml`, enter the resource which your template should be used to describe.
- When entering an `implementation_set` > `resource` value in `prop_set` instances to output properties to your template, enter the same resource.
- Note that resource value options are human-readable labels for a variety of instances of rdfs:Class, not the IRIs for these.
- *back to [top](#element-reference)*
                                
### optional_class
- To provide catalogers the option to assign an optional class the the resource which the template will describe, enter a class IRI as text content for the `optional_class` element.
- *optional*
                
*back to [top](#element-reference)*
        
### format
-
- *back to [top](#element-reference)*
                                
### user
-
- *back to [top](#element-reference)*
                                
### author

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            

## ELEMENT DETAILS - PROP_SET

### prop_set
- Root element of the `prop_set_[...].xml` instance
- No text content; contains multiple `prop` elements
- *back to [top](#element-reference)*
        
### prop
- No text content
- *back to [top](#element-reference)*
        
### \@localid_prop
- This attribute is used to store local identifiers for properties used in application profiles, and for sets of implementation information for a given property.
- Do not enter local identifiers when editing prop_set instances.
- Local identifiers for properties will be generated by the stylesheets which create prop_set instances from external sources.
- To create a local identifier for a new set of implementation information (implementation_set), use the 002_localid_implementation_set.xsl stylesheet.
- Instructions for doing this are included in the sinopia_maps wiki, available at https://github.com/uwlib-cams/sinopia_maps/wiki .
- *back to [top](#element-reference)*
                                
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
                            
### \@iri

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### prop_label

- **ERROR** - NO MATCH, given schema name
                
### \@xml:lang
- `xml:lang` attribute values: RDF language tags will be pulled from prop_sets as-is, so lang tags should be taken from the IANA Language Subtag Registry.
- For English-language text (for example, when providing) default literal values) use "en".
- For literal values without linguistic content (for example, when providing a default date or numeric value), use "zxx", or use the language_suppressed element.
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
                            
### implementation_set
- Each implementation set can be used to store a single set of details for using the given property in Sinopia.
- These details can include specifications for whether the property template should prompt entry of a literal vs. an IRI, whether it is repeatable, and so forth.
- Each such setting is recorded in an element within the implementation set.
- The same implementation set--that is, the same details for implementing a property--can be used in multiple resource templates.
- *back to [top](#element-reference)*
                                
### resource
- Elements with this type are used in multiple places in both `prop_set` instances and in brief resource-template descriptions in `sinopia_maps.xml`.
- When creating a new resource-template description in `sinopia_maps.xml`, enter the resource which your template should be used to describe.
- When entering an `implementation_set` > `resource` value in `prop_set` instances to output properties to your template, enter the same resource.
- Note that resource value options are human-readable labels for a variety of instances of rdfs:Class, not the IRIs for these.
- *back to [top](#element-reference)*
                                
### format
-
- *back to [top](#element-reference)*
                                
### user
-
- *back to [top](#element-reference)*
                                
### form_order
- The form_order type value determines where this property template will appear in the resource template.
- Enter a decimal value between 0.0 and 1.0--any number of decimal places may be used.
- Property templates with *lower* form_order values will appear before those with *higher* values.
- For example, property templates (by form_order value) would appear in the following order: 0.001, 0.01, 0.5.
- *back to [top](#element-reference)*
                                
### multiple_prop
- Enter the 'multiple_prop' element to create a drop-down property selection in the property template.
- When using the resource template for description, this will allow users to select from among the drop-down properties for use.
- Do not enter any text content in this element; use *either* the `all_subprops` subelement, or one or more `property_selection` subelements to specify which properties should be made available in the property template.
- To include all subproperties of the 'prop' element property in the drop-down, enter the `multiple_prop` > 'all_subprops' child element with text content 'true'.
- To select specific properties to include in the drop-down, use one or more 'property_selection' elements (as many as needed) to provide property IRIs and labels.
- *back to [top](#element-reference)*
                                
### all_subprops
- When the `multiple_prop` > `all_subprops` element is entered, all properties existing the source document which are subproperties of the `prop` element's property will be output as options in the property template.
- [! NOTE 2022-05-13] Tthe `all_subprops` element may only be used in RDA Registry prop_set instances.
- *back to [top](#element-reference)*
        
### property_selection
- Enter the full, non-prefixed property IRI as the content of the 'property_iri' attribute.
- Enter a property label as the text content of the 'property' element.
- *back to [top](#element-reference)*
                                
### remark_url

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### remark
- Use this element to enter the literal value or text string which should appear in the resource template as a default value, label, etc.
- *back to [top](#element-reference)*
                                
### language_suppressed
- To indicate that any value provided for a given property template will not have linguistic content, enter the `language_suppressed` element with value 'true' or '1'.
- *back to [top](#element-reference)*
        
### required
- To indicate that a value must be provided for a given property template, enter the `required` element with value 'true' or '1'.
- *back to [top](#element-reference)*
        
### repeatable
- To indicate that a multiple values may be entered for a given property template, enter the `repeatable` element with value 'true' or '1'.
- *back to [top](#element-reference)*
                                
### \@ordered
- To indicate that the order of multiple values for a repeatable property should be preserved, use the `ordered` attribute with value 'true' or '1'.
- *back to [top](#element-reference)*
        
### literal_pt

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### date_default

- **ERROR** - NO MATCH, given schema name
                
### userId_default

- **ERROR** - NO MATCH, given schema name
                
### default_literal
- Use this element to enter the literal value or text string which should appear in the resource template as a default value, label, etc.
- *back to [top](#element-reference)*
                                
### validation_datatype

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### validation_regex

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### uri_pt

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### default_uri

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### default_uri_label
- Use this element to enter the literal value or text string which should appear in the resource template as a default value, label, etc.
- *back to [top](#element-reference)*
                                
### lookup_pt

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### authorities

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### authority_urn

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### lookup_default_iri

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### lookup_default_iri_label
- Use this element to enter the literal value or text string which should appear in the resource template as a default value, label, etc.
- *back to [top](#element-reference)*
                                
### nested_resource_pt

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            
### rt_id

- *schema annotations currently under construction*
- *back to [top](#element-reference)*
                            