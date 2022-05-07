# Clone required repositories
🚧🚧🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)* 🚧🚧🚧

## Required repositories
You'll need to clone the following repositories to author Sinopia

- uwlib-cams/[map_storage](https://github.com/uwlib-cams/map_storage)
- uwlib-cams/[sinopia_maps](https://github.com/uwlib-cams/sinopia_maps/wiki)

[Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) means to create a local copy of the repository files on your computer. You'll work in this local copy and then sync between the two locations.

It's very important that both of these repository files are placed side-by-side in your computers file system. That is, they must both be placed in the same folder, at the same level in the file-system hierarchy:
```
[containing folder]
  | ...
  | --- [map_storage repository]
  | --- [sinopia_maps repository]
  | ...
```
Other files may also exist in the same folder.

## GitHub details
You'll need to know how to effectively sync your work with a remote repository in order to author RTs using this workflow. Additionally, whichever tool(s) you use to interact with GitHub will need to be configured so that you can push changes to the uwlib-cams repositories, which are secured using single-sign on / UW NetID authentication.  

☝️ *MORE INFORMATION ON THE WAY*  

University of Washington Libraries RT authors will have the opportunity to participate in hands-on work sessions where everyone can get up and running with contributing to SSO-secured repositories. Contact [Benjamin Riesenberg](mailto:ries07@uw.edu) for more information. Links to more information about contributing to these repositories will be posted here as available.

## Workspaces
You'll need to work with files in both of these repositories as you create resource templates:
- When creating a resource template (RT) ID, you'll enter the required information in your local copy of the [sinopia_maps](https://github.com/uwlib-cams/sinopia_maps) repository's [sinopia_maps.xml](https://github.com/uwlib-cams/sinopia_maps/blob/main/xml/sinopia_maps.xml) instance. See [authoring_rt_ids](authoring_rt_ids) for more details.
- When authoring RTs, you'll work with files in your local copy of the [map_storage](https://github.com/uwlib-cams/map_storage) repository.
  - To create most RDA/RDF templates, you'll most likely work in one `prop_set` instance.
  - For example, to create a resource template for describing RDA Manifestations, you'll likely do all your work in your local copy of [prop_set_rdam_p30k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdam_p30k.xml) instance which includes the set of RDA Registry properties which have `rdfs:domain <http://rdaregistry.info/Elements/c/C10007>` (properties with domain RDA Manifestation). See [authoring_find_prop_set](authoring_find_prop_set) and [authoring_top_level_prop_details](authoring_top_level_prop_details) for more information.
  - Properties from multiple `prop_set` instances may also be combined in a single resource template. See [authoring_top_level_prop_details](authoring_top_level_prop_details) for more information.

## *NEXT*
... [create or confirm your resource template ID](authoring_rt_ids)
