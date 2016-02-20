> :warning: **Warning**<br />
> This document references a feature that has not yet been released into production. You can expect to see this feature in version `1.5.x` of XML Tools.

To view an XML document in a hierarchical tree view, execute the `XML Tools: View XML Tree` <a href="http://code.visualstudio.com/docs/editor/codebasics#_command-palette" target="_blank">command</a> with any XML document open in the editor. A new editor pane will open with the tree view. Icons are used in the tree view to denote the type of data being displayed:

* ![](https://raw.githubusercontent.com/TrueCommerce/vscode-xml/current-iteration/.github/wiki-resources/xml-tag.png) - XML Element
* ![](https://raw.githubusercontent.com/TrueCommerce/vscode-xml/current-iteration/.github/wiki-resources/xml-attribute.png) - XML Attribute
* ![](https://raw.githubusercontent.com/TrueCommerce/vscode-xml/current-iteration/.github/wiki-resources/xml-text.png) - Inner Text

> :bookmark_tabs: **Developer Tip**<br />
> This extension implements an ad-hoc URI protocol (`xmltree://`) that can be used by any other extension to open an XML document in the "XML Tree View" mode. The protocol is very simple. The URI should start with `xmltree://`, followed by a URL-encoded `file://` or `untitled://` URI. The document provider behind this extension will open/focus the referenced document prior to opening the XML tree view.