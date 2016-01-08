1. Define an XQuery execution engine using the `xmlTools.xqueryExecutionEngine` setting. This setting should be the full path to a command line XQuery engine (such as AltovaXML or BaseX).

2. Define the requisite command line parameters for your tool of choice using the `xmlTools.xqueryExecutionArguments` setting. You can use `$(script)` to reference the full path to the XQuery script and `$(input)` to reference to full path to the input XML file.

3. Open a folder in VS Code containing your XQuery script, then run the `XML Tools: Execute XQuery` command in the command palette. You will be prompted to select an XML file in your workspace to use as an input file.