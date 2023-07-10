This section contains information and best practices for handling the support of existing projects once they've been launched.

# What counts as support?

Support requests boil down to two scenarios:

1. Something is broken and needs to be fixed
2. Someone needs help using something we've created

Pretty much everything else counts as new work and often requires some form of scope and sales agreement.

# General WordPress Support Guidelines (grouped by hosting scenario)
## WordPress sites hosted by Up&Up

TODO: Add general guidelines for typical (hosted by us) WP support

## Client-hosted WordPress sites that ARE on WPEngine

TODO: Add general guidelines for this scenario

## Client-hosted WordPress sites that are NOT on WPEngine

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

### How to update a site using BlogVaut

  * Check latest backup in BlogVault. If it is older than a few hours, consider manually synching the site before proceeding.
  * Check how old the staging environment is / if a staging environment exists. 
    * If you're not confident that the staging environment is up to date with the production environment, then delete it and [create a new staging environment](https://blogvault.freshdesk.com/support/solutions/articles/25000015518-how-do-i-stage-my-site-using-blogvault-) from the latest backup.
  * Once you're confident the Staging environment is up to date, go ahead and deploy/test your changes using the information provided by BlogVault (On the site's details page, click the "Details" button on the "Staging" panel)
    * We recommend deploying changes using [FileZilla](https://filezilla-project.org/) as an SFTP client (TODO: Draft guide to using Filezilla)
  * Once all changes are working well in the staging environment, use [BlogVault's Merge feature](https://blogvault.freshdesk.com/support/solutions/articles/25000015525-how-do-i-merge-my-staging-site-with-actual-site-) to deploy your changes live
    * Note that in most cases, you do NOT want to merge the `/uploads` directory (selected by default in BlogVault) or database changes.
