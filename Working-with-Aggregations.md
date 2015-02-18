## Aggregation Terms

By default only 10 aggregation term buckets are returned for each aggregation, which could confuse someone who is using EP out of the box. Scroll down to the 'size' section here: http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-aggregations-bucket-terms-aggregation.html

If someone needs more than 10 aggregation term buckets in the Elasticsearch response, and they're manually running a WP_Query they can simply pass the `size` argument..

```php
$my_query = new WP_Query( array(
	's' => 'foo',
	'aggs' => array(
		'my-taxonomy' => array(
			'terms' => array(
				'size' => 100,
				'field' => "terms.my-taxonomy.slug",
			),
		),
	),
) );
```

However, if someone is just using the builtin query on their search.php page and they need more than 10 aggregation term buckets in the response; they'll need to tap into the ep_formatted_args filter like so:

```php
function formatted_args( $formatted_args ) {

	// Increase ES aggregation default of 10
	foreach ( $formatted_args['aggs']['tax']['aggs'] as $key => $aggregation_data ) {
		$formatted_args['aggs']['tax']['aggs'][ $key ]['terms']['size'] = 100;
	}

	// Return the newly formatted args
	return $formatted_args;
}

// Intercept the query args
add_filter( 'ep_formatted_args', 'formatted_args', 10, 1 );
```