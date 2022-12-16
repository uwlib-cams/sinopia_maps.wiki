# Entering top-level information for the property in your resource template
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

The configuration info in the `sinopia` element tells `sinopia_map`'s transformation code to include that property in your resource template. Other implementation info is needed to tell the Sinopia platform more details about the property you are using. 

## Implementation info which is not dependent on property template type (expected value type)
- Many configurations for property templates (PTs) in Sinopia are made independently of whether the PT will be set up for input of a literal, or for input of a URI manually, with a lookup, or with use of a nested resource template
- Such configurations include whether the given property will be required or repeatable, where in the resource template (RT) it should appear (in `prop_set` instances, this is specified relatively, not absolutely), what the PT remark text and remark URI should be, and so on
- The `prop_set` elements used to configure these settings are shown below, and further information about these is provided below in the section below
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
**NOTE:** This XML snippet includes all possible child elements of `implementation_set` aside from those dependent on property template (PT) type; *configurations may not include all elements shown here*

## Entering configuration info
⚠️ *`institution`, `resource`, `format`, and `user` values are required*
### Enter information needed to output the `prop` > `implementation_set` to your RT
```
<uwsinopia:institution>[value]</uwsinopia:institution>
<uwsinopia:resource>[value]</uwsinopia:resource>
<uwsinopia:format>[value]</uwsinopia:format>
<uwsinopia:user>[value]</uwsinopia:user>
```
- `implementation_set` elements may be reused in more than one RT, for example when there is little need to customize settings for use in describing different resources and formats
- When reusing an `implementation_set` confirm that each component of your [resource template ID](author_03_rt_ids) is present, adding any missing components.
For details on adding configuration info, see [adding properties to RTs](author_05_adding_properties_to_RTs).

### Enter a `form_order` value
⚠️ *`form_order` values are required*

```
<uwsinopia:form_order>[value]</uwsinopia:form_order>
```
- Enter a form order value as a decimal [between 0.0 and 1.0](https://github.com/uwlib-cams/sinopia_maps/blob/bb4770684a1326a8aac532bbb660237a6f5d4297/xsd/uwsinopia.xsd#L90-L93)
- Smaller numbers appear closer to the top of a resource template, larger numbers closer to the bottom
- You may use as many decimal places as needed; this allows some granularity in ordering properties in an RT

### Enter multiple-property information if applicable
*The `multiple_prop` element and child elements are optional*

You can either:

- Select additional properties to make available for use in the property template (PT), providing an IRI and label for each (OPTION 1 below), or
- *For RDA Registry properties*, make all subproperties of the given property (the property identified by the `prop` > `prop_iri` and `prop_label` elements) available for use in the PT (OPTION 2 below)

The `multiple_prop` element and child elements are not needed for a single-property PT.

OPTION 1
```
<uwsinopia:multiple_prop>
    <uwsinopia:property_selection property_iri="http://rdaregistry.info/Elements/w/p10058" xml:lang="en">artist agent</uwsinopia:property_selection>
    <uwsinopia:property_selection property_iri="http://rdaregistry.info/Elements/w/P10305" xml:lang="en">casting director agent</uwsinopia:property_selection>
</uwsinopia:multiple_prop>
```

OPTION 2
```
<uwsinopia:multiple_prop>
    <uwsinopia:all_subprops>true</uwsinopia:all_subprops>
</uwsinopia:multiple_prop>
```

### Remark URL
⚠️ *Do not enter a `remark_url` value*
- Remark URLs will be added for all properties output to a given resource template
- These values will be links to the property as it appears in the RDA Toolkit

### Enter a remark
*`remark` values are optional*
- Enter guidance text or other remark on the property template
- Enter a language tag taken from the IANA subtag registry; for English use `en`
- Remarks can be viewed by template users in the Linked Data Editor  

```
<uwsinopia:remark xml:lang="en">Provide a title here</uwsinopia:remark>
```

![A property template remark in Sinopia](images/pt_remark_001.png)

### Enter `language_suppressed` if applicable
*The `language_suppressed` element is optional*

Entering a value of 'true' or '1' here will prevent a language tag from being added to literal values entered when using the RT to create a description.
```
<uwsinopia:language_suppressed>true</uwsinopia:language_suppressed>
```

### Enter `required` if applicable
*The `required` element is optional*  

**NOTE:** that the default for property templates is not required; that is, *if the `required` element is not included in an `implementation_set`, users will not be required to enter a value for the property when using the RT to create a description.*  

Entering a value of 'true' or '1' here will require users to enter a value for the property when using the RT to create a description.
```
<uwsinopia:required>1</uwsinopia:required>
```

### Enter `repeatable` / `@ordered` if applicable
*The `repeatable` element and `@ordered` attribute are optional*  

**NOTE:** that the default for property templates is not repeatable; that is, *if the `repeatable` element is not included in an `implementation_set`, users will not be able to enter multiple values for the property when using the RT to create a description.*

Entering a value of 'true' or '1' here will allow users to enter multiple values for the property when using the RT to create a description
```
<uwsinopia:repeatable>true</uwsinopia:repeatable>
```
and entering `@ordered="true"` or `@ordered="1"` will output an RDF description in which multiple values retain the order in which they were entered.
```
<uwsinopia:repeatable ordered="1">true</uwsinopia:repeatable>
```

## *NEXT*
...entering information specific to the property-template type, one of the four following options:
- [Literal property templates](https://github.com/uwlib-cams/sinopia_maps/wiki/author_06_property_templates#literal_pt)
- [URI property templates](https://github.com/uwlib-cams/sinopia_maps/wiki/author_06_property_templates#uri_pt)
- [Lookup property templates](https://github.com/uwlib-cams/sinopia_maps/wiki/author_06_property_templates#lookup_pt)
- [Nested-resource property templates](https://github.com/uwlib-cams/sinopia_maps/wiki/author_06_property_templates#nested_resource_pt)
