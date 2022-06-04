# RESOURCE TEMPLATE WORKFLOW TESTS, 2022-05
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

## To test (author, output, load, test for description)
*Load for testing in the [Sinopia development environment](https://development.sinopia.io/)*
- [] Resource template (RT) features:
  - [] RT with multiple optional classes
- [] Property template (PT) features:
  - [] Repeatable
  - [] Repeatable and ordered
  - [] Required
- [] PT features by type:
  - [] Literal PTs
    - [] Literal PT with no default
    - [] Literal PT with default
    - [] Literal PT with validation regex
    - [] Literal PT with validation datatype (test each available datatype)
  - [] URI PTs
    - [] With default IRI value with label
    - [] With default IRI value without label
    - [] Without default IRI value
  - [] Lookup PTs
    - [] lookup PT with default IRI value with a label
  - [] Nested-resource PTs
    - [] Nested resource PT with multiple lookup URNs
    - [] Repeatable nested resource PT with multiple lookup URNs
