## Resources
[Add New Domain in Wordpress Engine](https://wpengine.com/support/add-domain-in-user-portal/#Add_Domain_in_User_Portal)

* GMB will set the primary domain to `client-domain`
* GMB will update the Site URL in WordPress - this will temporarily kick all users out of the backend admin until DNS is properly pointed
* GMB will provide client the CNAME and A Records
* Client will point the DNS
The “www” record is considered a subdomain, and should therefore be pointed to WP Engine with a CNAME record. You may also have to point the "www "record: 
If the “www” record exists and it points to @ or `client-domain`, then no further changes are needed.
* Add redirects to all other domains (including www.`client-domain`) to primary domain.
* Once domain is verified, go to WP-Admin, under Settings tab, change WordPress Address and Site Address to the new domain (include https://).
* GMB will add an SSL certificate that will update automatically through WPE and Let's Encrypt (this is now automatic through Advanced Network)
* After updating DNS it will begin to propagate the change throughout the internet and begin sending traffic to the WP Engine website. - Propagation can be tracked on a site such as [WhatsMyDNS.net](https://www.whatsmydns.net/). Once propagation has completed, the site is officially “live” on WP Engine and any visitor to the domain will direct to the new instance!

Once the site is live, we will be able to log in and do some immediate post launch support items such as:
- Importing 301 redirects
Reviewing 404 pages and search console
You will also gain access to the admin portal at the same time, and can continue making content updates and edits as needed!

Plugins to install in post launch:
- Google Site Kit
- Malcare Security Plugin
- Smart Plugin Manager on WPE (if not already installed)
- WP 2FA