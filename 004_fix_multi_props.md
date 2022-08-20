# 004_fix_multi_props.py

In a Sinopia resource template, you may not have multiple property templates which use the same property IRI (except in the case of nested resources).

In creating RDA resource templates for Sinopia, we have come across two cases in which multiple property templates are generated that contain the same property IRIs, resulting in an error when attempting to open in Sinopia. These cases are defined below.

This Python script takes in all resource templates in the [sinopia_maps](https://github.com/uwlib-cams/sinopia_maps) directory, looks for instances of these repeated property IRIs, and comments them out in order to make the resource templates compatible with Sinopia.

## Cases & handling

### Case one

In this case, an RDA property in a [property set](https://github.com/uwlib-cams/map_storage) has been included multiple times because it has its own property template _and_ it has been listed as a subproperty within a different property template.

For example, a property template is created for ["has author agent" (P10061)](http://rdaregistry.info/Elements/w/P10061), and ["has creator agent of work" (P10065)](http://rdaregistry.info/Elements/w/P10065) is set up so that all subproperties are made available within the "has creator agent of work" property template. Because "has author agent" is a subproperty of "has creator agent of work", the IRI for "has author agent" is listed within two property templates -- "has author agent" and "has creator agent of work".

In this case, the Python script would comment out the instance of the "has author agent" property IRI within "has creator agent of work". The IRI in the "has author agent" property template would remain. Priority is given to property IRIs which are within their own property templates.

### Case two

In this case, an RDA property exists as a subproperty of more than one property.

For example, ["has author collective agent" (P10483)](http://rdaregistry.info/Elements/w/P10483) is a subproperty of both ["has author agent" (P10061)](http://rdaregistry.info/Elements/w/P10061) and ["has creator collective agent of work" (P10484)](http://rdaregistry.info/Elements/w/P10484). Both "has author agent" and "has creator collective agent of work" are set up so that all subproperties are made available within their respective property templates. Therefore, the IRI for "has author collective agent" is listed within two property templates.

In this case, the Python script would comment out any instances of "has author collective agent" beyond its first appearance in the resource template. The property templates are listed according to form order values specified in the [property sets](https://github.com/uwlib-cams/map_storage), so whichever property template comes first in the resource template (i.e. has the lowest form order value in its property set) has priority.

## Prerequisites

- lxml XML toolkit
  - [Install](https://lxml.de/installation.html)

## Documentation

- [lxml XML toolkit](https://lxml.de/)
- [The ElementTree XML API](https://docs.python.org/3/library/xml.etree.elementtree.html)
- [Python OS module](https://docs.python.org/3/library/os.html)

## Notes

- The function [property_template_test](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L66) depends on the consistent formulation of node ID values for each property template node.
  - [Example](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/UWSINOPIA_WAU_rdaWork_monograph_CAMS.rdf#L17)
  - These values are generated in [001_03](https://github.com/uwlib-cams/sinopia_maps/blob/main/xsl/001_03_create_ordering.xsl) in [lines 39-50 and 53](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/xsl/001_03_create_ordering.xsl#L39-L53).


## How it works

1. Create list of all resource templates in repository. [[Lines 106-113](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L106-L113), [line 117](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L117)]
2. For each resource template in list, run function fix_multi_props. [[Lines 119-120](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L119-L120)]

### [fix_multi_props](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L13)

1. Load resource template as an LXML tree. [[Line 17](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L17)]
2. Iterate through each property template in resource template. [[Line 19-23](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L19-L23)]
3. Iterate through each `sinopia:hasPropertyUri` in property template. [[Line 24](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L24)]
4. Pass root element (`rdf:RDF`), current property template node (`rdf:Description`), and current property IRI to function property_template_test. [[Line 28](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L28)]
5. If property_template_test returns a value of `True`, the current property IRI falls into case one, and should therefore be commented out. An LXML comment object is created, the old element is deleted, and the comment is inserted in the same place the old element used to be. [[Lines 29-42](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L29-L42)]
6. Otherwise if property_template_test returns a value of `False`, it means either that this is _the_ property template for the given property IRI (and therefore nothing needs to be commented out here), or that this is an instance of case two.
7. If the property IRI is in list hasPropertyUri_list, it means the script has encountered this property URI somewhere else in this resource template before, and therefore it _is_ an instance of case two and should therefore be commented out. An LXML comment object is created, the old element is deleted, and the comment is inserted in the same place the old element used to be. [[Lines 45-60](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L45-L60)]
8. If the property IRI is _not_ in hasPropertyUri_list, then this is the first instance of this property IRI within the resource template, meaning that it is either _not_ an example of case one or two, _or_ this is the first instance of the property IRI within case two. Either way, this element should remain and not be commented out. The IRI is added to hasPropertyUri_list so that if it appears again later in the resource template, it gets caught in step 7 and is then commented out. [[Line 61-62](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L61-L62)]
9. After all property templates have been iterated through, the edited resource template is written over the existing resource template file. [[Line 64](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L64)]

### [property_template_test](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L66)

1. Select value of `@rdf:nodeID` for current property template. [[Line 69](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L69)]
2. Generate hypothetical value of the `@rdf:nodeID` for the property template for the current property IRI (see note). [[Lines 70-72](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L70-L72)]
3. If the node ID for our current property template matches the hypothetical node ID, then the current property template is _the_ property template for the current property IRI. Therefore, this property IRI will not be commented out, and the function returns a value of `False`. [[Lines 74-76](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L74-L76)]
4. Otherwise, the function looks for a different property template whose node ID matches our hypothetical ID. [[Line 79](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L79)]
5. If there is no property template whose node ID matches our hypothetical ID, then there is no specific property template for the current property IRI. This confirms that the current property IRI does not fall into case one. This property IRI will not be commented out, and the function returns a value of `False`. [[Lines 80-82](https://github.com/uwlib-cams/sinopia_maps/blob/b437101816813d08c5e23b674e6dd8c3dd528359/py/004_fix_multi_props.py#L80-L82)]
6. Otherwise, there _is_ a property template for the current property IRI elsewhere in the property template, meaning that the current property IRI _does_ fall into case one. It should therefore be commented out, and the function returns a value of `True`.
