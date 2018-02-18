_**DRAFT**_

## WAISN Tech Team

February 17, 2018

# Context

Washington Immigrant Solidarity Network is a coalition of immigrant and refugee rights organizations around the state of Washington. See https://waisn-dev.org/about

As the public face of a coalition, our web site lives in an ecosystem of all the web sites of our member and related organizations. See https://waisn-dev.org/member-groups

A few of the bigger ones:

•	21 Progress - 21progress.org

•	Casa Latina – casa-latina.org

•	Colectiva Legal del Pueblo - colectivalegal.org

•	El Centro de la Raza - elcentrodelaraza.org

•	Northwest Immigrant Rights Project - www.nwirp.org

•	OneAmerica – weareoneamerica.org

•	Washington Community Action Network – washingtoncan.org

•	Washington Dream Coalition – undocuwa.org

•	Washington State Labor Council – wslc.org

One consequence is that, when possible, the WAISN site should link to content of our member groups, serving as an aggregator and curator, rather than trying to reinvent information that they already cover well.
WAISN is also part of a national movement. A few sites:

•	Alabama Coalition for Immigrant Justice - acij.net

•	American Immigration Council Policy Center - immigrationpolicy.org

•	National Day Laborers Organizing Network – ndlon.org

•	National Employment Law Project - nelp.org

•	National Immigrant Law Center – nilc.org

•	United We Dream – unitedwedream.org

Reviewing these can provide a sense of the look & feel, information architecture, content and functionality of sister web sites. We don’t necessarily have to do what they do, but we can grab good ideas from them, and use them to scope out the kinds of information and services that web sites for allied groups are providing.

# Social Media

WAISN also has an active Facebook site - facebook.com/WAimmigrantsolidaritynetwork

We have been using Facebook as the main location to post meetings, events, some campaign information, and some news.
The web site and Facebook site should be coordinated and integrated as much as possible. Generally, Facebook sites are places for getting out the most current information and happenings, while web sites are repositories for information that won’t change rapidly. But web sites should also spotlight the most important things that are going on.

Two possible approaches:

•	Embed the n most recent Facebook posts on the web site (probably on the home page).

•	Post the information from Facebook posts on the web site, but in format particular to the site, with more information and background.

•	Some combination of these two approaches

All meetings and events posted on Facebook should also be posted on the WAISN calendar - teamup.com/ks4cea716fd4ea0483

# Basic Information

The WAISN site runs on WordPress hosted on Linux.

## Domains

•	waisn-dev.org – development, testing and staging

•	waisn.org – will be live site. Currently resolves to …

•	waimmigrantsolidaritynetwork.org - live site (to be transferred from GoDaddy). Will resolve to waisn.org

## Web Site Hosting

Host: SiteGround – siteground.com

Plan: GrowBig – https://www.siteground.com/features/wordpress-hosting.htm

Account: in name of Alma Gutierrez, Colectiva Legal del Pueblo

User Area (must log in) - https://ua.siteground.com

cPanel: Most admin functionality is here. Access from red “Go to CPanel” button on User Area, or My Accounts page - https://ua.siteground.com/my_account.htm

SiteGround File Manager - Allows upload and download of files: cPanel: Files | File Manager

SiteGround FTP Accounts: In cPanel: Files | FTP Accounts

•	FTP Server: ftp.waisn-dev.org

•	Path: /home/waisndev/public_htm

FileZilla - free FTP client and server: filezilla-project.org/download.php?type=client

## WordPress on SiteGround

Dev Site - https://waisn-dev.org

Dev Site Dashboard - https://waisn-dev.org/wp-admin

Public Site Dashboard - https://waisn.org/wp-admin (needs to be transferred from GoDaddy)

Theme: Twenty Sixteen - https://waisn-dev.org/wp-admin/themes.php (under Appearance | Themes)

Menus: https://waisn-dev.org/wp-admin/nav-menus.php (under Appearance | Menus)

Sidebar and Bottom Content – Widgets: https://waisn-dev.org/wp-admin/widgets.php (under Appearance | Widgets)

### Plugins

https://waisn-dev.org/wp-admin/plugins.php

