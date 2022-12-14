# Resource template IDs
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

The first step in authoring a Sinopia resource template is to add the resource template ID to [sinopia_maps.xml](https://github.com/uwlib-cams/sinopia_maps/blob/main/xml/sinopia_maps.xml).

Each Sinopia resource template has an ID (RT ID). Sinopia resource templates are RDF resources of `rdf:type` `<http://sinopia.io/vocabulary/ResourceTemplate>`, and these IDs are part of the IRI for each resource.
For resource templates created using this workflow, these RT IDs provide some information about the template, and are structured in Sinopia as follows:

```
UWSINOPIA:[institution]:[resource]:[format]:[user]
```

![Resource template IDs as shown in the Sinopia Linked Data Editor](images/rt_ids_in_sinopia.png)

## Resource template ID components

### `UWSINOPIA`
- Identifies templates authored using [map_storage](https://github.com/uwlib-cams/map_storage) > `prop_set` instances and [sinopia_maps](https://github.com/uwlib-cams/sinopia_maps) transformation tools
- Required for all templates created using this workflow

### Institution
- The institution at which the resource template will be used
- For templates created by University of Washington staff, use `WAU`
- For templates created by staff at other institutions, [request](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=xsd&template=new-rt-id.md&title=new+RT+ID+-+requesting+schema+updates) that your new value for the RT ID > institution be added to options in the schema

### Resource
- A label in English for the type of resource which template may be used to describe
- Examples include instances of `rdfs:Class` such as RDA Works, RDA Expressions, RDA Manifestations, and RDA Items
- These labels are not taken from source vocabularies, rather they are intended to clearly identify the class which a given template may be used to describe
- These are constructed as follows:
```
[preferred ontology/vocabulary prefix - lowercase][rdfs:label (en) for class - capitalize]
```
- For example:
  - `rdaWork`
  - `rdaExpression`
  - `rdaNomen`
- For templates to describe resources other than one of the [RDA entities](https://www.rdaregistry.info/Elements/c/), [request](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=xsd&template=new-rt-id.md&title=new+RT+ID+-+requesting+schema+updates) that your new value for the RT ID > resource component be added to options in the schema, ensuring that it is constructed as follows:
```
[preferred ontology/vocabulary prefix - lowercase][rdfs:label (en) for class - capitalize]
```

### Format
- A specific format which the template has been designed to describe
- Examples include monographs (use `monograph`), maps, or electronic thesis or dissertations
- RT ID > format may also be used to identify `standalone` templates, which when used for description will result in the minting and assignment of a new Sinopia IRI, or `nested` templates, which when used for description will result in the creation of statements on a blank node inside the standalone template from which the nested template is referenced
- In some cases, this information may not be applicable (use `na`)
- When authoring a template for a format not yet covered in [sinopia_maps.xml](https://github.com/uwlib-cams/sinopia_maps/blob/main/xml/sinopia_maps.xml), [request](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=xsd&template=new-rt-id.md&title=new+RT+ID+-+requesting+schema+updates) that your new value for the RT ID > format be added to options in the schema

### User
- The user or user group which will use the template
- This may be a departmental or other organizational unit name
- University of Washington Libraries Cataloging and Metadata Services staff, use `CAMS`
- For templates authored by new users, [request](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=xsd&template=new-rt-id.md&title=new+RT+ID+-+requesting+schema+updates) that your new value for the RT ID > user be added to options in the schema

## Adding the RT ID to sinopia_maps.xml

Before it can appear in a resource template, each resource-template ID (RT ID) must be recorded in the sinopia_maps > [sinopia_maps.xml](https://github.com/uwlib-cams/sinopia_maps/blob/main/xml/sinopia_maps.xml) instance for use:

```
<sinopia_maps xmlns="https://uwlib-cams.github.io/sinopia_maps/xsd/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="https://uwlib-cams.github.io/sinopia_maps/xsd/ https://uwlib-cams.github.io/sinopia_maps/xsd/sinopia_maps.xsd">
    <rts>
        <rt>
            <institution>WAU</institution>
            <resource>rdaWork</resource>
            <format>monograph</format>
            <user>CAMS</user>
            <author>UW CAMS - ries07@uw.edu</author>
        </rt>
        [...]
    </rts>
</sinopia_maps>
```

Each component of a resource-template ID (RT ID) also appears many times in the `prop_set` instances from which it draws properties for use (see [Configuring property templates for your resource template using the RT ID](#configuring-property-templates-for-your-resource-template-using-the-rt-id) below).  

**NOTE**: *Authoring a new template will require the addition of the new RT ID to  [sinopia_maps validation schemas](https://github.com/uwlib-cams/sinopia_maps/tree/main/xsd); to request this, submit an [issue request](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=xsd&template=new-rt-id.md&title=new+RT+ID+-+requesting+schema+updates) detailing the RT ID which will be used (further details just below).*

### Configuring property templates for your resource template using the RT ID
To create a resource template, you'll find each property you want to use to describe the [given class of resource](#resource) in a map_storage > prop_set instance and set it up as a property template in your resource template (specify cardinality, value type, etc., as described in subsequent sections). The first step in this process is to create an `implementation_set` element within property's `prop` element, and mark this implementation for output to your template.

#### Authoring a new implementation_set
`prop_set` instances store [a minimal amount of information about externally-published properties](https://github.com/uwlib-cams/sinopia_maps/wiki/author_04_find_prop_set#published-property-information-which-is-reproduced-in-prop_set-instances). A property (`prop_set` > `prop` element) which has not yet been implemented for use in *any* resource template will look something like the following:
```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
   </prop>
```
The first step in implementing this property in your resource template is creating a `prop` > `sinopia` element and child elements. Oxygen autocomplete may be used to generate many of the needed elements, resulting in something like this:
```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
      <sinopia>
         <uwsinopia:implementation_set localid_implementation_set="">
            <uwsinopia:institution></uwsinopia:institution>
            <uwsinopia:resource></uwsinopia:resource>
            <uwsinopia:format></uwsinopia:format>
            <uwsinopia:user></uwsinopia:user>
            <uwsinopia:form_order></uwsinopia:form_order>
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```
To use this property in your template enter each component of the RT ID in `implementation_set` child elements:
```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
      <sinopia>
         <uwsinopia:implementation_set localid_implementation_set="">
            <uwsinopia:institution>WAU</uwsinopia:institution>
            <uwsinopia:resource>rdaWork</uwsinopia:resource>
            <uwsinopia:format>monograph</uwsinopia:format>
            <uwsinopia:user>CAMS</uwsinopia:user>
            <uwsinopia:form_order></uwsinopia:form_order>
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```
Doing this allows sinopia_maps transformation code to match on and output this property implementation for use in your resource template.

#### Using an existing implementation_set in your template
In some cases you may wish to implement a property in your template with the same configuration (cardinality, value type, etc.) used in another template. In such a case, simply add the components of your RT ID to the `implementation_set`:
```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
      <sinopia>
         <uwsinopia:implementation_set localid_implementation_set="">
            <uwsinopia:institution>WAU</uwsinopia:institution>
            <uwsinopia:resource>rdaWork</uwsinopia:resource>
            <uwsinopia:format>monograph</uwsinopia:format>
            <uwsinopia:format>graphic</uwsinopia:format>
            <uwsinopia:user>CAMS</uwsinopia:user>
            <uwsinopia:form_order></uwsinopia:form_order>
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```
Note that many components of your RT ID may already be present. You do not need to enter these again to facilitate matching and output of the property to your template.

## *NEXT*
... [find the property set or sets containing the properties you need](author_04_find_prop_set)
