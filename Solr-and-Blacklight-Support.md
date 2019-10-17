## Solr Support

An effort has been made to provide methods in this gem to accept basic solr queries and to supply solr responses. This has been done so that the BlackLight EDS repository class can remain light weight and take advantage of many out-of-the box BlackLight defaults based on Solr.

Example:

```ruby
results = session.search({'q' => 'volcano', 'start' => 0, 'rows' => 10, 'search_field' => 'title'})
results.to_solr
 => {"responseHeader"=>{"status"=>0, "QTime"=>119, "params"=>{"q"=>"volcano", "wt"=>"ruby", "start"=>0, "rows"=>10, "facet"=>true}}, "response"=>{"numFound"=>6744, "start"=>0, "docs"=>[{"id"=>"cat02060a__d_uga_4083378", "title_display"=>"Volcano. [electronic resource] : [nature and culture].", "academic_journal"=>"Volcano [electronic resource] : [nature and culture].", "pub_date"=>"2012", ...
```

Solr support includes: facets, search fields, sorting, spelling suggestions and highlighting.

### Solr Queries

Solr queries are supported via the [Options](https://github.com/ebsco/edsapi-ruby/blob/master/lib/ebsco/eds/options.rb) class. 

| Gem Query Parameter   | Gem Example   | Solr Equivalent | Solr Examples |
| -------------------- | --------------- | --------------- | --------------- |
|  query     | `query: 'climate change'` | q       | `'q' => 'climate change'` |
| results_per_page   | `results_per_page: 15` | per_page, rows | `'per_page' => '10'` |
| sort   | `sort: 'relevance'` | sort        | `'sort'=>'pub_date_sort desc'`|
| highlight   | `highlight: 'n'` | hl        | `'hl'=>'off'` |
| N/A   | search_field        | 'subject' 'author' |
| auto_correct   | auto_correct        | 'auto_correct' => true |
| auto_suggest   | auto_suggest        | 'subject' 'author' |

For example, if the options passed to the Search class include Solr's `per_page` parameter, it is treated just the same as if you had used the gem's equivalent `results_per_page` parameter. 

Examples:

```ruby
session = EBSCO::EDS::Session.new({use_cache: false, profile: 'eds-api'})
query = {
    'f' => {
        'eds_journal_facet'=>['new york times'],
        'eds_subjects_geographic_facet'=>['united states'],
        'eds_content_provider_facet'=>['Academic Search Ultimate'],
        'eds_publication_year_facet'=>['Last 3 years']
    },
    'per_page'=>'10',
    'sort'=>'pub_date_sort desc',
    'q'=>'lincoln',
    'search_field'=>'all_fields',
    'controller'=>'catalog',
    'action'=>'index',
    'hl'=>'off' }
results = session.search(query)
```


## Demonstration Search App

See: [EDS Blacklight Search App](https://github.com/ebsco/eds_blacklight_search_app)