These plugins, now activated on our WordPress installation, may be useful for transferring the site to the public domain, and afterwards for staging and propagating new and updated content.

WP Clone plug-in: https://wordpress.org/plugins/wp-clone-by-wp-academy

Duplicator plug-in - Migrations and back-ups made easy: https://wordpress.org/plugins/duplicator

### WordPress Tools

In CPanel | WordPress Tools | WordPress Toolkit

Change Website Domain - With this tool you can reconfigure your website to work with a new domain/URL. Useful when you need to reconfigure your application to work with a new domain or a subfolder/subdomain of the current domain.

Move Installation - This tool allows you to easily move non-multisite installations to another folder. Useful for quickly switching from a development to a live site and vice versa.

### WordPress Documentation

WordPress Codex - Moving WordPress - https://codex.wordpress.org/Moving_WordPress

WordPress Codex - WordPress Backups - https://codex.wordpress.org/WordPress_Backups

WordPress Codex - Backing Up Your WordPress Files - https://codex.wordpress.org/Backing_Up_Your_WordPress_Files

(SiteGround Staging - only for GoGeek accounts - siteground.com/blog/siteground-staging)

# Basic Maintenance

## HTTPS

SiteGround (GrowBig plan) automatically sets up certs and implements SSL, so all URLs resolve to using HTTPS.

## Backup & Restore

In cPanel: Backups Manager | Backup restore

SiteGround (GrowBig plan) automatically does 30 backups per day.

Before making major changes, do a manual backup of the site.

At some interval, maybe monthly or weekly after major changes, we should do a site backup to save locally.

Docs: https://www.siteground.com/tutorials/cpanel/backup-restore-tool

WinSCP - file manager and SFTP / FTP client for Windows - https://winscp.net/eng/index.php

WordPress Codex - WordPress Backups - https://codex.wordpress.org/WordPress_Backups

## Updating Platform

SiteGround (GrowBig plan) offers automatic updating of WordPress and plugins, which is turned on.

Dashboard: Notifications for any updates will be visible. Manually approve them.

Updates must be approved by admin, who should log at least weekly into WordPress to check for them

## Staging for Web Site

Staging enables webmasters and editors to update the live site (waisn.org) from the staging site (waisn-dev.org). Changes made first on the staging site can be tested and content approved before going live.

We need to figure out a standard procedure for staging, that is, updating the live site from the staging site. We should first try:

The WP Clone plug-in and Duplicator plug-in may be useful for this.

(Note: The WP Staging plug-in: DB & File Duplicator & Migration - https://wordpress.org/plugins/wp-staging - does not appear useful unless you buy the paying version.)

# Documentation

## Domain Management

How to transfer my domain to Siteground - siteground.com/kb/transfer-domain-siteground

How to transfer my WordPress from one host to another? - siteground.com/kb/how_to_transfer_my_wordpress_from_one_host_to_another

How can I use an additional domain under the same hosting plan? - https://www.siteground.com/kb/how_can_i_use_an_additional_domain_under_the_same_hosting_pl

Domain Comparison: Parked vs Addon Domains - https://www.siteground.com/kb/domain_comparison_parked_vs_addon_domains

Addon Domains Tutorial - https://www.siteground.com/tutorials/cpanel/addon-domains

Parked Domains Tutorial - https://www.siteground.com/tutorials/cpanel/parked-domains

Does SiteGround support Domain Mapping? - https://www.siteground.com/kb/siteground-support-domain-mapping

Simple domain name masking - https://www.siteground.com/kb/simple_domain_name_maskingHow to switch my primary domain name with my addon domain?

How to switch my primary domain name with my addon domain? - https://www.siteground.com/kb/how_to_switch_my_primary_domain_name_with_my_addon_domain

How to use my account with more than one domain name - https://www.siteground.com/kb/how_to_use_my_account_with_more_than_one_domain_name

How to transfer my WordPress from one host to another? - https://www.siteground.com/kb/how_to_transfer_my_wordpress_from_one_host_to_another

## WordPress

Documentation - codex.wordpress.org

Support Forums - wordpress.org/support
