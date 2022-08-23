# Entering information for lookup property templates
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

```
<uwsinopia:lookup_pt>
    <uwsinopia:authorities>
        <uwsinopia:authority_urn>[value]</uwsinopia:authority_urn>
    </uwsinopia:authorities>
    <uwsinopia:lookup_default_iri iri="[value]"/>
    <uwsinopia:lookup_default_iri_label xml:lang="[value]">[value]</uwsinopia:lookup_default_iri_label>
</uwsinopia:lookup_pt>
```
**NOTE:** This XML snippet includes all possible child elements of `lookup_pt`, *property template (PT) configurations may not include all elements shown here*

## Enter `authorities` information

⚠️ _Required for lookup property templates_

Requires at least one instance of the `authority_urn` element.

Value of `authority_urn` will be a URN referring to an authority made available through Sinopia's Questioning Authority (QA) service. [Click here for a list of all currently available authorities.](https://github.com/LD4P/sinopia_editor/blob/main/static/authorityConfig.json)

```
<uwsinopia:authorities>
    <uwsinopia:authority_urn>LOC all names (QA)</uwsinopia:rt_id>
    <uwsinopia:authority_urn>LOC all subjects (QA)</uwsinopia:rt_id>
</uwsinopia:authorities>
```

## Enter default IRI information if applicable

_The `lookup_default_iri` and `lookup_default_iri_label` elements are optional_

### `lookup_default_iri`

Enter the default IRI as a value of attribute `@iri`.

```
<uwsinopia:lookup_default_iri iri="http://id.loc.gov/vocabulary/mscript/a"/>
```

### `lookup_default_iri_label`

- Enter the appropraite label for the default IRI
- Enter a language tag taken from the IANA subtag registry; for English use `en`

```
<uwsinopia:lookup_default_iri_label xml:lang="en">Latin</uwsinopia:lookup_default_iri_label>
```