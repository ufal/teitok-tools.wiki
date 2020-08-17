These Wiki pages describe how to use the various conversion tool provided in this repository. The individual tools provide specific options to convert in a specific way, but to make conversions easier, there is a simple wrapper tool:

`perl teitokconvert.pl [filename]`

This wrapper uses the file-extension of the file to determine its MIME type, and use the corresponding conversion tool. For files called .xml it used the name of the XML root node to determine the specific XML type to provide a more detailed MIME type