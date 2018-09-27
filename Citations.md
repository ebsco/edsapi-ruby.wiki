# Overview

Citation export formats (RIS) and styles (APA, MLA among others) are included as part of a Record's metadata. 

This page describes:

* How to determine and configure available citation styles and export formats
* Locate citation metadata within Records
* Retrieve citation styles and exports directly for one or more Record IDs.

## How do I get a list of all available styles and export formats?

Get the list of the available citation styles and export formats via the **Info** class:

```
session.info.available_citation_styles
=> [{"Id"=>"abnt", "Label"=>"ABNT"}, {"Id"=>"ama", "Label"=>"AMA"}, {"Id"=>"apa", "Label"=>"APA"}, {"Id"=>"chicago", "Label"=>"Chicago/Turabian: Author-Date"}, {"Id"=>"harvard", "Label"=>"Harvard"}, {"Id"=>"harvardaustralian", "Label"=>"Harvard: Australian"}, {"Id"=>"mla", "Label"=>"MLA"}, {"Id"=>"turabian", "Label"=>"Chicago/Turabian: Humanities"}, {"Id"=>"vancouver", "Label"=>"Vancouver/ICMJE"}]

session.info.available_citation_exports
=> [{"Id"=>"RIS", "Label"=>"RIS Format"}]

```

## Can I specify a shorter list of styles to return in a Record's metadata?

Yes, in your Session configuration you can specify a comma separated list of styles via `citation_styles_formats`. The default value of `all` returns every style currently supported.

```
session = EBSCO::EDS::Session.new({:user=>'user', :pass=>'secredt', :profile=>'eds-api', :guest=>false, :citation_styles_formats=>'mla,apa'})

record = session.retrieve({dbid:'asn', an:'108974507'})

citations = record.eds_citation_styles
=> #<EBSCO::EDS::Citations:0x00007fd95d97db30 @eds_database_id="asn", @eds_accession_number="108974507", @eds_record_id="asn__108974507", @items=[{"id"=>"mla", "label"=>"MLA", "data"=>"Weissman, Kira J. “The Structural Biology of Biosynthetic Megaenzymes.” <i>Nature Chemical Biology</i>, vol. 11, no. 9, Sept. 2015, pp. 660–670. <i>EBSCOhost</i>, doi:10.1038/nchembio.1883.", "caption"=>"Modern Language Assoc.", "section_label"=>"Works Cited"}, {"id"=>"apa", "label"=>"APA", "data"=>"Weissman, K. J. (2015). The structural biology of biosynthetic megaenzymes. <i>Nature Chemical Biology</i>, <i>11</i>(9), 660–670. https://doi.org/10.1038/nchembio.1883", "caption"=>"American Psychological Assoc.", "section_label"=>"References"}]>

```

Note: there is only one export format currently supported (RIS) but in the future there may be more added.
