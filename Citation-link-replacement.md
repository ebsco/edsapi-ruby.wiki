## Overview

You can specify find and replace regular expressions to either replace or remove links in citations. The regular expressions can also include the item's EBSCO `dbid` (database id) and `an` (accession number) using ruby's erb expressions: `<%= dbid %>` and `<%= an %>`

These find and replace regular expressions can be set in the configuration or via environment vars:

| configuration           | ENV                       |
| ----------------------- | ------------------------- |
| citation_link_find      | EDS_CITATION_LINK_FIND    | 
| citation_link_replace   | EDS_CITATION_LINK_REPLACE | 
| citation_db_find        | EDS_CITATION_DB_FIND      | 
| citation_db_replace     | EDS_CITATION_DB_REPLACE   | 
| ris_link_find           | EDS_RIS_LINK_FIND         | 
| ris_link_replace        | EDS_RIS_LINK_REPLACE      | 
| ris_db_find             | EDS_RIS_DB_FIND           | 
| ris_db_replace          | EDS_RIS_DB_REPLACE        |

## Examples

### Remove all links in citation styles

```
:citation_link_find => '[.,]\s+(&lt;i&gt;EBSCOhost|viewed|Available|Retrieved from|(http:\/\/)?search.ebscohost.com|Disponível em).+$',
:citation_link_replace => '.',
:citation_db_find => '\s+<i>EBSCOhost<\/i>\.?',
```

Results:

```
"ABNT"
BEFORE: "CHITEA, F. Electrical Signatures of Mud Volcanoes Case Studies from Romania. <b>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</b>, jul. 2016. v. 3, p. 467–474. Disponível em: <http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536>. Acesso em: 18 out. 2018. "
AFTER: "CHITEA, F. Electrical Signatures of Mud Volcanoes Case Studies from Romania. <b>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</b>, jul. 2016. v. 3, p. 467–474."

"AMA"
BEFORE: "Chitea F. Electrical Signatures of Mud Volcanoes Case Studies from Romania. <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>. 2016;3:467-474. http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536. Accessed October 18, 2018."
AFTER: "Chitea F. Electrical Signatures of Mud Volcanoes Case Studies from Romania. <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>. 2016;3:467-474."

"APA"
BEFORE: "Chitea, F. (2016). Electrical Signatures of Mud Volcanoes Case Studies from Romania. <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>, <i>3</i>, 467–474. Retrieved from http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536"
AFTER: "Chitea, F. (2016). Electrical Signatures of Mud Volcanoes Case Studies from Romania. <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>, <i>3</i>, 467–474."

"Chicago/Turabian: Author-Date"
BEFORE: "Chitea, Florina. 2016. “Electrical Signatures of Mud Volcanoes Case Studies from Romania.” <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i> 3 (July): 467–74. http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536."
AFTER: "Chitea, Florina. 2016. “Electrical Signatures of Mud Volcanoes Case Studies from Romania.” <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i> 3 (July): 467–74."

"Harvard"
BEFORE: "Chitea, F. (2016) ‘Electrical Signatures of Mud Volcanoes Case Studies from Romania’, <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>, 3, pp. 467–474. Available at: http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536 (Accessed: 18 October 2018)."
AFTER: "Chitea, F. (2016) ‘Electrical Signatures of Mud Volcanoes Case Studies from Romania’, <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>, 3, pp. 467–474."

"Harvard: Australian"
BEFORE: "Chitea, F 2016, ‘Electrical Signatures of Mud Volcanoes Case Studies from Romania’, <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>, vol. 3, pp. 467–474, viewed 18 October 2018, <http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536>."
AFTER: "Chitea, F 2016, ‘Electrical Signatures of Mud Volcanoes Case Studies from Romania’, <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>, vol. 3, pp. 467–474."

"MLA"
BEFORE: "Chitea, Florina. “Electrical Signatures of Mud Volcanoes Case Studies from Romania.” <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>, vol. 3, July 2016, pp. 467–474. <i>EBSCOhost</i>, search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536."
AFTER: "Chitea, Florina. “Electrical Signatures of Mud Volcanoes Case Studies from Romania.” <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i>, vol. 3, July 2016, pp. 467–474."

"Chicago/Turabian: Humanities"
BEFORE: "Chitea, Florina. “Electrical Signatures of Mud Volcanoes Case Studies from Romania.” <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i> 3 (July 2016): 467–74. http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536."
AFTER: "Chitea, Florina. “Electrical Signatures of Mud Volcanoes Case Studies from Romania.” <i>Proceedings of the International Multidisciplinary Scientific GeoConference SGEM</i> 3 (July 2016): 467–74."

"Vancouver/ICMJE"
BEFORE: "Chitea F. Electrical Signatures of Mud Volcanoes Case Studies from Romania. Proceedings of the International Multidisciplinary Scientific GeoConference SGEM [Internet]. 2016 Jul [cited 2018 Oct 18];3:467–74. Available from: http://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=asn&AN=118411536"
AFTER: "Chitea F. Electrical Signatures of Mud Volcanoes Case Studies from Romania. Proceedings of the International Multidisciplinary Scientific GeoConference SGEM [Internet]. 2016 Jul [cited 2018 Oct 18];3:467–74."
```




