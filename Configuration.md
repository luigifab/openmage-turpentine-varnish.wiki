Many of the options should be self-explanatory but we'll walk through them for
the sake of complete-ness. All of the configuration is done through Magento's
standard ``Admin > System > Configuration`` menu, in the *Varnish Options* and
*Caching Options* pages of the **Turpentine** section.

Once you're done configuring, head over to the
[Usage](/nexcess/magento-turpentine/wiki/Usage) page.

## Varnish Options
### Backend
  * **Backend Host**: This should be the IP address your backend (web server)
  listens on for your site. The default of "127.0.0.1" may need to be changed
  depending on your specific configuration.
  * **Backend Port**: This is the port for the backend, where Varnish will
  connect when it needs to get something from your site. While testing
  Varnish/this plugin you will usually want to leave this as port 80 (the
  standard HTTP port) so your site remains available even if something goes
  wrong with Varnish or the plugin.

### Servers
  * **Varnish Version**: You can explicitly choose which version of Varnish VCL
  should be used (2.1 or 3.0) or let the plugin figure it out automatically.
  Note that mixed major-version environments are not currently supported (i.e.
  one v2.1 server and one v3.0 server) but probably will be in the future (some
  of the code is there for this but not all of it).
  * **Server List**: Specify the management interfaces of each Varnish server
  you're using as HOST:PORT pairs, one per line. Note that this is different
  from the Varnish backend and main Varnish listening interface.
  * **Config File Location**: Set the location for the plugin to save generated
  VCLs to. ``{{root_dir}}`` is automatically replaced with Magento's base
  directory. It is *not* recommended that you set this to
  ``/etc/varnish/default.vcl`` as Magento will not likely have write access to
  that location (and probably shouldn't either).

### Debugging
  * **Debug Headers**: Enable or Disable Varnish debug headers. The debug
  headers will allow you to see whether a request was a cache hit or miss. Note
  that disabling the debug headers will also remove some other fingerprint-type
  headers that will help hide the presence of Varnish.

##  Caching Options
Except for the **Cache Cookie Control** and **Automatic Purging** settings, these
options only affect the generated VCL rather than making a change to Magento's
behaviour and so will only take effect once the new VCL has been applied.

### General Options
  * **Caching Status**: Enable or disable Varnish caching. This is a VCL setting
  so it won't take effect until the new VCL is applied.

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
  browser.
  * **Normalize Host**: Enabling this setting makes Varnish rewrite the Host
  header of a request to a specific domain. This can be helpful to prevent
  duplicate entries in the cache (for http://example.com/somepage and
  http://www.example.com/somepage for example) by making the backend see all
  requests as coming to a specific domain. Note that this setting is likely to
  break many/most multi-store setups so it's use should be carefully considered.

### TTLs
  * **Default TTL**: This is the default TTL (Time To Live) for cached objects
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

### Automatic Purging
  * **Automatic Purge Events**: This is a list of Magento events (one per line)
  that should trigger automatic cache purges. These events must include a
  *data_object* that has a ``getUrlPath`` method. Unfortunately there is
  currently no easy way to easy way to discover these events so if you aren't
  sure what this means or how to do it, you should have your developer or
  development team help.

### Cache Cookie Control
  * **Cache Disabling Events**: This is a list of Magento events that will
  cause the Varnish cache disabling cookie to be set. As with the **Automatic
  Purge Events** setting, if you aren't sure what these are you should talk to
  your developer. The default events should cover most Magento setups, new
  events would only be needed if another extension adds something to the frontend
  that shouldn't be cached.
  * **Set Initial Cookie**: Pass the first request for a visitor through to the
  backend so the frontend cookie is set. If this is disabled, the
  ``Web > Browser Capabilities Detection > Redirect to CMS-page if Cookies are Disabled``
  option must also be disabled or visitors will not be able to do session-based
  actions (like adding products to the cart). Disabling this option will slightly
  improve site performance as the first page a visitor sees can be served from
  cache. Additionally, do **NOT** disable this on PHP 5.2 or session-based actions
  will not work correctly (read: at all).
