# Entering information for literal property templates
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

```
<uwsinopia:literal_pt>
    <uwsinopia:date_default>[value]</uwsinopia:date_default>
    <uwsinopia:userId_default>[value]</uwsinopia:userId_default>
    <uwsinopia:default_literal xml:lang="[value]">[value]</uwsinopia:default_literal>
    <uwsinopia:validation_datatype>
        <uwsinopia:validation_datatype>[value]</uwsinopia:validation_datatype>
    </uwsinopia:validation_datatype>
    <uwsinopia:validation_regex>[value]</uwsinopia:validation_regex>
</uwsinopia:literal_pt>
```
**NOTE:** This XML snippet includes all possible child elements of `literal_pt`, *property template (PT) configurations will not include all elements shown here*

## Enter `date_default` if applicable

_The `date_default` element is optional; cannot be used with `userId_default`_

Entering a value of 'true' here...

```
<uwsinopia:date_default>true</uwsinopia:date_default>
```

...will set the default value for this property to the current date at time of cataloging in Sinopia.

## Enter `userId_default` if applicable

_The `userId_default` element is optional; cannot be used with `date_default`_

Entering a value of 'true' here...

```
<uwsinopia:userId_default>[value]</uwsinopia:userId_default>
```

... will set the default value for this property template to the current cataloger's Sinopia user ID at time of cataloging in Sinopia.

## Enter `default_literal` if applicable

_The `default_literal` element is optional_

- Enter desired default value for this property as a string
- Enter a language tag taken from the IANA subtag registry; for English use `en`

```
<uwsinopia:default_literal xml:lang="en">Latin</uwsinopia:default_literal>
```

## Enter `validation_datatype` information if applicable

_The `validation_datatype` element and child elements are optional; cannot be used with `validation_regex`_

Enter a datatype that the property value must conform to.

```
<uwsinopia:validation_datatype>
    <uwsinopia:validation_datatype>[value]</uwsinopia:validation_datatype>
</uwsinopia:validation_datatype>
```

## Enter `validation_regex` information if applicable

_The `validation_regex` element and child elements are optional; cannot be used with `validation_datatype`_

Enter a regular expression that the property value must conform to.

```
<uwsinopia:validation_regex>[value]</uwsinopia:validation_regex>
```