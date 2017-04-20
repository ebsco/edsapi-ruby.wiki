Currently, the EDS API doesn't provide a native way to produce or export citations. This gem provides experimental support for exporting some records as bibtex and for formatting them using CiteProc and CSL.

APA, MLA and Chicago styles are currently available. The CSL files for these are bundled with the gem, see: [/lib/ebsco/eds/csl/styles](https://github.com/ebsco/edsapi-ruby/tree/master/lib/ebsco/eds/csl/styles)

These 3 citation formats are included in the solr record response as citation_apa, citation_mla and citation_chicago fields. 

**Note**: citations are only available if the BibTex document type is recognized. The currently recognized document types are: 
* Academic Journal
* Reference
* Conference
* Book
* eBook

Example:

```ruby
record = session.retrieve({dbid: 'asn', an: '108974507'})
record.retrieve_bibtex
 => #<BibTeX::Entry title = The structural biology of biosynthetic megaenzymes., author = Weissman, Kira J, year = 2015, journal = Nature Chemical Biology, issue = 9, number = 11, pages = 660-670, month = sep, month_numeric = 9, doi = 10.1038/nchembio.1883, url = https://doi.org/10.1038/nchembio.1883> 
record.citation('apa').first
 => "Weissman, K. J. (2015). The structural biology of biosynthetic megaenzymes. Nature Chemical Biology, (9), 660–670. https://doi.org/10.1038/nchembio.1883" 
record.citation('modern-language-association').first
 => "Weissman, Kira J. “The Structural Biology of Biosynthetic Megaenzymes.” Nature Chemical Biology 9 (2015): 660–670. Web." 
record.citation('chicago-author-date').first
 => "Weissman, Kira J. 2015. “The Structural Biology of Biosynthetic Megaenzymes.” Nature Chemical Biology, no. 9 (September): 660–70. doi:10.1038/nchembio.1883." 

```