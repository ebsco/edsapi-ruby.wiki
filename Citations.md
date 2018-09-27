# Overview

Citation export (RIS) and styles (APA, MLA among others) are included as part of a Record's metadata. 

This page describes:

* How to determine and configure available citation styles and export formats
* Locate citation metadata within Records
* Retrieve citation styles and exports directly for one or more Record IDs.

## How do I get a list of available styles and export formats?

You can get a list of the available citation styles and export formats via the **Info** class:

```
session.info.available_citation_styles
=> [{"Id"=>"abnt", "Label"=>"ABNT"}, {"Id"=>"ama", "Label"=>"AMA"}, {"Id"=>"apa", "Label"=>"APA"}, {"Id"=>"chicago", "Label"=>"Chicago/Turabian: Author-Date"}, {"Id"=>"harvard", "Label"=>"Harvard"}, {"Id"=>"harvardaustralian", "Label"=>"Harvard: Australian"}, {"Id"=>"mla", "Label"=>"MLA"}, {"Id"=>"turabian", "Label"=>"Chicago/Turabian: Humanities"}, {"Id"=>"vancouver", "Label"=>"Vancouver/ICMJE"}]

session.info.available_citation_exports
=> [{"Id"=>"RIS", "Label"=>"RIS Format"}]

```