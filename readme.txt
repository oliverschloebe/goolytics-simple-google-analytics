=== Goolytics - Simple Google Analytics ===
Contributors: Alphawolf
Donate link: https://www.schloebe.de/donate/
Tags: analytics, web tracking, dsgvo, gdpr, usercentrics
Requires at least: 6.7
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: trunk
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A simple Google Analytics solution that works without slowing down your WordPress installation.

== Description ==

I needed to have a clean and small plugin that offers data protection options for users running sites in Germany.
Unlike many other Google Analytics plugins it offers to anonymize IPs as it's neccessary for german users in order to have the GA code respect german data protection rules.

**Features:**

* Simple and guided setup
* Lightweight and fast
* Anonymize IP (recommended for german users to respect german/european data protection rules according to DSGVO/GDPR)
* Usercentrics support (recommended for german users to respect german/european data protection rules according to DSGVO/GDPR)

[Developer on X](https://x.com/wpseek "Developer on X") [Developer on Bluesky](https://bsky.app/profile/cyberblitzbirne.bsky.social "Developer on Bluesky")

**Included languages:**

* English
* German (de_DE) (Thanks to me ;-))
* Spanish (es_ES) (Spanish translation by [Ibidem Group](https://www.ibidem-translations.com))

**Looking for more WordPress plugins? Visit [www.schloebe.de/portfolio/](https://www.schloebe.de/portfolio/)**

== Frequently Asked Questions ==

None. Yet.

== Installation ==

1. Download the plugin and unzip it.
1. Upload the folder goolytics/ to your /wp-content/plugins/ folder.
1. Activate the plugin from your WordPress admin panel.
1. Installation finished.

== Changelog ==

= 1.1.5 =
* Minimum required WordPress version is now 6.7
* WordPress 7.2 compatibility

= 1.1.4 =
* WordPress 7.1 compatibility
* Security hardening release
* Added direct file access protection (ABSPATH check) to all plugin files
* Escaped the Google Analytics ID in the settings page input field and in the frontend tracking code output
* Added sanitization callbacks for the Anonymize IP and Usercentrics options
* Hardened the "More plugins by this author" JSONP output against markup injection (HTML-escaped fields, restricted links to http/https)
* Minor cleanup: strict comparison for the settings page check

= 1.1.3 =
* WordPress 6.9 compatibility

= 1.1.2 =
* Fixed Admin+ Stored XSS vulnerability

= 1.1.1 =
* Localization preparations for translate.wordpress.org

= 1.1.0 =
* Switched from old ga.js-Code to Global Site Tag / Universal Analytics.
* Added Usercentrics support (including e-recht24.de's Usercentrics consent tool!)

= 1.0.6 =
* WordPress 5.3 compatibility

= 1.0.5 =
* WordPress 4.8 compatibility

= 1.0.4 =
* WordPress 4.7 compatibility
* PHP 7 compatibility

= 1.0.3 =
* Settings page visual improvements (Thanks pixelkicks!)

= 1.0.2 =
* Settings page visual improvements

= 1.0.1 =
* 'Redefining already defined constructor' bug that occured on several configurations
* WP 3.8 compatibility

= 1.0 =
* Initial release

== Screenshots ==

1. Admin Options Page
