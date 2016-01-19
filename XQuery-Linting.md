When you start to edit an XQuery script, XML Tools will automatically begin [linting](http://stackoverflow.com/a/8503586) your script. Because the linter and XQuery execution engine are not one and the same, diagnostic errors will not prevent you from executing an XQuery script.

We are using the [xqlint](https://github.com/wcandillon/xqlint) library for diagnostic information.