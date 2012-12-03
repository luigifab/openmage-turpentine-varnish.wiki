### I installed Turpentine but siege/ab/etc aren't showing a speed increase!

By default, Turpentine passes requests without *frontend* cookies through to
Magento so they can get a new session. Most performance testing tools and crawlers
don't support cookies, so all of their requests get passed through, negating the
Varnish caching. If you want to benchmark your site, add the IP addresses you will
be using the testing tools from to the ``Crawler IPs``, then re-apply the Varnish
Configuration to let requests from those IP addresses bypass the *frontend*
cookie requirement.

### How do I "warm" the cache?

You can use a crawler (I believe there are Magento extensions that will do this)
on the site after adding the crawler's IP address to the ``Crawler IPs`` setting.

### Will Turpentine work in a shared hosting environment?

This depends on the specific environment but probably not. Turpentine requires
management access to the Varnish daemon to apply it's generated configuration
and most shared hosts are not going to allow this.

### I added the Varnish secret key but Turpentine still can't talk to Varnish!

The ``Varnish Authentication Key`` has to match what Varnish uses byte for byte. On some
distro packages Varnish will use the contents of ``/etc/varnish/secret`` by,
which by default contains a UUID **with a newline at the end**. The newline must
be added in the config option by using ``\n`` in it's place. For example:

~~~~
# cat /etc/varnish/secret
754bca59-a8ed-4057-95fa-6d4c73d09e62
#
~~~~

Note that the prompt is on the next line, that means there is a newline at the
end of the file, so the contents of the ``Varnish Authentication Key`` setting
should look like ``754bca59-a8ed-4057-95fa-6d4c73d09e62\n``.

### I'm getting a timeout error when trying to apply the VCL or flush the cache!

You probably added Varnish's *listening* port to the ``Server List`` option instead of the *management* port. The listening port is where Varnish listens for external requests (usually on port 80 or 8080), the management port is where Varnish listens for admin commands (usually on port 6082).

### I upgraded the extension and all my settings got reset!

In the course of adding the ESI support Turpentine's settings were renamed (v0.1.0),
which causes them to be reset to their default value. As the extension is still
in beta I didn't feel it was worthwhile to try and preserve the old settings.
This will hopefully be the only time this happens but no promises!

### I upgraded and now I can't find the Varnish Management page in the admin!

This page was removed in version 0.1.4 in favor of more tightly integrating with
Magento's built-in UI. Varnish page and ESI blocks cache can now be cleared in
the same way as Magento's other cache types (via the Cache Management page), and
saving settings after making changes to the Varnish Options or Caching Options
will apply and save the Varnish configuration. The Varnish configuration can
still be downloaded, see the "Download Varnish Config" button on the Cache
Management page.
