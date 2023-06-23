# Entering Property Template Guidance

The `prop_set` structure allows for recording detailed guidance on recording values in Sinopia property templates. This information may be entered in a `guidance_set` element, which contains multiple child elements to record various types of guidance information. The `guidance_set` and all of its child elements are optional.

```
   <prop localid_prop="uwmaps_rdax_p00k_xP00029">
      <prop_iri iri="http://rdaregistry.info/Elements/x/P00029"/>
      <prop_label xml:lang="en">has category of RDA entity</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10013"/>
      <sinopia>
         <uwsinopia:toolkit url="http://element/page/in/Toolkit"/>
         <uwsinopia:guidance_set>
            <uwsinopia:general rt_id="default">
               <uwsinopia:p>General-purpose guidance text. Some formatting options available.</uwsinopia:p>
               <uwsinopia:ul>
                  <uwsinopia:li>List item one</uwsinopia:li>
                  <uwsinopia:li>List item two, <uwsinopia:a href="http://example.com">a hyperlink</uwsinopia:a>.</uwsinopia:li>
               </uwsinopia:ul>
            </uwsinopia:general>
            <uwsinopia:entity_boundary>true</uwsinopia:entity_boundary>
            <uwsinopia:recording_method rt_id="UWSINOPIA:WAU:rdaEntity:format:user">
               <uwsinopia:recording_method_option>IRI</uwsinopia:recording_method_option>
               <uwsinopia:recording_method_option>structured description</uwsinopia:recording_method_option>
               <uwsinopia:recording_method_option>identifier</uwsinopia:recording_method_option>
               <uwsinopia:recording_method_option>unstructured description</uwsinopia:recording_method_option>
            </uwsinopia:recording_method>
            <uwsinopia:ses rt_id="default">
               <uwsinopia:p>Provide information about a string encoding scheme.</uwsinopia:p>
               <uwsinopia:p>Formatting options, as in <uwsinopia:strong>general</uwsinopia:strong>, are available.</uwsinopia:p>
            </uwsinopia:ses>
            <uwsinopia:transcription_standard rt_id="UWSINOPIA:WAU:rdaEntity:format:user">basic</uwsinopia:transcription_standard>
            <uwsinopia:options rt_id="default">
               <uwsinopia:a href="http://link/to/option/text/in/Toolkit">Option text in Toolkit</uwsinopia:a>
               <uwsinopia:a href="http://link/to/option2/text/in/Toolkit">Option two text in Toolkit</uwsinopia:a>
            </uwsinopia:options>
            <uwsinopia:mgds>
               <uwsinopia:mgd>MG: Basic Cataloging Decisions</uwsinopia:mgd>
               <uwsinopia:mgd>MG: Aggregates</uwsinopia:mgd>
               <uwsinopia:mgd>MG: Expressions</uwsinopia:mgd>
            </uwsinopia:mgds>
            <uwsinopia:examples rt_id="default">
               <uwsinopia:p>An example value which might be entered in this property template</uwsinopia:p>
               <uwsinopia:p>Another example value which might be entered</uwsinopia:p>
            </uwsinopia:examples>
         </uwsinopia:guidance_set>
         <uwsinopia:implementation_set localid_implementation_set="UWSINOPIA:WAU:rdaEntity:format:user">
            [...]
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```

## `rt_id` attribute
The `rt_id` attribute is required for most guidance_set child elements. Use either 'default' or a specific resource template ID here. When publishing guidance to HTML reference templates, guidance specific to each resource template will be presented for the property template in that resource template. If no RT-specific guidance is available, default guidance will be presented. If neither are available no guidance will appear in reference templates.

## `general` guidance
```
<uwsinopia:guidance_set>
    <uwsinopia:general rt_id="default">
        <uwsinopia:p>General-purpose guidance text. Some formatting options available.</uwsinopia:p>
        <uwsinopia:ul>
            <uwsinopia:li>List item one</uwsinopia:li>
            <uwsinopia:li>List item two, <uwsinopia:a href="http://example.com">a hyperlink</uwsinopia:a>.</uwsinopia:li>
        </uwsinopia:ul>
    </uwsinopia:general>
[...]
</uwsinopia:guidance_set>
```
The `general` element, and it's subelements, may be used to enter general-purpose guidance text. This guidance may be entered as paragraphs (`uwsinopia:p`), and/or as ordered or unordered lists (`uwsinopia:ul/uwsinopia:li` and/or `uwsinopia:ol/uwsinopia:li`, allowing nested lists). Paragraphs and list items may include emphasized text (`uwsinopia:strong`) and hyperlinks (`uwsinopia:a/@href`).


