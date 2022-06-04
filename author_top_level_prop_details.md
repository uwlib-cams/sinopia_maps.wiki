# Entering top-level information for the property in your resource template
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

```
<prop localid_prop="[value]">
   <prop_iri iri="[value]"/>
   <prop_label xml:lang="en">[value]</prop_label>
   <prop_domain iri="[value]"/>
   <sinopia>
      <uwsinopia:implementation_set localid_implementation_set="">
         <uwsinopia:resource>[value]</uwsinopia:resource>
         <uwsinopia:format>[value]</uwsinopia:format>
         <uwsinopia:user>[value]</uwsinopia:user>
         <uwsinopia:form_order>[value]</uwsinopia:form_order>
         <uwsinopia:multiple_prop>[value]</uwsinopia:multiple_prop>
         <uwsinopia:remark_url iri="[value]"/>
         <uwsinopia:remark xml:lang="[value]">[value]</uwsinopia:remark>
         <uwsinopia:language_suppressed>[value]</uwsinopia:language_suppressed>
         <uwsinopia:required>[value]</uwsinopia:required>
         <uwsinopia:repeatable ordered="[value]">[value]</uwsinopia:repeatable>
         [...]
      </uwsinopia:implementation_set>
   </sinopia>
</prop>
```

...
default is optional and not repeatable
you can use 'true'/'false' *or* '1'/'0'
add localids for props - see notes for more details  
combining props from multiple sets  
entering a remark for your PT

## *NEXT*
...entering information specific to the property-template type, one of the four following options:
- [Literal property templates](author_literal_pt)
- [URI property templates](author_uri_pt)
- [Lookup property templates](author_lookup_pt)
- [Nested-resource property templates](author_nested_resource_pt)
