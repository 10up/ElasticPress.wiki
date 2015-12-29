## Weighting Search Results

Search results can be 'weighted' according to one or more filters. For each match on the applied filters the _weight_ is added to the score calculation.

A `score_mode` setting specifies how the computed scores are combined: options are multiply, sum, avg, first, max or min). The computed score is combined with the score of the query; the `boost_mode` setting determines how - options are multiply, replace, sum, avg, max or min.

See https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-function-score-query.html for more details on weighting searches in ElasticSearch.

```php
function set_es_search_args( $ep_formatted_args, $args = '' ) {

	// Move the existing query.
	$existing_query  = $ep_formatted_args['query'];
	unset( $ep_formatted_args['query'] );
	$ep_formatted_args['query']['function_score']['query'] = $existing_query;

	/**
	 * Add filter matches that will weight the results.
	 *
	 * Use any combination of filters here, any matched filter will adjust the weighted results
	 * according to the scoring settings set below. This example psudeo code below matches a custom term with the current or a parent item.
	 */
	$ep_formatted_args['query']['function_score']['functions'] = array(

		// The current item gets a weight of 3.
		array(
			"filter" => array(
				"term" => array(
					"custom_term" => $current_item,
				),
			),
			"weight" => 3
		),

		// The parent item gets a weight of 2.
		array(
			"filter" => array(
				"term" => array(
					"custom_term" => $parent_item,
				),
			),
			"weight" => 2
		),
	);

	// Specify how the computed scores are combined.
	$ep_formatted_args['query']['function_score']["score_mode"] = "sum";
	$ep_formatted_args['query']['function_score']["boost_mode"] = "multiply";

	return $ep_formatted_args;
}

// Hook into ep_formatted_args to add wighting arguments.
add_filter( 'ep_formatted_args', 'set_es_search_args', 300, 2 );
```
