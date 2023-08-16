This section contains information and best practices for handling the support of existing projects once they've been launched.

# What counts as support?

Support requests boil down to two scenarios:

1. Something is broken and needs to be fixed
2. Someone needs help using something we've created

Pretty much everything else counts as new work and often requires some form of scope and sales agreement.

# General WordPress Support Guidelines (grouped by hosting scenario)

## Sites hosted by Up&Up

TODO: Add general guidelines for typical (hosted by us) WP support

## Client-hosted sites that ARE on WPEngine

TODO: Add general guidelines for this scenario

## Client-hosted sites that are NOT on WPEngine

Some clients with support contracts elect to host their site themselves or with a third-party other than WPEngine. In these cases, we use [BlogVault](https://blogvault.net/) to provide the following essential services:
  
  * Automated backups
  * Easy restoration from backups
  * A sandbox development environment for making/testing changes before deployment
  * A reliable and easy way to deploy changes from the sandbox to the production (live) environment

### Logging in to BlogVault

BlogVault log-ins are tied to your work email address (and are therefore NOT in 1Pass). If you need access, ask your supervisor to invite you. 

### Adding a site to BlogVault

If the site you are making changes to has not been added to BlogVault yet, you can log in to BlogVault and add a new site under their free trial (7 days). Bare minimum, you will need to have the URL for the new site and a log-in to the site's WP Administration panel. You can install the [BlogVault Plugin](https://wordpress.org/plugins/blogvault-real-time-backup/) on the new site ahead of time if you wish.

BlogVault will automatically create the initial backup once a site is successfully added.

*IMPORTANT:* Make sure you request help from someone with a company credit card and add a paid plan as soon as possible after adding the site. This is usually handled by the Office Manager and tied to the billing@upandup.agency account. The support agreement should dictate the level of BlogVault plan necessary. In most cases, the "Basic" plan ($89/yr) is what's needed.

For more information on adding sites to BlogVault, see [BlogVault Docs: How do I add more websites on BlogVault?](https://blogvault.freshdesk.com/support/solutions/articles/25000015575-how-do-i-add-more-websites-on-blogvault-)

### How to set up Local Environment with BlogVault
[Todo: update this]
Short version,"by hand" process would be:
 - Spin up a blank WP site in Local
 - SFTP files in from BlogVault sandbox
 - Import DB using MySQL workbench or similar tool
 - Perform search/replace on db using MySQL workbench or similar tool

See Resources:
[Import/Export a WordPress Site](https://localwp.com/help-docs/getting-started/how-to-import-a-wordpress-site-into-local/)
[WP Migrate Lite](https://wordpress.org/plugins/wp-migrate-db/)


### How to update a site using BlogVaut

  * Check latest backup in BlogVault. If it is older than a few hours, consider manually synching the site before proceeding.
  * Check how old the staging environment is / if a staging environment exists. 
    * If you're not confident that the staging environment is up to date with the production environment, then delete it and [create a new staging environment](https://blogvault.freshdesk.com/support/solutions/articles/25000015518-how-do-i-stage-my-site-using-blogvault-) from the latest backup.
  * Once you're confident the Staging environment is up to date, go ahead and deploy/test your changes using the information provided by BlogVault (On the site's details page, click the "Details" button on the "Staging" panel)
    * We recommend deploying changes using [FileZilla](https://filezilla-project.org/) as an SFTP client (TODO: Draft guide to using Filezilla)
  * Once all changes are working well in the staging environment, use [BlogVault's Merge feature](https://blogvault.freshdesk.com/support/solutions/articles/25000015525-how-do-i-merge-my-staging-site-with-actual-site-) to deploy your changes live
    * Note that in most cases, you do NOT want to merge the `/uploads` directory (selected by default in BlogVault) or database changes.

# Transfering Sites to New Hosting

## How to transfer a WPEngine site from an Up&Up account to a client account

### If the site is already live

Since the site is already live, you need to open a ticket with WPE support and they will handle the transfer. The chat bubble on the WPE administrative dashboard is a great way to do this, but you can contact them in any way you want.

_Note: All PINs must be an *Owner* or *Full (with billing)* level user role. For more information, see [this article](https://wpengine.com/support/verifying-your-user-portal-account-when-contacting-support/)_

You will need the following to complete a transfer request:
1. Environment name(s) to be transferred
2. Support Pin of the environment being transferred 
3. Name of the account we're moving the environment to
4. Support Pin for the receiving account 

#### Recommended instructions for the client:
```
To move your site to your own account on WPEngine, please do the following:
1. Sign up for the desired plan on WPEngine_
   * When selecting a plan, keep in mind that your site currently has an average of around {Insert value from WPE Dashboard}, with a current 30-day total of {Insert value from WPE Dashboard}, and storage use of about {Insert value from WPE Dashboard}GB.
2. Send Up&Up the following information:
   * Name of the account we’re moving the environment to
   * Support Pin for the receiving account - If you need help finding your PIN, please see [this article](https://wpengine.com/support/verifying-your-user-portal-account-when-contacting-support/)

We’ll take it from there, let you know when the transfer is complete, and make sure you’re informed of any necessary follow-up actions afterward.
```
 
