# Entering information for nested-resource property templates
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

```
<uwsinopia:nested_resource_pt>
    <uwsinopia:rt_id>[value]</uwsinopia:rt_id>
</uwsinopia:nested_resource_pt>
```

## Enter nested resource information

⚠️ _Requires at least one instance of the `rt_id` element._

Value of `rt_id` will be the ID for another Sinopia resource template.

```
<uwsinopia:nested_resource_pt>
    <uwsinopia:rt_id>UWSINOPIA:WAU:rdaAgent:na:CAMS</uwsinopia:rt_id>
</uwsinopia:nested_resource_pt>
```

⚠️ Note: when loading resource templates into Sinopia, a referenced RT must be loaded _before_ the RT that references it. For example, if RT A contains a nested resource property template that references RT B, RT B must be loaded before R A.