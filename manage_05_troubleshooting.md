# Troubleshooting

## [001_output_publish_load.py](https://github.com/uwlib-cams/sinopia_maps/blob/main/py/001_output_publish_load.py)

# Common errors

[Check that you have all the correct dependencies](manage_03_output_publish_load#Requirements)

:heavy_exclamation_mark: Error: Could not find or load main class net.sf.saxon.Transform

 [Ensure that Saxon is set up correctly](manage_03_output_publish_load#Requirements)

:heavy_exclamation_mark: Source file does not exist

 Ensure that you are running the script from the sinopia_maps top-level folder

:heavy_exclamation_mark: Status code 409

 This status code indicates an unauthorized POST request.
 This can have a few causes:
  - Double-check that you are [getting the JWT from the correct place]()
  - Check that you are getting the JWT from the correct Sinopia Environment
  - Refresh the web page and get the new JWT
