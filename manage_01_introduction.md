# Managing
## Setting up local repositories for running scripts
You'll need to clone the following repositories:

- uwlib-cams/[map_storage](https://github.com/uwlib-cams/map_storage)
- uwlib-cams/[sinopia_maps](https://github.com/uwlib-cams/sinopia_maps)

Both top-level repository directories must be stored at the same location in your file system. That is, they must both be placed in the same folder, at the same level in the file-system hierarchy:
```
[containing folder]
  | ...
  | --- [map_storage repository]
  | --- [sinopia_maps repository]
  | ...
```

## Validating sinopia_maps XML data
### `sinopia_maps.xml` instance
- sinopia_maps.xsd

## For information about the prop_set-to-template workflow, see:
- [Overview of Python scripting to prepare and load RDF resource templates to Sinopia](manage_02_output_publish_load)
- [Notes on the XSLT stylesheets used to generate RDF/XML resource templates from XML prop_set instances](manage_03_rdf_templates)
- [Notes on the XSLT stylesheets used to generate HTML resource templates from XML prop_set instances](manage_04_html_templates)
- [Guide for deleting resource templates](manage_05_deleting_rts)
- [Troubleshooting](manage_06_troubleshooting)

## Very brief wiki documentation guidelines
See webviews.wiki/[github-wiki-style-guide](https://github.com/uwlib-cams/webviews/wiki/github-wiki-style-guide)
