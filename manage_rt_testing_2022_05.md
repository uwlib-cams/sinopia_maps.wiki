# RESOURCE TEMPLATE WORKFLOW TESTS, 2022-05
> 🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)*

## To test (author, output, load, test for description)
- Resource template (RT) features:
    - RT with multiple optional classes
- Property template (PT) features:
    - Repeatable
    - Repeatable and ordered
    - Required
- PT features by type:
  - Literal PTs - RDA properties
      - Literal PT with no default
      - Literal PT with default
      - Literal PT with validation regex
      - Literal PT with validation datatype (test each available datatype)
  - Literal PTs - UW RDA Extension properties
      - Literal PT with no default
      - Literal PT with default
      - Literal PT with validation regex
      - Literal PT with validation datatype (test each available datatype)
  - URI PTs - RDA properties
      - With default IRI value with label
      - With default IRI value without label
      - Without default IRI value
  - URI PTs - UW RDA Extension properties
      - With default IRI value with label
      - With default IRI value without label
      - Without default IRI value
  - Lookup PTs - RDA properties
      - lookup PT with default IRI value with a label
  - Lookup PTs - UW RDA Extension properties
      - lookup PT with default IRI value with a label
  - Nested-resource PTs - RDA properties
      - Nested resource PT with multiple lookup URNs
      - Repeatable nested resource PT with multiple lookup URNs
  - Nested-resource PTs - UW RDA Extension properties
      - Nested resource PT with multiple lookup URNs
      - Repeatable nested resource PT with multiple lookup URNs


