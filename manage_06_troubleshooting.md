# Troubleshooting

## Required repositories and file storage
Ensure local repositories are set up correctly.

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

## [001_output_publish_load.py](https://github.com/uwlib-cams/sinopia_maps/blob/main/py/001_output_publish_load.py)

First [check that you have all the correct dependencies](manage_02_output_publish_load#Requirements).


### *:warning: Error: Could not find or load main class net.sf.saxon.Transform*

 [Ensure that Saxon is set up correctly](manage_02_output_publish_load#Requirements).


### *:warning: Source file does not exist*

 Ensure that you are running the script from the sinopia_maps top-level folder.


### *:warning: Status code 409*

 This status code indicates an unauthorized POST request.
 This can have a few causes:
  - Double-check that you are [getting the JWT from the correct place](manage_02_output_publish_load#finding-the-java-web-token)
  - Check that you are getting the JWT from the correct Sinopia environment
  - Refresh the web page before copying the JWT
