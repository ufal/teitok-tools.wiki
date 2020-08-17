One objective of this set of tools is to provide the backbone for a set of conversion tools that make it possible to convert between the various corpus formats [recommended by CLARIN](https://www.clarin.eu/content/standards-and-formats) as well as import several other non-recommended, using [TEITOK](http://www.teitok.org). The scripts provided here are further supported on the [UFAL Conversion Tool](http://quest.ms.mff.cuni.cz/teitok-dev/teitok/tools/index.php?action=convert), and can be used directly for NLP tagging in the [TEITOK Tagging Tool](http://quest.ms.mff.cuni.cz/teitok-dev/teitok/tools/index.php?action=switchboard). Metadata conversion are a separate problem.

| Format | Import | Export | Status | Alternatives |
| --- | --- | --- | --- | --- |
| CES | TBD | TBD | *Need to find a generic description and example* | |
| [CHAT](https://github.com/ufal/teitok-tools/wiki/CHAT) | chat2teitok.pl | TBD | Basic conversion is done, as well as conversion from the heritage notation format in ASCII. The newer CA standard is TBD | CLAN itself can export to other supported formats like Praat, EXMARaLDA, and ELAN |
| DiAML | TBD | TBD | *Need to find a generic description and example* | - | 
| DITA | TBD | TBD | *Need to find a generic description and example* | - | 
| HTML | - | - | - | Conversion to TEI done by pandoc |
| HyTime | TBD | TBD | *Need to find a generic description and example* | - | 
| JATS | TBD | TBD | *Need to find a generic description and example* | - | 
| LAF | TBD | TBD | *Need to find a generic description and example* | - | 
| MAF | TBD | TBD | *Need to find a generic description and example* | - | 
| MLIF | TBD | TBD | *Need to find a generic description and example* | - | 
| NLM JAITS | TBD | TBD | *Need to find a generic description and example* | - | 
| PDF/A | - | - | - | Conversion to HTML done by pdf2html |
| RTF | - | - | - | Conversion to TEI done by pandoc |
| SemRoleML | TBD | TBD | *Need to find a generic description and example* | - | 
| SynAF | TBD | TBD | *Need to find a generic description and example* | - | 
| TEI | - | teitok2p5.pl | Since TEITOK uses TEI, this is a light conversion, and importing is not generically possible | |
| TimeML | TBD | TBD | *Need to find a generic description and example* | - | 
| TMX | tmx2teitok.pl | TDB | Export is difficult since aligned data will be distributed typically in TEITOK | |
| WordSeg | TBD | TBD | *Need to find a generic description and example* | - | 
| XCES | TBD | TBD | *Need to find a generic description and example* | - | 
| XHTML | - | - | - | Conversion to TEI done by pandoc |

## Non-Recommended Standards with import support

Apart from the recommended formats, we attempt to provide import support for various other popular corpus formats

| Format | Import | Status | Alternatives |
| --- | --- | --- | --- |
| [Praat](https://github.com/ufal/teitok-tools/wiki/Praat-TextGrid) | praat2tei.pl | Working but not thoroughly tested | Praat can export to other supported formats like EXMARaLDA and ELAN |
| [CoNLL-U](https://github.com/ufal/teitok-tools/wiki/CoNLL-U) | conllu2teitok.pl | Working but not thoroughly tested | |
| [EXMARaLDA](https://exmaralda.org/en/) | exb2tei.pl | Working but not thoroughly tested | EXMARaLDA provides an online [conversion tool](https://exmaralda.org/en/tei-drop-en/) |
| [FoLiA](http://proycon.github.io/folia/) | folia2teitok.pl | Working but not thoroughly tested | FoLiA provides several [conversion tools](https://folia-tools.readthedocs.io/en/latest/) |
| hOCR | hocr2teitok.pl | Working but not thoroughly tested | There are many other tools for hOCR out there, like [hOCR-tools](https://github.com/ocropus/hocr-tools) |
| [PML](https://ufal.mff.cuni.cz/pml) | pml2tei.pl | Working but not thoroughly tested | |
| [Toolbox](https://software.sil.org/toolbox/) | tbt2teitok.pl | Working but not thoroughly tested | |
