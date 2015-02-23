<h1>Please note that ElasticPress does not currently offer autosuggest or JS/Client side interactions. This is only for future reference.</h1>

<h2>Nginx / Elasticsearch Proxy</h2>
In order for autosuggest to work locally, we need to add a local proxy to our elastic search server. Open your site's nginx configuration file and add a redirect that points to your Elasticsearch server.
<pre>server {
    listen       80;

    server_name  broke.dev;

    # Elasticsearch endpoint
    location /es-search {

      # only allow things to hit the _autosuggest API
      # change the `_endpoint` to be whatever you'd like to restrict usage to
      location ~* (.*)_suggest$ {
      
        # only allow POST requests
        limit_except POST {
          deny all;
        }
        
        # Perform our request
        rewrite ^/es-search(.*) $1 break;
        proxy_set_header Host $host;

        # Use the URL of the server here
        proxy_pass http://192.168.50.4:9200;
      }

      return 403;
    }

    root         /srv/www/broke;

    include      /etc/nginx/nginx-wp-common.conf;
}</pre>
After you have saved, make sure to provision vagrant for the changes to take effect.

https://gist.github.com/AaronHolbrook/3ffb0974fbf16f0d7cd0