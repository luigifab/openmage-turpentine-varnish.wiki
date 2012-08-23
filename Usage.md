Once the plugin has been configured, it is time to apply that configuration to
Varnish! Varnish is controlled from Magento via the ``Admin > System > Varnish
Management`` page.

### Cache Management
  * **Flush Varnish Cache**: This flushes all URLs in the Varnish cache.
  * **Flush URL Pattern**: You can use this to flush specific URLs by specifying
  a regular expression relative to the Magento root path (which is automatically
  prefixed to the pattern).
  * **Flush Content Type**: Flush cached objects by their content type. For
  example, you can flush all CSS files by specifying ``text/css``.

### Config Management
Note that all of these actions are independent of each other, you do not need to
do *Save Varnish Config* before *Apply Varnish Config* or anything like that.

  * **Apply Varnish Config**: Generate and apply the Varnish VCL on the fly.
  No restart of Varnish or changing of Varnish's default VCL is required.
  * **Save Varnish Config**: Generate and save the Varnish VCL to the path set
  in the **Config File Location** option. This could be used to start the Varnish
  server(s) pre-configured so that you don't have to apply the VCL after a server
  reboot.
  * **Download Varnish Config**: Download the generated VCL. Useful if you want
  to take a look at the VCL before applying it.
