## Notes
🚧🚧🚧 DRAFT documentation - *please provide documentation feedback [here](https://github.com/uwlib-cams/sinopia_maps/issues/new?assignees=briesenberg07&labels=documentation&template=documentation.md&title=documentation+work+needed)* 🚧🚧🚧
### Keyboard shortcuts
Oxygen XML Developer includes [numerous shortcut keys](https://www.oxygenxml.com/doc/versions/24.0/ug-developer/topics/common-shortcut-keys.html). A few in particular are so helpful that they bear mentioning here:
#### CTRL + SPACE (for Windows) - content completion
This shortcut opens a content completion window, or in some cases simply inputs the element, attribute, or content required by the schema specification. In some cases it will do nothing.  

See [Content Completion Assistant in Text Mode](https://www.oxygenxml.com/doc/versions/24.1/ug-editor/topics/streamline-with-content-completion.html) for more information about content completion\* in the Oxygen XML Editor.  

![Oxygen content completion suggesting elements](images/content_completion_in_action_001.png)  

*Entering a new line and left angle bracket in the Oxygen XML editor is one way to access content-completion prompts*

![Oxygen content completion suggesting textual content](images/content_completion_in_action_002.png)  

*Entering the first few letters of element content and then pressing CTRL + SPACE is another way to access content-completion prompts*

\* *UW staff: Contact [Benjamin Riesenberg](mailto:ries07@uw.edu) if you need assistance using content completion while editing*
#### CTRL + SHIFT + T (for Windows) - run transformation scenario
The Oxygen XML Editor project file in the map_storage repository provides some needed settings for transforming `prop_set` instances. When editing a `prop_set`, using this shortcut will run [001_localid_implementation_set.xsl](https://github.com/uwlib-cams/map_storage/blob/main/xsl/002_localid_implementation_set.xsl)/* and generating `@localid_implementation_set` attribute values, which are required to validate the instances.  

\* ⚠️ *IMPORTANT:* **SAVE CHANGES prior** *to running this transformation. Following the transformation, Oxygen XML Editor will notify you that the file has been changed, and ask if you want to reload the file content from disk. Select 'Yes' or hit ENTER. The* `@localid_implementation_set` *value will appear, but any unsaved changes will be lost.*

### Other
- `xml:lang` attribute values: lang tags will be pulled from sinopia implementation_set as-is to RTs, so any lang tags used in `prop_set` instances should be taken from BCP-47 (for English-language text such as default literal values, use "`en`".)
