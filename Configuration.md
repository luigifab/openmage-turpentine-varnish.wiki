Many of the options should be self-explanatory but we'll walk through them for the sake of complete-ness. All of the configuration is done through Magento's standard ``Admin > System > Configuration`` menu, in the *Varnish Options* and *Caching Options* pages of the **Turpentine** section.

Once you're done configuring, head over to the Usage page.

## Varnish Options
### Backend
  * **Backend Host**: This should be the IP address your backend (web server) listens on for your site. The default of "127.0.0.1" may need to be changed depending on your specific configuration.
  * **Backend Port**: This is the port for the backend, where Varnish will connect when it needs to get something from your site. While testing Varnish/this plugin you will usually want to leave this as port 80 (the standard HTTP port) so your site remains available even if something goes wrong with Varnish or the plugin.

### Servers
  * **Varnish Version**: You can explicitly choose which version of Varnish VCL should be used (2.1 or 3.0) or let the plugin figure it out automatically. Note that mixed major-version environments are not currently supported (i.e. one v2.1 server and one v3.0 server) but probably will be in the future (some of the code is there for this but not all of it).
  * **Server List**: Specify the management interfaces of each Varnish server you're using as HOST:PORT pairs, one per line. Note that this is different from the Varnish backend and main Varnish listening interface.
  * **Config File Location**: Set the location for the plugin to save generated VCLs to. ``{{root_dir}}`` is automatically replaced with Magento's base directory. It is *not* recommended that you set this to ``/etc/varnish/default.vcl`` as Magento will not likely have write access to that location (and probably shouldn't either).

### Debugging
  * **Debug Headers**: Enable or Disable Varnish debug headers. The debug headers will allow you to see whether a request was a cache hit or miss. Note that disabling the debug headers will also remove some other fingerprint-type headers that will help hide the presence of Varnish.