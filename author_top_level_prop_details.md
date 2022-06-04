# Entering top-level information for the property in your resource template
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

## Implementation info which is not dependent on property template type (expected value type)
- Many configurations for property templates (PTs) in Sinopia are made independently of whether the PT will be set up for input of a literal, or for input of a URI manually, with a lookup, or with use of a nested resource template
- Such configurations include whether the given property will be required or repeatable, where in the resource template (RT) it should appear (in `prop_set` instances, this is specified relatively, not absolutely), what the PT remark text and remark URI should be, and so on
- The `prop_set` elements used to configure these settings are shown below, and further information about these is provided below in the [element details](#element-details) section
```
<prop localid_prop="[value]">
   <prop_iri iri="[value]"/>
   <prop_label xml:lang="en">[value]</prop_label>
   <prop_domain iri="[value]"/>
   <sinopia>
      <uwsinopia:implementation_set localid_implementation_set="">
         <uwsinopia:institution>[value]</uwsinopia:institution>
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

## Entering configuration info
### Enter information needed to output the `prop` > `implementation_set` to your RT
```
<uwsinopia:institution>[value]</uwsinopia:institution>
<uwsinopia:resource>[value]</uwsinopia:resource>
<uwsinopia:format>[value]</uwsinopia:format>
<uwsinopia:user>[value]</uwsinopia:user>
```
- `implementation_set` elements may be reused in more than one RT, for example when there is little need to customize settings for use in describing different resources and formats
- When reusing an `implementation_set` confirm that each component of your [resource template ID](author_rt_ids) is present, adding any missing components
### Enter a `form_order` value
```
<uwsinopia:form_order>[value]</uwsinopia:form_order>
```
- Enter a form order value as a decimal [between 0.0 and 1.0](https://github.com/uwlib-cams/sinopia_maps/blob/bb4770684a1326a8aac532bbb660237a6f5d4297/xsd/uwsinopia.xsd#L90-L93)
- Smaller numbers appear closer to the top of a resource template, larger numbers closer to the bottom
- You may use as many decimal places as needed; this allows some granularity in ordering properties in an RT

### Enter multiple-property information if applicable
🚧

### Remark URL
- Do not enter a remark URL
- Links to the property as it appears in the RDA Toolkit will be added as remark URLs

### Remark
- Enter guidance text or other remark on the property template
- Enter a language tag taken from the IANA subtag registry; for English use `en`
- Remarks can be viewed by template users in the Linked Data Editor
![A property template remark in Sinopia](images/pt_remark_001.png)

### `language_suppressed`
- Entering a value of 'true' or '1' here...
```
<uwsinopia:language_suppressed>[value]</uwsinopia:language_suppressed>
```
...will add the following triple to the PT:
```
<pt_top_level_definition_node> sinopia:hasPropertyAttribute sinopia:languageSuppressed .
```
- This will prevent a language tag from being added to any literal values provided for the PT by a user.

## Element details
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
