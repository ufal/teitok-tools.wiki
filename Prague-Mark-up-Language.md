The Prague Mark-up Language (PML) is a file-format developed [ÚFAL](https://ufal.mff.cuni.cz/pml) primarily for the Prague Dependency Treebank. It is an XML-based format for transcribing linguistic data, storing data in several interrelated files (.w, .m, .t, .a). 

## Import

`pml2tei.pl`

### Options

Command line options of the tool:

* debug: debugging mode
* output: name of the output file - if empty STDOUT
* morerev: More revision statements
* file: filename of the input

### Specifications

The script should be run on the .w file, and the script will combine the various annotation files into a single TEITOK/XML file. 

### Known issues


## Export

No export has been provided as of yet.