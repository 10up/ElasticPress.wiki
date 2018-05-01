One of the strengths of ElasticSearch is being able to handle terms that have the same meaning (synonyms). This is already done to some extent through word stemming (_carrying_, _carries_, _carrier_), but sometimes an installation needs more control. 

Synonyms can be added to the analysis chain as a custom (ES) filter using a custom (WP) filter. Below is an example where we throw in a couple of terms for New York:

```php
    /**
     * Custom mapping for ElasticPress
     *
     * @param $mapping
     *
     * @return mixed
     */
    function elasticpress_config_mapping( $mapping ) {
        // bail early if $mapping is missing or not array
        if ( ! isset( $mapping ) || ! is_array( $mapping ) ) {
            return false;
        }
    
        // ensure we have filters and is array
        if ( 
            ! isset( $mapping['settings']['analysis']['filter'] ) 
            || ! is_array( $mapping['settings']['analysis']['filter'] ) 
        ) {
            return false;
        }
    
        // ensure we have analyzers and is array
        if ( 
            ! isset( $mapping['settings']['analysis']['analyzer']['default']['filter'] ) 
            || ! is_array( $mapping['settings']['analysis']['analyzer']['default']['filter'] ) 
        ) {
            return false;
        }
    
        // define the custom filter
        $mapping['settings']['analysis']['filter']['secret_client_synonym_filter'] = array(
            'type' => 'synonym',
            'synonyms' => array(
                'nyc,new york,new york city',
            ),
        );
    
        // tell the analyzer to use our newly created filter
        $mapping['settings']['analysis']['analyzer']['default']['filter'][] = 'secret_client_synonym_filter';

        // use analyzer for post_content                                                    
        $mapping['mappings']['post']['properties']['post_content']['analyzer'] = 'standard';

        return $mapping;
    }
    add_filter( 'ep_config_mapping', 'elasticpress_config_mapping', 10, 1 );
```

In the above example, results containing _"NYC"_, _"New York"_ and _"New York City"_ will all be found regardless of which is typed. 

It is important to note that custom filters must be included in the list of analyzers, and also defined as a filter. There are also [multiple formats](http://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-synonym-tokenfilter.html) which can be used.  Another consideration to keep in mind is what type of [expansion or contraction](http://www.elastic.co/guide/en/elasticsearch/guide/master/synonyms-expand-or-contract.html) to utilize.

