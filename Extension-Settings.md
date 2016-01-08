|Setting|Data Type|Default Value|Description|
|:-----:|:-------:|:-----------:|-----------|
|`xmlTools.persistXPathQuery`|`boolean`|`true`|When `true`, the last XPath query (per file if a folder is opened) will be remembered.|
|`xmlTools.removeCommentsOnMinify`|`boolean`|`false`|When `true`, XML comments will be removed when an XML document is minified.|
|`xmlTools.splitXmlnsOnFormat`|`boolean`|`true`|When `true`, XML namespace attributes will each be placed on new lines when an XML document is formatted.|
|`xmlTools.xqueryExecutionEngine`|`string`|No Default|Defines the full path to the executable that should be run when XQuery scripts are executed.|
|`xmlTools.xqueryExecutionArguments`|`string[]`|No Default|Defines the command line arguments that should be passed to the executable defined in `xmlTools.xqueryExecutionEngine`. There are two special tokens that can be used in argument strings:<br><br>`$(script)` - The full path to the XQuery script being executed.<br>`$(input)` - The full path to the XML file used as input.|