# Summary of Current Process:

| :memo: TODO: This section is incomplete |
| --------------------------------------- |

| ❗ WARNING: As of 08/28/2023 this section is based on older notes and practices and should be considered an incomplete outline. |
| ------- |

## Pre-Flight
| :memo: TODO: This section is incomplete |
| --------------------------------------- |

### Stakeholder Communication Plan
| :memo: TODO: This section is incomplete |
| --------------------------------------- |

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

| :memo: TODO: This section is incomplete |
| --------------------------------------- |
The main concerns we need to share with Client IT is to make sure there are any risks tied to the DNS change of the URL. 

* Are there any known subdirectories in the url path that are outside of the current wordpress media gallery?  If so, those paths need to be moved and the files need to be relocated on the clients side as we shouldn't host non-media files on WPE
* Are there any other CMS instals int he primary domain directory path.  Something like [domain.com/intranet](http://domain.com/intranet) that may have whole separate CMS installed in the path?  If so, those will not be accessible when we go live and they will need a plan for those independent of our efforts. 
* Are there any other systems or sub domains that could be affected by pointing the main domain to a new server? 
* Are there any other systems or sites that pull information from the current site - an example would be an intranet that pulls the styles form the main site or pulls links dynamically from the main site.
* Are there any plugins they need us to install?

### Go Live Plan

### 301 Redirects
| :memo: TODO: This section is incomplete |
| --------------------------------------- |

*Set up:* 
https://docs.google.com/spreadsheets/d/1CE3UpLHDH6Amvoco8i9ybrxZBLD2S2ZBMRnAKgj8TPY/edit?usp=sharing
301

<img width="707" alt="301Setup" src="https://github.com/mergeweb/docs/assets/108146318/bb1875a7-49d7-4bbe-a6e6-b5c8abdf0d45">

*Thomas 301 Spreadsheet:*
https://docs.google.com/spreadsheets/d/1qqzExio0zbNY4akHA5uB-Dw6MRF4hIXEyPAZFkYsjb0/edit#gid=2007125400

#### Reconcile HTAccess
We need to get a copy of the clients current htaccess file.  In most cases, they may be a few redirects int he file.  In some cases, there are thousands -- and that is a mess to clean up. 

Se the attached from athens below and you will see only a few redirect paths that we had to tak into consideration.  THe issue with an htaccess file is you have no idea how old a redirect is so I try to review each one to make sure they are still active and then manually add to the new file.  

#### 301 Redirects XLS file
| :memo: TODO: This section is incomplete |
| --------------------------------------- |

#### Import 301 redirects
| :memo: TODO: This section is incomplete |
| --------------------------------------- |
Import into Redirection plugin using their column format with a csv file. 

### Top-level pages a11y audit (accessibility)
| :memo: TODO: This section is incomplete |
| --------------------------------------- |

## Go Live
| :memo: TODO: This section is incomplete |
| --------------------------------------- |

* Create Production Environment
* Point DNS
* Change WP Production URL
* SSL Cert File
* Confirm site is live 

## Post Flight
| :memo: TODO: This section is incomplete |
| --------------------------------------- |

* Plugin installs
  * Client requested plugins
  * Add keys for paid plugins
* Analytics Setup
  * Install Google Tag Manager
  * Connect Google Analytics
  * Connect Google Search Console
    * Be sure to add sitemaps manually
  * Add IP filters
  * Confirm real-time analytics are working
  * Uncheck Discourage Search Engines
* Scan for dead links and missing images (via ScreamingFrog SEO tool)
* Backlink Reclaim (_Note: Unclear if this is something we need to keep doing. See [this ClickUp task](https://app.clickup.com/t/2n077ur) for notes on past practices)
  * Page not Found Report
  * Add Redirects to Redirection Plugin

## 30 days Post-launch
  * Check Google Search Console for errors, 301s etc.
  * Review analytics to make sure they are working as intended
