# Mapping

These fields are defined in [records](https://github.com/ebsco/edsapi-ruby/blob/master/lib/ebsco/eds/record.rb)

| Solr Field    | EDS Location  | Example | Notes  |
| ------------- | ------------- | ------------- | ------------- |
| id | /RetrieveResponseMessage/Record/Header/DbId/text() + "__" + /RetrieveResponseMessage/Record/Header/An/text() | bth | Concatenates database ID with Accession number, separated by two underscores. Periods in the accession number are replaced with underscores. |
| solr  | eds xpath  | example | notes |
