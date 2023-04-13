# Troubleshooting

## [001_output_publish_load.py](https://github.com/uwlib-cams/sinopia_maps/blob/main/py/001_output_publish_load.py)

### Common errors

First [check that you have all the correct dependencies](manage_03_output_publish_load#Requirements)

#### :bangbang: Error: Could not find or load main class net.sf.saxon.Transform :bangbang:

 [Ensure that Saxon is set up correctly](manage_03_output_publish_load#Requirements)

#### :bangbang: Source file does not exist :bangbang:

 Ensure that you are running the script from the sinopia_maps top-level folder

#### :bangbang: Status code 409 :bangbang:

 This status code indicates an unauthorized POST request.
 This can have a few causes:
  - Double-check that you are [getting the JWT from the correct place](manage_03_output_publish_load#finding-the-java-web-token)
  - Check that you are getting the JWT from the correct Sinopia environment
  - Refresh the web page and get the new JWT
