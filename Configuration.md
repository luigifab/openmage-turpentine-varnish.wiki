Many of the options should be self-explanatory but we'll walk through them for
the sake of complete-ness. All of the configuration is done through Magento's
standard ``Admin > System > Configuration`` menu, in the *Varnish Options* and
*Caching Options* pages of the **Turpentine** section.

Note that saving changes to either of these sections will immediately apply the
changes to the running Varnish config and save the VCL so manually hitting the
``Apply Varnish Configuration`` button on the Cache Management page should no
longer be necessary.

Once you're done configuring, head over to the
[Usage](/nexcess/magento-turpentine/wiki/Usage) page.

## Varnish Options

### General Options
  * **Enable Varnish Debug Info**: Enable or disable Varnish specific debug
  information, including extra response headers. **It is a major security risk
  to leave this option enabled on a live site.** *VCL Change*
  * **Enable AJAX Debug Info**: Enable or disable AJAX specific debug information,
  including extra AJAX specific response headers.
  * **Enable ESI Debug Info**: Enable or disable ESI specific debug information,
  including extra ESI specific response headers.
  * **Enable Block Logging**: Enable or disable logging of block names that are
  potentially eligible for ESI injection. This is really only useful for debugging
  and for discovering the names of blocks when you want to add a new ESI cache
  policy and should be disabled otherwise as it has a performance penalty.
  * **Enable AJAX Flash Messages**: Enable or disable the special handling
  of the flash messages blocks (*messages* and *global_messages*). You may need
  to disable this (and remove the related sections from the ESI layout) if you
  have another extension that alters the behaviour of the flash messages.
  * **Enable Site Crawler**: Enable to allow Turpentine to automatically warm
  the cache on cache flushes
  * **Enable Crawler Debug**: Enable debug info from the site crawler

### Servers
  * **Varnish Version**: You can explicitly choose which version of Varnish VCL
  should be used (2.1 or 3.0) or let the plugin figure it out automatically.
  Note that mixed major-version environments are not currently supported (i.e.
  one v2.1 server and one v3.0 server) but probably will be in the future (some
  of the code is there for this but not all of it).
  * **Server List**: Specify the management interfaces of each Varnish server
  you're using as HOST:PORT pairs, one per line. Note that this is different
  from the Varnish backend and main Varnish listening interface.
  * **Varnish Authentication Key**: Set the Varnish management interface auth
  key. This must match what Varnish uses byte for byte. Newlines can be encoded
  as ``\n``.
  * **Config File Location**: Set the location for the plugin to save generated
  VCLs to. ``{{root_dir}}`` is automatically replaced with Magento's base
  directory. It is **not** recommended that you set this to
  ``/etc/varnish/default.vcl`` as Magento will not likely have write access to
  that location (and probably shouldn't either). You should instead symlink
  ``/etc/varnish/default.vcl`` to the whatever you choose for this (or the default).

### Cache Purging
  * **ESI Client Cache Purge Events**: The list of events that trigger ESI cache
  purges for a specific client (session). This should only need to be changed
  if another third-party extension adds events that should trigger the ESI client
  cache clear.

##  Caching Options

### Backend
  * **Backend Host**: This should be the IP address your backend (web server)
  listens on for your site. The default of "127.0.0.1" may need to be changed
  depending on your specific configuration.
  * **Backend Port**: This is the port for the backend, where Varnish will
  connect when it needs to get something from your site. While testing
  Varnish/this plugin you will usually want to leave this as port 80 (the
  standard HTTP port) so your site remains accessible even if something goes
  wrong with Varnish or the plugin.
  * **Frontend Timeout**: This is how long Varnish will wait for Magento frontend
  requests to start responding before erroring out.
  * **Admin Timeout**: This is how long Varnish will wait for Magento backend
  (admin) requests to start responding before erroring out.
  * **Crawler IP Addresses**: A comma-separated list of IP addresses that should
  bypass Turpentine's ``frontend`` cookie requirement. Also useful for performance
  testing tools as they also typically don't support cookies.
  * **Crawler User Agents**: A comma-separated list of User-Agent regexs that
  should bypass Turpentine's ``frontend`` cookie requirement. Also useful for
  performance testing tools as they also typically don't support cookies.
  Includes Googlebot, ab (Apache Bench), siege, and [MageSpeedTest.com](http://magespeedtest.com/)
  by default.

### Normalization Options
  * **Normalize Encoding**: Enable/disable request Accept-Encoding header
  normalization. Clients (browsers) can specify the type of content encoding
  they can accept in a large number of ways. Enabling this will simplify this
  header, increasing the Varnish cache hit rate.
  * **Normalize User-Agent**: Enable/disable request User-Agent header
  normalization. Browser user-agents can vary even between installs on the same
  version and OS. Enabling this adds another header to the request
  (X-Varnish-User-Agent) containing a simplified version of the User-Agent header.
  This increases the Varnish hit-rate while still allowing the cache to vary by
  browser (including mobile browsers).
  * **Normalize Host**: Enabling this setting makes Varnish rewrite the Host
  header of a request to a specific domain. This can be helpful to prevent
  duplicate entries in the cache (for http://example.com/somepage and
  http://www.example.com/somepage for example) by making the backend see all
  requests as coming to a specific domain. Note that this setting is likely to
  break many/most multi-store setups so it's use should be carefully considered.
  * **Normalize Host Target**: If **Normalize Host** is enabled, this is the host
  to normalize requests to.

### TTLs
All TTLs should be specified in seconds.

  * **Grace Period**: Varnish will serve *expired* entries from the cache for
  this many seconds while it fetches a new object from the backend. This is also
  the ``hit_for_pass`` period for pages that Turpentine signals to not cache.
  * **Default TTL**: This is the default TTL (Time To Live) for cached pages
  in seconds.
  * **URL-based TTLs**: This setting lets you specify specific URL paths. It
  should be a list of PATTERN,TTL comma-separated pairs, one per line. Note that
  the URL paths are relative to the Magento root path and should not start with
  a ``/`` (slash). For example, to cache the home page for 20 seconds, the
  "About Us" page for 30 seconds, and all product pages for 40 seconds, you
  would do something like this:
<pre>$,20
about-us,30
products/.*,40</pre>
  * **Static File TTL**: This is the TTL for static files (things like CSS,
  Javascript, and images). See the **Static Asset Extensions** setting.
  * **ESI Global TTL**: The default TTL for globally cached ESI blocks.
  * **ESI Per-page TTL**: The default TTL for per-page cached ESI blocks.
  * **ESI Per-client TTL**: The default TTL for per-client cached ESI blocks. Note that
  this should be set relatively low to keep from using large amounts of cache
  storage.
  * **Cache Hit Extension Time**: The amount of time (in seconds) to add to an
  object's TTL on a cache hit. This lets you set the default TTLs lower while
  still keeping frequently used objects in the cache. This number should be kept
  very low since the time is added on each cache hit.

### URL-based Caching
  * **URL Blacklist**: This is a list of URL patterns (relative to the Magento
  root, one per line) that Varnish should never cache. Note that the admin
  section and API are automatically included.

### Parameter-based Caching
  * **GET Parameters**: This is a comma-separated list of GET request parameters
  (ex: ``var`` in ``http://www.example.com/somepage?var=foobar``) that will
  prevent Varnish from caching a page.

### Static Caching
  * **Force Static Asset Caching**: Enabling this setting will make Varnish cache
  requests for static assets even after the cookie that disables caching has
  been set.
  * **Static Asset Extensions**: A comma-separated list of file extensions
  (without the ``.`` (dot)) of files that should be considered static assets.
  Note that you can use regular expressions here.
