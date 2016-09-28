Something isn't quite working the way you'd expect and you'd like to figure out why.

Congratulations! You're now ready to level up. Let's begin!

For the purposes of this guide, I am going to assume that you're comfortable with the process of debugging. If you're not, there are [plenty](https://www.youtube.com/watch?v=jkv0dzW3IM4) of great [guides](http://www.youtube.com/watch?v=EsL6mAFEsvY) [available](http://lmgtfy.com/?q=xdebug+phpstorm).

# Process Overview
Before we dive into actual debugging, let's review the process at a high level so we know what we're dealing with.

1. User submits a search (or general query if you're using `ep_integrate`)
2. Search process creates a normal `WP_Query`
3. ElasticPress intercepts the `WP_Query` and since it's a search (or if `ep_integrate` is set) overrides it and begins it's work
4. ElasticPress runs the entire `WP_Query` through the function [`format_args`](https://github.com/10up/ElasticPress/blob/facf6d60106355a92a4d0c11626970a6a8f7fb5a/classes/class-ep-api.php#L707) within the [`class-ep-api.php`](https://github.com/10up/ElasticPress/blob/facf6d60106355a92a4d0c11626970a6a8f7fb5a/classes/class-ep-api.php) file. 
5. After formatting the arguments into the correct format that [Elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl.html) will understand it then proceeds to perform a `wp_remote_request` against the Elasticsearch server.
6. Upon a successful response, ElasticPress will now replace the response it received from Elasticsearch with the results from Elasticsearch.
7. That's it

# Breakpoints
The first step is to find a decent place to begin examining what is happening under the hood so to speak. `ep_formatted_args` is a filter that exists right before the `format_args` function wraps up. This is a good place to begin checking to see what ElasticPress has done to create the query object that will get sent to Elasticsearch.