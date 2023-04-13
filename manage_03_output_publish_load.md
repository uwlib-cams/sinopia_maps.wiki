# Publishing RDF and HTML resource templates and loading to Sinopia platforms

## This is done with [001_output_publish_load.py](https://github.com/uwlib-cams/sinopia_maps/blob/main/py/001_output_publish_load.py)
This script:
- Uses XSLT to retrieve [prop_set information](https://github.com/uwlib-cams/map_storage) and output RDF/XML Sinopia resource templates
- Publishes HTML versions of resource templates at [https://uwlib-cams.github.io/sinopia_maps/](https://uwlib-cams.github.io/sinopia_maps/)
- Processes RDF resource templates and loads to Sinopia, Sinopia Stage, or Sinopia Development

### Requirements
- [`lxml.etree`](https://lxml.de/installation.html#installation)
  - `$ pip3 install lxml`
- [RDFLib](https://rdflib.readthedocs.io/en/stable/gettingstarted.html)
  - `$ pip3 install rdflib`
- Java
  - `$ sudo apt install openjdk-11-jre-headless`
- [Saxon](https://urldefense.com/v3/__https://sourceforge.net/projects/saxon/files/__;!!K-Hz7m0Vt54!hNV4NO-ubtIv9Td5e7MCCwuY_LqHZ0BbYe_KJHUm4MPNqhiBPM0ZUvLd3UeDvx_ExGbxWaARvi9yOd4$)
  - For further documentation: [Getting started with SaxonJ](https://www.saxonica.com/html/documentation11/about/gettingstarted/gettingstartedjava.html)
  - `Saxon-HE` > `11` > `Java` > `SaxonHE11.1J.zip`
    - _Note: choose the highest version number of Saxon. SaxonJ-HE 11.1 was the highest version at time of writing._
  - Create `saxon11` folder in WSL and extract `SaxonHE11.1J.zip` to folder
    - e.g. `\\wsl$\Ubuntu\home\`[user]`\saxon11`
  - Test: `$ java -cp ~/saxon11/saxon-he-11.1.jar net.sf.saxon.Query -t -qs:"current-date()"` and confirm output as follows:
```
SaxonJ-HE 11.1 from Saxonica
Java version 11.0.16
Analyzing query from {current-date()}
Analysis time: 201.4221 milliseconds
<?xml version="1.0" encoding="UTF-8"?>2022-09-13-07:00Execution time: 31.4952ms
Memory used: 11Mb
```

### Running the script
&#x1F6A7;&#x1F6A7;&#x1F6A7;
Run the script from the sinopia_maps top-level folder
```
$ python3 py/001_output_publish_load.py
```

The script requires a few inputs from the user when run:

First you must confirm that:

- The terminal is open in the sinopia_maps top-level directory
- The Saxon processor .jar file is located in the your home (~) directory

Once this is confirmed, you will be prompted to enter:

1. The name of the directory in your home folder where the Saxon HE .jar file is stored
2. The Saxon HE version number
3. Which Sinopia environment to load to
4. Your username for that Sinopia environment
5. The Java Web Token for the Sinopia environment you will load RTs to

#### Finding the Java Web token

Navigate to the Sinopia environment's home page using Firefox.

Right click on the webpage and select 'inspect'.

![finding jwt - inspect webpage](images/finding_jwt_001.png)

This will open a window on the lower half of the webpage.

- Along the top menu of this window, navigate to 'Storage'.
- Along the left side menu open the dropdown 'Local Storage' and then select the website.
- Under 'Key' find the token that ends with '.accessToken' and copy the associated string under 'Value' (highlighted in green).
- This is the JWT, paste it into the terminal when the script prompts you for the Java web token.

![finding jwt - copy access token](images/finding_jwt_002.png)

## outline of script

### `fix_multi_props()`
- Iterates through all resource templates in the top-level folder.
- Finds instances where an RDA property is referenced in multiple property templates.
  - If there is a property template specifically for that RDA property, that instance of the property will be given priority.
  - Otherwise, the first instance of that property within the resource template will be given priority.
- Comments out every duplicate RDA property that has not been given priority according to the above rules.

1. Load resource template as an LXML tree.
2. Iterate through each property template in resource template.
3. Iterate through each `sinopia:hasPropertyUri` in property template.
4. Pass root element (`rdf:RDF`), current property template node (`rdf:Description`), and current property IRI to function property_template_test.
5. If property_template_test returns a value of `True`, the current property IRI falls into case one, and should therefore be commented out. An LXML comment object is created, the old element is deleted, and the comment is inserted in the same place the old element used to be.
6. Otherwise if property_template_test returns a value of `False`, it means either that this is _the_ property template for the given property IRI (and therefore nothing needs to be commented out here), or that this is an instance of case two.
7. If the property IRI is in list hasPropertyUri_list, it means the script has encountered this property URI somewhere else in this resource template before, and therefore it _is_ an instance of case two and should therefore be commented out. An LXML comment object is created, the old element is deleted, and the comment is inserted in the same place the old element used to be.
8. If the property IRI is _not_ in hasPropertyUri_list, then this is the first instance of this property IRI within the resource template, meaning that it is either _not_ an example of case one or two, _or_ this is the first instance of the property IRI within case two. Either way, this element should remain and not be commented out. The IRI is added to hasPropertyUri_list so that if it appears again later in the resource template, it gets caught in step 7 and is then commented out.
9. After all property templates have been iterated through, the edited resource template is written over the existing resource template file.

### `property_template_test()`
- The function depends on the consistent formulation of node ID values for each property template node.
  - `nodeID` values are generated in [001_03](https://github.com/uwlib-cams/sinopia_maps/blob/main/xsl/001_03_create_ordering.xsl) .

1. Select value of `@rdf:nodeID` for current property template.
2. Generate hypothetical value of the `@rdf:nodeID` for the property template for the current property IRI.
3. If the node ID for our current property template matches the hypothetical node ID, then the current property template is _the_ property template for the current property IRI. Therefore, this property IRI will not be commented out, and the function returns a value of `False`.
4. Otherwise, the function looks for a different property template whose node ID matches our hypothetical ID.
5. If there is no property template whose node ID matches our hypothetical ID, then there is no specific property template for the current property IRI. This confirms that the current property IRI does not fall into case one. This property IRI will not be commented out, and the function returns a value of `False`.
6. Otherwise, there _is_ a property template for the current property IRI elsewhere in the property template, meaning that the current property IRI _does_ fall into case one. It should therefore be commented out, and the function returns a value of `True`.

### Additional resources

- [Getting started with SaxonJ](https://www.saxonica.com/html/documentation11/about/gettingstarted/gettingstartedjava.html)
- [lxml XML toolkit](https://lxml.de/)
- [The ElementTree XML API](https://docs.python.org/3/library/xml.etree.elementtree.html)
- [Python OS module](https://docs.python.org/3/library/os.html)
- [RDFLib](https://rdflib.readthedocs.io/en/stable/)
- [Python regular expressions module](https://docs.python.org/3/library/re.html)
- [Datetime module](https://docs.python.org/3/library/datetime.html)
- [JSON module](https://docs.python.org/3/library/json.html)
- [Python OS module](https://docs.python.org/3/library/os.html)
- [RDFLib](https://rdflib.readthedocs.io/en/stable/)
- [Requests library](https://requests.readthedocs.io/en/latest/)
- [Textwrap module](https://docs.python.org/3/library/textwrap.html)

*For common issues you may encounter running the code see [manage_05_troubleshooting](manage_05_troubleshooting#001_output_publish_loadpy)*
