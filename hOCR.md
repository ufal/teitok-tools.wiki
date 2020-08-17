hOCR (.hocr) is a file-format used by various OCR tools including [tesseract](https://github.com/tesseract-ocr/). It is an XML-based format for aligned OCR data, which encodes various text regions with their bounding box information. 

## Import

`hocr2teitok.pl`

### Options

Command line options of the tool:

* debug: debugging mode
* output: name of the output file - if empty STDOUT
* morerev: More revision statements
* file: filename of the input
* strippath:  strip the path off any facsimile images

### Specifications

The conversion to TEITOK converts the various regions to TEI regions based on their `@class`:
* ocrx_word: `tok`
* ocr_line: `lb`
* ocr_par: `p`
* ocr_page: `pb`
* ocr_carea: `div`

The `bbox` part of the title is converted to an attribute `@bbox`. Since hOCR typically takes punctuation marks as part of the word, all punctuation marks are moved to their own token. 

### Known issues

The bounding boxes are slighly off in case the punctuation marks are split off. And truncated words will be split in two, which will have to be corrected separately, merging the two parts of the token catching the `lb` inside the token.

## Export

No export has been provided as of yet. 