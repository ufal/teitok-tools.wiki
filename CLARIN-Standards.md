One objective of this set of tools is to provide the backbone for a set of conversion tools that make it possible to convert between the various corpus formats [recommended by CLARIN](https://www.clarin.eu/content/standards-and-formats) as well as import several other non-recommended, using [TEITOK](http://www.teitok.org). The scripts provided here can all be used as a drag-and-drop web service at [UFAL Conversion Tool](http://quest.ms.mff.cuni.cz/teitok-dev/teitok/tools/index.php?action=convert), where they are combined with several other third-party tool to convert a wide range of files to and from TEI(TOK). They can also be used directly for NLP tagging in the [TEITOK Tagging Tool](http://quest.ms.mff.cuni.cz/teitok-dev/teitok/tools/index.php?action=switchboard). Metadata conversion are a separate problem.

| Format | Import | Export | Status | 
| --- | --- | --- | --- | 
| CES | TBD | TBD | *Need to find a generic description and example* |
| [CHAT](https://github.com/ufal/teitok-tools/wiki/CHAT) | chat2teitok.pl | TBD | Only legacy transcriptions get converted fully |
| DiAML | TBD | TBD | *Need to find a generic description and example* | 
| DITA | TBD | TBD | *Need to find a generic description and example* | 
| HTML | - | - |  Conversion to TEI done by pandoc |
| HyTime | TBD | TBD | *Need to find a generic description and example* | 
| JATS | TBD | TBD | *Need to find a generic description and example* (metadata only format?) | 
| LAF | TBD | TBD | *Need to find a generic description and example* | 
| MAF | TBD | TBD | *Need to find a generic description and example* | 
| MLIF | TBD | TBD | *Need to find a generic description and example* | 
| NLM JATS | TBD | TBD | *Need to find a generic description and example*  (metadata only format?) | 
| PDF/A | - | - | Conversion to HTML done by pdf2html |
| RTF | - | - | Conversion to TEI done by pandoc |
| SemRoleML | TBD | TBD | *Need to find a generic description and example* | 
| SynAF | TBD | TBD | *Need to find a generic description and example* |
| TEI | - | teitok2p5.pl | Since TEITOK uses TEI, exporting is a light conversion, and importing is not generically possible | 
| TimeML | TBD | TBD | *Need to find a generic description and example* | 
| [TMX](https://github.com/ufal/teitok-tools/wiki/Translation-Memory-eXchange) | tmx2teitok.pl | TDB | Export is difficult since aligned data will be distributed typically in TEITOK | 
| WordSeg | TBD | TBD | *Need to find a generic description and example* |  
| XCES | TBD | TBD | *Need to find a generic description and example* |  
| XHTML | - | - | Conversion to TEI done by pandoc |

## Non-Recommended Standards with import support

Apart from the recommended formats, we attempt to provide import support for various other popular corpus formats

| Format | Import | Export | Status |
| --- | --- | --- | --- |
| [Praat](https://github.com/ufal/teitok-tools/wiki/Praat-TextGrid) | praat2tei.pl | - | Working but not thoroughly tested | 
| [CoNLL-U](https://github.com/ufal/teitok-tools/wiki/CoNLL-U) | conllu2teitok.pl | teitok2conllu.pl | Working but not thoroughly tested |
| [EXMARaLDA](https://github.com/ufal/teitok-tools/wiki/EXMARaLDA) | exb2tei.pl | - | Working but not thoroughly tested | EXMARaLDA provides an online [conversion tool](https://exmaralda.org/en/tei-drop-en/) |
| [FoLiA](https://github.com/ufal/teitok-tools/wiki/FoLiA) | folia2teitok.pl | -| Working but not thoroughly tested | 
| [hOCR](https://github.com/ufal/teitok-tools/wiki/hOCR) | hocr2teitok.pl | TDB | Working but not thoroughly tested | 
| [PML](https://github.com/ufal/teitok-tools/wiki/Prague-Mark-up-Language) | pml2tei.pl | TDB | Working but not thoroughly tested |
| [Brat](https://github.com/ufal/teitok-tools/wiki/Brat) | brat2teitok.pl | - | Working but not thoroughly tested |
| [Toolbox](https://github.com/ufal/teitok-tools/wiki/Toolbox) | tbt2teitok.pl | - | Working but not thoroughly tested |
| [Transcriber](https://github.com/ufal/teitok-tools/wiki/Transcriber) | trs2teitok.pl | - | Working but not thoroughly tested |
