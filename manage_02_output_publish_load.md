# Publishing RDF and HTML resource templates and loading to Sinopia platforms

## This is done with [001_output_publish_load.py](https://github.com/uwlib-cams/sinopia_maps/blob/main/py/001_output_publish_load.py)
This script:
- Uses XSLT to retrieve [prop_set information from map_storage](https://github.com/uwlib-cams/map_storage) and output RDF/XML resource templates
- Post-processes the RDF/XML resource templates; getting rid of repeating property IRIs, duplicate triples, and 'agent' and 'collective agent' drop-down property options within each RDF/XML resource template
- Publishes HTML versions of resource templates at [https://uwlib-cams.github.io/sinopia_maps/](https://uwlib-cams.github.io/sinopia_maps/)
- Serializes JSON-LD versions of each RT from the RDF/XML
- Loads resource templates to Sinopia, Sinopia Stage, or Sinopia Development

For more information on how this script works, see [details on 001_output_publish_load.py](#Details-on-001_output_publish_loadpy).

## Requirements
[Ensure local repositories are set up correctly](manage_01_introduction#setting-up-local-repositories-for-running-scripts).

### Dependencies
*[Installing Python packages](https://packaging.python.org/en/latest/tutorials/installing-packages/) may require* `pip` *in place of* `pip3` *for some systems*  
- [Python](https://www.python.org/downloads/) for Windows or WSL (recommend v3.8 or above)
- [`lxml.etree`](https://lxml.de/installation.html#installation)
  - `$ pip3 install lxml`
- [RDFLib](https://rdflib.readthedocs.io/en/stable/gettingstarted.html)
  - `$ pip3 install rdflib`
- Java
  - Windows: [download Java](https://www.java.com/en/download/) and ensure PATH is set up correctly
  - WSL: `$ sudo apt install openjdk-11-jre-headless`
- Saxon processor from [Saxonica](https://www.saxonica.com/welcome/welcome.xml)
  - For further documentation: [Getting started with SaxonJ](https://www.saxonica.com/html/documentation11/about/gettingstarted/gettingstartedjava.html)
  - The free Saxon-HE (Home Edition) is available for download from GitHub - see Saxonica/[Saxon-HE](https://github.com/Saxonica/Saxon-HE/) > [releases](https://github.com/Saxonica/Saxon-HE/releases)
  - The Saxon-HE repository README file provides information about current Saxon releases; we run sinopia_maps and map_storage stylesheets using version 11.5 or higher.
- Create `saxon11` folder in Windows or WSL and extract `SaxonHE11.5J.zip` to folder
  - Take note of the full directory path to this `saxon11` folder
- Test: `$ java -cp {path_to_directory}/saxon-he-{saxon_version}.jar net.sf.saxon.Query -t -qs:"current-date()"` and confirm output appears similar to the following:
```
SaxonJ-HE 11.5 from Saxonica
Java version 11.0.20.1
Analyzing query from {current-date()}
Analysis time: 378.7204 milliseconds
<?xml version="1.0" encoding="UTF-8"?>2023-09-20-07:00Execution time: 64.2685ms
Memory used: 11Mb
```

## Running the script
*Running scripts with certain Python versions may require* `python` *in place of* `python3` *for some systems*  
Run the script from the sinopia_maps top-level folder
```
$ python3 py/001_output_publish_load.py
```

The script requires a few inputs from the user when run:

First you must confirm that the terminal is open in the sinopia_maps top-level directory.

Once this is confirmed, you will be prompted to enter:

1. The full directory path to where the Saxon HE .jar file is stored (e.g. `~/saxon11` or `C:/Users/cpayn/saxon11`)
2. The Saxon HE version number
3. Which Sinopia environment to load to
4. Your username for that Sinopia environment
5. The Java Web Token for the Sinopia environment you will load RTs to

### Finding the Java Web token

Navigate to the Sinopia environment's home page using Firefox.

Right click on the webpage and select 'inspect'.

![finding jwt - inspect webpage](images/finding_jwt_001.png)

This will open a window on the lower half of the webpage.

- Along the top menu of this window, navigate to 'Storage'.
- Along the left side menu open the dropdown 'Local Storage' and then select the website.
- Under 'Key' find the token that ends with '.accessToken' and copy the associated string under 'Value' (highlighted in green).
- This is the JWT, paste it into the terminal when the script prompts you for the Java web token.

![finding jwt - copy access token](images/finding_jwt_002.png)

## Details on 001_output_publish_load.py

### Outputting RDF/XML resource templates

RDF/XML templates are created using Saxon to run [001_01_storage_to_rdfxml.xsl](https://github.com/uwlib-cams/sinopia_maps/blob/main/xsl/001_01_storage_to_rdfxml.xsl).


### Post-processing RDF/XML resource templates

A single property IRI can only appear as the value of `sinopia:hasPropertyUri`
one time in each resource template. If a property IRI appears as value of
`sinopia:hasPropertyUri` more than once in an RT, the post-processing needs to
remove it.

- If the value of the `sinopia:hasPropertyUri` subelement matches the `rdf:Description` element's `rdf:nodeID` attribute value, this property IRI must remain. If it appears multiple times within the same element, the other instances are deleted.
- If the value of the `sinopia:hasPropertyUri` subelement already appears elsewhere in the RT, this subelement gets commented out.
- If the value of `sinopia:hasPropertyUri` already appears within this `rdf:Description` element, commented or not, the other instances of the subelement are deleted.

This ensures that a property IRI only appears one time within a resource template and if it appears in other property templates, it only appears once within each property template as a comment. This is done using two functions: `fix_multi_props()` and `property_template_test()`.

### `fix_multi_props()`

Given a file, this function:
- Iterates through all properties in the RT file
- Finds instances where an RDA property is referenced in multiple property templates
  - If there is a property template specifically for that RDA property, that instance of the property will be given priority.
  - Otherwise, the first instance of that property within the resource template will be given priority.
- Comments out every duplicate RDA property that has not been given priority according to the above rules

This function:
1. Loads the resource template as an LXML tree
2. Iterates through each property template in the resource template
3. Iterates through each `sinopia:hasPropertyUri` subelement in each property template
4. If there is only one `sinopia:hasPropertyUri` subelement, this is _the_ property template for the given property IRI, and should stay as is.
Else, if the property template has more than one `sinopia:hasPropertyUri` subelement, it passes the root element (`rdf:RDF`), current property template node (`rdf:Description`), and current property IRI to the function `property_template_test()`.
It also passes two lists of `sinopia:hasPropertyUri` subelements.
    - `used_propUri_list` stores all property IRIs within the resource template that were not commented out as this function iterates through every property template.
    - `pt_used_propUri_list` stores all property IRIs, commented and uncommented, that were not deleted as this function iterates through every `sinopia:hasPropertyUri` within the current property template.
5. `property_template_test()` returns the array `action[]` with two values. `action[0]` indicates whether a property IRI should be commented out. `action[1]` indicates whether a property IRI should be deleted.
    - if `action[1] = True`, `property_template_test()` has determined that this property IRI already appears within the property template, either as a subelement or as a comment, and therefore the current property IRI should be deleted.
    - if `action[0] = True`, `property_template_test()` has determined that this property IRI already appears elsewhere within the resource template, and the current property IRI should therefore be commented out. An LXML comment object is created, the old element is deleted, and the comment is inserted in the same place the old element used to be.
6. Otherwise if `property_template_test()` returns a value of `False` for both `action[0]` and `action[1]`, it means that this is _the_ property template for the given property IRI (and therefore nothing needs to be commented out here).
9. After all property templates have been iterated through, the edited resource template is written over the existing resource template file.

### `property_template_test()`

This function:
- determines whether a `sinopia:hasPropertyUri` subelement needs to be commented out or deleted
- requires the root element of the LXML tree, the current property template node, the current property IRI, `used_propUri_list`, and `pt_used_propUri_list`
- depends on the consistent formulation of node ID values for each property template node
  - `nodeID` values are generated in [001_03](https://github.com/uwlib-cams/sinopia_maps/blob/main/xsl/001_03_create_ordering.xsl)
- returns the array `action[comment, delete]` with `True` or `False` in each value

This function:
1. Selects the value of `rdf:nodeID` for the current property template
2. Generates the hypothetical value of the `rdf:nodeID` for the property template based on the current property IRI from `sinopia:hasPropertyUri`
3. If the node ID for our current property template matches the hypothetical node ID, then the current property template is _the_ property template for the current property IRI. Therefore, this property IRI will not be commented out, and the function returns a value of `False` in `action[0]`.
4. Otherwise, the function looks for a different property template whose node ID matches our hypothetical ID.
    - If there is no property template whose node ID matches our hypothetical ID, then there is no specific property template for the current property IRI. This confirms that the current property IRI does not match the `rdf:nodeID` of a different property template. This property IRI will not be commented out, and the function returns a value of `False` in `action[0]`.
    - Otherwise, there _is_ a property template for the current property IRI elsewhere in the property template, meaning that the current property IRI should be commented out, and the function returns a value of `True` in `action[0]`.
5. If the property IRI already exists in `pt_used_propUri_list`, this property IRI has already appeared, commented or uncommented, within this property template. This property IRI will be deleted, and the function returns a value of `True` in `action[1]`
6. If the property IRI already exists in `used_propUri_list`, this property IRI has already appeared within this resource template. This property IRI will be commented out, and the function returns a value of `True` in `action[0]`

### `fix_duplicate_triples()`

There are also instances where duplicate `rdf:Description` elements appear that only contain an `rdfs:label` subelement. These are deleted using the function `fix_duplicate_triples()`.

### `filter_agents()`

'Agent' and 'Collective Agent' properties are not used in basic cataloging, and are not options in property templates that offer multiple properties. `filter_agents()` removes instances of properties with labels containing 'agent' or 'collective agent' from property templates with drop-down property selection. This prevents 'agent' and 'collective agent' properties from appearing as options within published resource templates.

### Outputting RDF/XML resource templates

HTML templates are created using Saxon to run [004_01_storage_to_html.xsl](https://github.com/uwlib-cams/sinopia_maps/blob/main/xsl/004_01_storage_to_html.xsl).
These are published at [https://uwlib-cams.github.io/sinopia_maps/](https://uwlib-cams.github.io/sinopia_maps/).


### Serializing JSON-LD versions and uploading RTs to Sinopia environments

- The RDFLib library is used to create a graph of RDF triples from the RDF/XML RT files.
- The IRIs within the triples are corrected to match the Sinopia platform that the RTs are being uploaded to.
- The corrected graph is serialized as JSON-LD and saved to the top-level of [sinopia_maps](https://github.com/uwlib-cams/sinopia_maps).
- These JSON-LD files are then read as strings and Sinopia admin metadata is added to each string.
- This JSON-LD content with Sinopia admin metadata is posted to the Sinopia environment and returns a status code.

### *[Status codes:](https://www.rfc-editor.org/rfc/rfc9110.html#name-overview-of-status-codes)*

_2xx SUCCESSFUL_

    200 = OK, request has succeeded
    201 = Created, request has been fulfilled and has resulted in one or more new resources being created
    204 = No Content success (deleted)

_4xx CLIENT ERROR_

    400 = Bad Request
    401 = Unauthorized
    404 = Not Found


*For common issues you may encounter running the code see [manage_06_troubleshooting](manage_06_troubleshooting#001_output_publish_loadpy)*


### Additional resources

- [Getting started with SaxonJ](https://www.saxonica.com/html/documentation11/about/gettingstarted/gettingstartedjava.html)
- [lxml XML toolkit](https://lxml.de/)
- [Python OS module](https://docs.python.org/3/library/os.html)
- [RDFLib](https://rdflib.readthedocs.io/en/stable/)
- [Datetime module](https://docs.python.org/3/library/datetime.html)
- [JSON module](https://docs.python.org/3/library/json.html)
- [Python OS module](https://docs.python.org/3/library/os.html)
- [Requests library](https://requests.readthedocs.io/en/latest/)
- [Textwrap module](https://docs.python.org/3/library/textwrap.html)
