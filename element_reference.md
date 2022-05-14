
# ELEMENT REFERENCE
...
            
## multiple_prop element
        
- The 'multiple_prop' element is used to create a drop-down property list in the property template.
- When using the resource template, users can select from among the drop-down properties for use.
- To include all subproperties of the 'prop' element property in the drop-down, use the 'multiple_prop' > 'all_subprops' child element, and enter the value 'true'.
- To select properties to include in the drop-down, use 'property' elements (as many as needed) to provide property IRIs and labels.
## property element
        
- Enter a property label as the text content of the 'property' element.
- Enter the full, non-prefixed property IRI as the content of the 'property_iri' attribute.