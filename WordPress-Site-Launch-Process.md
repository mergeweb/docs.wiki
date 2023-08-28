Summary of Current Process:

## Pre-Flight

### Stakeholder Communication Plan

#### Access to Client's current site (SFTP/WPadmin etc.)
For us to move the clients existing docs/images from their media gallery into the new site we need (S)FTP access. Ask them to set up an FTP or SFTP and provide us the following:
* username
* password
* host
* port (optional)

Install Filezilla on your mac and connect with the settings above and get to wp-content/uploads and download the whole "uploads" folder

This is an example of what SFTP settings look like for use to get into WPE on our side when we go to upload the old directories:
 
![sftpSettings](https://github.com/mergeweb/docs/assets/108146318/759d219b-117a-424c-9515-785e3cdbc70a)

#### Communication with IT
The main concerns we need to share with Client IT is to make sure there are any risks tied to the DNS change of the URL. 

* Are there any known subdirectories in the url path that are outside of the current wordpress media gallery?  If so, those paths need to be moved and the files need to be relocated on the clients side as we shouldn't host non-media files on WPE
* Are there any other CMS instals int he primary domain directory path.  Something like [domain.com/intranet](http://domain.com/intranet) that may have whole separate CMS installed in the path?  If so, those will not be accessible when we go live and they will need a plan for those independent of our efforts. 
* Are there any other systems or sub domains that could be affected by pointing the main domain to a new server? 
* Are there any other systems or sites that pull information from the current site - an example would be an intranet that pulls the styles form the main site or pulls links dynamically from the main site.

### Go Live Plan
* 301 Redirects
  * Reconcile HTAccess
  * 301 Redirects XLS file
  * Import 301 redirects
* Top-level pages a11y audit (accessibility)

## Go Live


## Post Flight