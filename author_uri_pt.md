# Entering information for URI property templates
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*


```
<uwsinopia:uri_pt>
        <uwsinopia:default_uri iri="[value]"/>
        <uwsinopia:default_uri_label xml:lang="[value]">[value]</uwsinopia:default_uri_label>
</uwsinopia:uri_pt>
```
**NOTE:** This XML snippet includes all possible child elements of `uri_pt`, *property template (PT) configurations may not include all elements shown here*

## Enter default IRI information if applicable

_The `default_iri` and `default_iri_label` elements are optional_

### `default_uri`

Enter the default IRI as a value of attribute `@iri`.

```
<uwsinopia:default_uri iri="http://id.loc.gov/vocabulary/mscript/a"/>
```

### `default_uri_label`

- Enter the appropraite label for the default IRI
- Enter a language tag taken from the IANA subtag registry; for English use `en`

```
<uwsinopia:default_uri_label xml:lang="en">Latin</uwsinopia:default_uri_label>
```