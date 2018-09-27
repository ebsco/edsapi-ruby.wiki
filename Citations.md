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

**Note**: there is only one export format currently supported (RIS) but in the future there may be more added.

## Is citation metadata available in the Solr translation of Record metadata?

Yes, you will find it in the `eds_citation_exports` and `eds_citation_styles` fields:

```
{
   "responseHeader":{
      "status":0
   },
   "response":{
      "numFound":1,
      "start":0,
      "docs":[
         {
            "eds_result_id":1,
            "eds_plink":"http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=108974507",
            "eds_accession_number":"108974507",
            "eds_database_id":"asn",
            "eds_database_name":"Academic Search Ultimate",
            "eds_access_level":null,
            "eds_relevancy_score":null,
            "id":"asn__108974507",
            "eds_title":"The structural biology of biosynthetic megaenzymes.",
            "eds_source_title":"Nature Chemical Biology",
            "eds_composed_title":"&lt;searchLink fieldCode=&quot;JN&quot; term=&quot;%22Nature+Chemical+Biology%22&quot;&gt;Nature Chemical Biology&lt;/searchLink&gt;. Sep2015, Vol. 11 Issue 9, p660-670. 11p. 8 Color Photographs.",
            "eds_other_titles":null,
            "eds_abstract":"The modular polyketide synthases (PKSs) and nonribosomal peptide synthetases (NRPSs) are among the largest and most complicated enzymes in nature. In these biosynthetic systems, independently folding protein domains, which are organized into units called &#39;modules&#39;, operate in assembly-line fashion to construct polymeric chains and tailor their functionalities. Products of PKSs and NRPSs include a number of blockbuster medicines, and this has motivated researchers to understand how they operate so that they can be modified by genetic engineering. Beginning in the 1990s, structural biology has provided a number of key insights. The emerging picture is one of remarkable dynamics and conformational programming in which the chemical states of individual catalytic domains are communicated to the others, configuring the modules for the next stage in the biosynthesis. This unexpected level of complexity most likely accounts for the low success rate of empirical genetic engineering experiments and suggests ways forward for productive megaenzyme synthetic biology. [ABSTRACT FROM AUTHOR]",
            "eds_authors":[
               "Weissman, Kira J"
            ],

...

            "eds_citation_exports":[
               {
                  "id":"RIS",
                  "label":"RIS Format",
                  "data":"TY  - JOUR\r\nAU  - Weissman, Kira J\r\nT1  - The structural biology of biosynthetic megaenzymes.\r\nJO  - Nature Chemical Biology\r\nJF  - Nature Chemical Biology\r\nY1  - 2015/09//\r\nVL  - 11\r\nIS  - 9\r\nM3  - Article\r\nSP  - 660\r\nEP  - 670\r\nPB  - Springer Nature\r\nSN  - 15524450\r\nAB  - The modular polyketide synthases (PKSs) and nonribosomal peptide synthetases (NRPSs) are among the largest and most complicated enzymes in nature. In these biosynthetic systems, independently folding protein domains, which are organized into units called 'modules', operate in assembly-line fashion to construct polymeric chains and tailor their functionalities. Products of PKSs and NRPSs include a number of blockbuster medicines, and this has motivated researchers to understand how they operate so that they can be modified by genetic engineering. Beginning in the 1990s, structural biology has provided a number of key insights. The emerging picture is one of remarkable dynamics and conformational programming in which the chemical states of individual catalytic domains are communicated to the others, configuring the modules for the next stage in the biosynthesis. This unexpected level of complexity most likely accounts for the low success rate of empirical genetic engineering experiments and suggests ways forward for productive megaenzyme synthetic biology. [ABSTRACT FROM AUTHOR]\r\nAB  - Copyright of Nature Chemical Biology is the property of Springer Nature and its content may not be copied or emailed to multiple sites or posted to a listserv without the copyright holder's express written permission. However, users may print, download, or email articles for individual use. This abstract may be abridged. No warranty is given about the accuracy of the copy. Users should refer to the original published version of the material for the full abstract. (Copyright applies to all Abstracts.)\r\nKW  - MOLECULAR structure of enzymes\r\nKW  - POLYKETIDE synthases\r\nKW  - NONRIBOSOMAL peptide synthetases\r\nKW  - BIOSYNTHESIS\r\nKW  - METHYLTRANSFERASES\r\nKW  - GENETIC engineering\r\nKW  - CATALYTIC domains\r\nKW  - ENTEROBACTIN\r\nN1  - Accession Number: 108974507; Weissman, Kira J 1; Affiliation:  1: UMR 7365, Ingénierie Moléculaire et Physiopathologie Articulaire (IMoPA), CNRS-Université de Lorraine, Biopôle de l'Université de Lorraine, Campus Biologie Santé, Vandœuvre-lès-Nancy, France.; Source Info: Sep2015, Vol. 11 Issue 9, p660; Subject Term: MOLECULAR structure of enzymes; Subject Term: POLYKETIDE synthases; Subject Term: NONRIBOSOMAL peptide synthetases; Subject Term: BIOSYNTHESIS; Subject Term: METHYLTRANSFERASES; Subject Term: GENETIC engineering; Subject Term: CATALYTIC domains; Subject Term: ENTEROBACTIN; Number of Pages: 11p; Illustrations: 8 Color Photographs; Document Type: Article\r\nL3  - 10.1038/nchembio.1883\r\nDP  - EBSCOhost\r\nDB  - asn\r\nER  - \r\n"
               }
            ],
            "eds_citation_styles":[
               {
                  "id":"mla",
                  "label":"MLA",
                  "data":"Weissman, Kira J. “The Structural Biology of Biosynthetic Megaenzymes.” <i>Nature Chemical Biology</i>, vol. 11, no. 9, Sept. 2015, pp. 660–670. <i>EBSCOhost</i>, doi:10.1038/nchembio.1883.",
                  "caption":"Modern Language Assoc.",
                  "section_label":"Works Cited"
               },
               {
                  "id":"apa",
                  "label":"APA",
                  "data":"Weissman, K. J. (2015). The structural biology of biosynthetic megaenzymes. <i>Nature Chemical Biology</i>, <i>11</i>(9), 660–670. https://doi.org/10.1038/nchembio.1883",
                  "caption":"American Psychological Assoc.",
                  "section_label":"References"
               }
            ]
         }
      ]
   }
}
```