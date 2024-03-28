If you are launching or updating a site within Wordpress Engine, follow these steps:

* Make a backup of current site and _new_ site

**** Make an Archive site (transferable site):
* Make new instance in Wordpress Engine of the current site as a transferable site. This will allow full access, but is free and will not be billable.
* Make a zip file of current site's latest backup. (More info [here](https://wpengine.com/support/restore/#Download_a_Backup))
> * [How to make a transferable site](https://wpengine.com/support/transfer-wp-engine-environment/)
> * Select "Copy from an existing environment"
> * Select current PRD site.

**** Replace STG environment in current site, and replace with new site
* If old STG and DEV environments exist, delete.
* Make new instance of STG in current site.
> * **_IMPORTANT:_** Select "Copy from an existing environment" and select the new site

**** Copy STG env to PRD site
> * Navigate to the (new) STG dashboard in the current site environment
> * Select "Copy environment"
> * Copy everything, database, and all.
> * For more help, use this [resource](https://wpengine.com/support/copy-site/)
