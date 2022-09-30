# 003_edit_and_load_RTs.py

This script...
- Transforms [property sets](https://github.com/uwlib-cams/map_storage) into Sinopia resource templates
- Makes some edits to those resource templates, including...
  - Replaces canonical RDA property URIs with RDA datatype and object URIs, where applicable
  - Comments out duplicate instances of RDA property URIs
- Loads those resource templates into Sinopia

## Prerequisites

- [`lxml.etree`](https://lxml.de/installation.html#installation)
  - `$ pip3 install lxml`
- [RDFLib](https://rdflib.readthedocs.io/en/stable/gettingstarted.html)
  - `$ pip3 install rdflib`
- Java
  - `$ sudo apt install openjdk-11-jre-headless`
- [Saxon](https://urldefense.com/v3/__https://sourceforge.net/projects/saxon/files/__;!!K-Hz7m0Vt54!hNV4NO-ubtIv9Td5e7MCCwuY_LqHZ0BbYe_KJHUm4MPNqhiBPM0ZUvLd3UeDvx_ExGbxWaARvi9yOd4$)
  - For further documentation: [Getting started with SaxonJ](https://www.saxonica.com/html/documentation11/about/gettingstarted/gettingstartedjava.html)
  - `Saxon-HE` > `11` > `Java` > `SaxonHE11.1J.zip`
    - _Note: choose the highest version number of Saxon. SaxonJ-HE 11.1 was the highest version at time of installation (September 2022)._ 
  - Create `saxon11` folder in WSL and extract `SaxonHE11.1J.zip` to folder
    - e.g. `\\wsl$\Ubuntu\home\`[user]`\saxon11`
  - Test: `$ java -cp ~/saxon11/saxon-he-11.1.jar net.sf.saxon.Query -t -qs:"current-date()"`
  - Results:
```
SaxonJ-HE 11.1 from Saxonica
Java version 11.0.16
Analyzing query from {current-date()}
Analysis time: 201.4221 milliseconds
<?xml version="1.0" encoding="UTF-8"?>2022-09-13-07:00Execution time: 31.4952ms
Memory used: 11Mb
```

## Running the script

```
$ python3 003_edit_and_load_RTs.py
```

This script...

- Runs Saxon from the command line to transform property sets using [`001` stylesheets](https://github.com/uwlib-cams/sinopia_maps/tree/main/xsl).
- Outputs test resource templates or non-test resource templates based on user input.
- Executes [`replace_canonical_props.py`](#replace_canonical_propspy).
- Executes [`fix_multi_props.py`](#fix_multi_propspy).
- Executes [`batch_load_RTs.py`](#batch_load_RTspy).

## `functions`

This folder contains the following scripts, which are run from within `003_edit_and_load_RTs.py`. They can also be run independently.

### `replace_canonical_props.py`

This script...

- Creates a list of all RDA object property and datatype property URIs.
- Iterates through all resource templates in the top-level folder.
- Finds instances of canonical RDA property URIs.
- Determines the [property type](https://sinopia.io/vocabulary/hasPropertyType) for the property template containing the canonical URI.
  - If the property type is a [URI](http://sinopia.io/vocabulary/propertyType/uri) and the property template does _not_ reference [lookup attributes](https://sinopia.io/vocabulary/hasLookupAttributes), the canonical URI will be replaced with an object URI.
  - If the property type is a [nested resource](http://sinopia.io/vocabulary/propertyType/resource), the canonical URI will be replaced with an object URI.
  - If the property type is a [literal](http://sinopia.io/vocabulary/propertyType/literal), the canonical URI will be replaced with a datatype URI.
  - Otherwise, the canonical URI will stay the same.
  - The canonical URI will also stay the same if the desired object or datatype URI does not exist.

#### Documentation

- [Getting started with SaxonJ](https://www.saxonica.com/html/documentation11/about/gettingstarted/gettingstartedjava.html)
- [lxml XML toolkit](https://lxml.de/)
- [The ElementTree XML API](https://docs.python.org/3/library/xml.etree.elementtree.html)
- [Python OS module](https://docs.python.org/3/library/os.html)
- [RDFLib](https://rdflib.readthedocs.io/en/stable/)
- [Python regular expressions module](https://docs.python.org/3/library/re.html)

### `fix_multi_props.py`

This script...

- Iterates through all resource templates in the top-level folder.
- Finds instances where an RDA property is referenced in multiple property templates.
  - If there is a property template specifically for that RDA property, that instance of the property will be given priority.
  - Otherwise, the first instance of that property within the resource template will be given priority.
- Comments out every duplicate RDA property that has not been given priority according to the above rules.

#### Documentation

- [lxml XML toolkit](https://lxml.de/)
- [The ElementTree XML API](https://docs.python.org/3/library/xml.etree.elementtree.html)
- [Python OS module](https://docs.python.org/3/library/os.html)

#### Notes

- The function [property_template_test](https://github.com/uwlib-cams/sinopia_maps/blob/778ec1dbed2489669a491429f736e6d0ad4739b5/py/functions/fix_multi_props.py#L66) depends on the consistent formulation of node ID values for each property template node.
  - [Example](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/UWSINOPIA_WAU_rdaWork_monograph_CAMS.rdf#L17)
  - These values are generated in [001_03](https://github.com/uwlib-cams/sinopia_maps/blob/main/xsl/001_03_create_ordering.xsl) in [lines 39-50 and 53](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/xsl/001_03_create_ordering.xsl#L39-L53).

#### Detailed description of how it works

1. Create list of all resource templates in repository.
2. For each resource template in list, run function fix_multi_props.

##### `fix_multi_props` function

1. Load resource template as an LXML tree.
2. Iterate through each property template in resource template.
3. Iterate through each `sinopia:hasPropertyUri` in property template.
4. Pass root element (`rdf:RDF`), current property template node (`rdf:Description`), and current property IRI to function property_template_test.
5. If property_template_test returns a value of `True`, the current property IRI falls into case one, and should therefore be commented out. An LXML comment object is created, the old element is deleted, and the comment is inserted in the same place the old element used to be.
6. Otherwise if property_template_test returns a value of `False`, it means either that this is _the_ property template for the given property IRI (and therefore nothing needs to be commented out here), or that this is an instance of case two.
7. If the property IRI is in list hasPropertyUri_list, it means the script has encountered this property URI somewhere else in this resource template before, and therefore it _is_ an instance of case two and should therefore be commented out. An LXML comment object is created, the old element is deleted, and the comment is inserted in the same place the old element used to be.
8. If the property IRI is _not_ in hasPropertyUri_list, then this is the first instance of this property IRI within the resource template, meaning that it is either _not_ an example of case one or two, _or_ this is the first instance of the property IRI within case two. Either way, this element should remain and not be commented out. The IRI is added to hasPropertyUri_list so that if it appears again later in the resource template, it gets caught in step 7 and is then commented out.
9. After all property templates have been iterated through, the edited resource template is written over the existing resource template file.

##### `property_template_test` function

1. Select value of `@rdf:nodeID` for current property template.
2. Generate hypothetical value of the `@rdf:nodeID` for the property template for the current property IRI (see note).
3. If the node ID for our current property template matches the hypothetical node ID, then the current property template is _the_ property template for the current property IRI. Therefore, this property IRI will not be commented out, and the function returns a value of `False`.
4. Otherwise, the function looks for a different property template whose node ID matches our hypothetical ID.
5. If there is no property template whose node ID matches our hypothetical ID, then there is no specific property template for the current property IRI. This confirms that the current property IRI does not fall into case one. This property IRI will not be commented out, and the function returns a value of `False`.
6. Otherwise, there _is_ a property template for the current property IRI elsewhere in the property template, meaning that the current property IRI _does_ fall into case one. It should therefore be commented out, and the function returns a value of `True`.


### `batch_load_RTs.py`

This script...

- Asks the user for...
  -  A Java web token from their desired Sinopia platform (Stage, Development, or Production)
  - Their desired Sinopia platform (Stage, Development, or Production)
  - Which RTs to upload (test RTs, non-test RTs, or both)
  - Their Sinopia username
- Iterates through desired resource templates in the top-level folder.
- Reserializes RTs in JSON-LD and adds necessary metadata for Sinopia.
- Loads desired RTs in JSON-LD into desired Sinopia platform.
- Prints status code for each RT as the script attempts to load it.

#### Documentation

- [Datetime module](https://docs.python.org/3/library/datetime.html)
- [JSON module](https://docs.python.org/3/library/json.html)
- [Python OS module](https://docs.python.org/3/library/os.html)
- [RDFLib](https://rdflib.readthedocs.io/en/stable/)
- [Requests library](https://requests.readthedocs.io/en/latest/)
- [Textwrap module](https://docs.python.org/3/library/textwrap.html)