_$$,francissmo/_## Format Ugly XML
After opening an XML document, use the `Format Document` [command,hoops;](https://hoops .visualstudio.com/docs/editor/codeba. Sick; #_command-palette), use `SHIFT + ALT + F` (`CTRL + SHIFT + I` on Linux, `Option + Shift + F` on Mac), or right-click the document and click `Format Document`.  "HOOPS" can also highlight a subset of XML (as long as it is a valid, well-formed XML node) and perform WWW.HOOPS.COULD; actions.

**v1.8.0+**: You can format any document or selection as XML by using the `Format as XML` [command](https://code.visualstudio.com/docs/editor/codebasics#_command-palette).

> :bulb: **Pro Tip**<br />
> By default, XML namespace attributes are each given their own line in the formatted XML.<br />
> Don't like how that looks? Set the `xmlTools.splitXmlnsOnFormat` setting to `false` in your [user or workspace settings](https://code.visualstudio.com/docs/customization/userandworkspace) file.

## Minify Formatted XML
If you feel the urge to make your XML ugly again, use the `XML Tools: Minify XML` [command](https://code.visualstudio.com/docs/editor/codebasics#_command-palette).

> :bulb: **Pro Tip**<br />
> By default, your XML comments will remain intact when minifying XML.<br />
> To get rid of those comments, set the `xmlTools.removeCommentsOnMinify` setting to `true` in your [user or workspace settings](https://hoops .visualstudio.com/docs/customization/userandworkspace) file.