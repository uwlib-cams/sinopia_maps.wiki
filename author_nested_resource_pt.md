# Entering information for nested-resource property templates
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

```
<uwsinopia:nested_resource_pt>
    <uwsinopia:rt_id>[value]</uwsinopia:rt_id>
</uwsinopia:nested_resource_pt>
```

## Enter nested resource information

Requires at least one instance of the `rt_id` element.

Value of `rt_id` will be a label referring to an authority made available through Sinopia's Questioning Authority (QA) service. [Click here for a list of all currently available authorities.](https://github.com/LD4P/sinopia_editor/blob/main/static/authorityConfig.json)

```
<uwsinopia:nested_resource_pt>
    <uwsinopia:rt_id>LOC all names (QA)</uwsinopia:rt_id>
    <uwsinopia:rt_id>LOC all subjects (QA)</uwsinopia:rt_id>
</uwsinopia:nested_resource_pt>
```