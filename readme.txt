=== Easy Image Optimizer ===
Contributors: nosilver4u
Tags: image, resize, webp, lazy load, optimize
Tested up to: 7.2
Stable tag: 4.4.2
License: GPLv3

Easily speed up your website to increase conversions. Properly compress and size/scale images. Includes lazy load and WebP/AVIF auto-convert.

== Description ==

Want to get more visitors and customers? Easy Image Optimizer helps you quickly and easily speed up your website so you can focus on doing what you love.
One-click activation enables you to optimize your images by efficiently encoding and properly sizing images. It also includes lazy loading to defer offscreen images and automatic WebP/AVIF conversion for even more speed.

Easy Image Optimizer will optimize your site automatically by replacing all your image URLs with CDN-based URLs to deliver your content as fast as possible.
Beyond image optimization, it will also speed up the delivery of your CSS, JS (JavaScript), and font resources, by minifying them and delivering them through a speedy CDN (Content Delivery Network).

= Support =

If you need assistance using the plugin, please visit our [Support Page](https://ewww.io/contact-us/).
The Easy Image Optimizer is developed at https://github.com/nosilver4u/easy-image-optimizer

You may report security issues through our Patchstack Vulnerability Disclosure Program. The Patchstack team helps validate, triage and handle any security vulnerabilities. [Report a security vulnerability.](https://patchstack.com/database/vdp/easy-image-optimizer)

= Translations =

If you would like to help translate this plugin (new or existing translations), you can do so here: https://translate.wordpress.org/projects/wp-plugins/easy-image-optimizer
To receive updates when new strings are available for translation, you can signup here: https://ewww.io/register/

== Installation ==

1. Install the plugin through the built-in WordPress plugin installer, or upload the "easy-image-optimizer" plugin to your /wp-content/plugins/ directory.
1. Activate the plugin through the 'Plugins' menu in WordPress.
1. Start a free trial subscription for Easy Image Optimizer at https://ewww.io/easy/
1. Link your site at https://ewww.io/manage-sites/
1. Visit the settings page to complete activation.
1. Done!

== Frequently Asked Questions ==

= Does the plugin replace existing images? =

No, all optimization is performed transparently on our network of cloud servers, and your image URLs are automatically updated to point to the optimized images.

= What if something breaks? =

Don't panic, just disable the plugin and [contact us](https://ewww.io/contact-us/). All changes made by the plugin are automatically reverted when you disable the plugin.

== Screenshots ==

1. Plugin settings page before activation.
2. Plugin settings when active.

== Changelog ==

* If you would like to help translate this plugin in your language, get started here: https://translate.wordpress.org/projects/wp-plugins/easy-image-optimizer/

= 4.4.2 =
*Release Date - December 4, 2024*

* security: prevent stored XSS

= 4.4.1 =
*Release Date - December 2, 2026*

* security: prevent yet another XSS attack vector

= 4.4.0 =
*Release Date - November 10, 2026*

* added: eio_lazy_noscript filter to modify/suppress noscript fall-back elements
* changed: Add Missing Dimensions no longer fills in height/width if only one dimension is missing
* fixed: Easy IO skips manually generated srcset attributes with relative URLs
* fixed: Easy IO only rewrites first background image in a CSS property when parsing internal style elements
* fixed: regression in Easy IO handling of style attributes causes HTML entities to be double-encoded
* security: HTML attribute parsing is now stricter and more secure
* security: further hardening of stored XSS fix, reported by Charles Vosburgh and Intrudify
* removed: support for PHP 8.1

= 4.3.8 =
*Release Date - September 1, 2026*

* security: ensure all CDN image URLs are properly escaped to prevent XSS

= 4.3.7 =
*Release Date - August 20, 2026*

* fixed: Easy IO modifies URLs in REST API endpoints used by media uploader in WP 7.1
* fixed: Auto-scaling sometimes makes images too large (or too small) when CSS width is set to `auto`

= 4.3.6 =
*Release Date - July 29, 2026*

* fixed: PHP notices in BuddyPress/BuddyBoss compatibility functions
* fixed: use WP_Filesystem instead of direct PHP filesystem calls where possible

= 4.3.5 =
*Release Date - July 16, 2026*

* fixed: some front-end options not autoloaded
* security: prevent authenticated XSS

= 4.3.4 =
*Release Date - June 4, 2026*

* fixed: JS/CSS URLs created by WP Rocket are not delivered via Easy IO CDN

= 4.3.3 =
*Release Date - May 6, 2026*

* added: filters for plugins that offload media to cloud storage to integrate with S3 detection, props @alessandrocarrera
* fixed: performance regression when Lazy Load checks parent elements for skip-lazy exceptions

= 4.3.2 =
*Release Date - February 10, 2026*

* fixed: Easy IO domain not reset after site URL is updated
* fixed: PHP 8.5 compatibility
* fixed: PHP warnings and notices

= 4.3.1 =
*Release Date - December 4, 2025*

* fixed: Lazy Load auto-sizing makes images too small when screen size changes
* fixed: failure to decode CSS background images contained in encoded quotes (&apos;)

= 4.3.0 =
*Release Date - November 18, 2025*

* added: Lazy Load support for background images in external CSS files
* added: View CDN bandwidth usage on settings page
* changed: Lazy Load checks parent element for skip-lazy class
* changed: Lazy Load auto-sizing honors High DPI setting
* changed: Easy IO fills in 450px wide image when responsive (srcset) images have a gap
* improved: Lazy Load performance when searching for img elements
* improved: Lazy Load placeholder generation is faster and works better with Safari
* fixed: Lazy Load for iframes breaks WP Remote Users Sync plugin

= 4.2.1 =
*Release Date - August 26, 2025*

* fixed: Some preload URLs not updated

= 4.2.0 =
*Release Date - July 15, 2025*

* added: Easy IO support for dynamic cropping (crop=1) on WordPress.com sites
* fixed: PHP warnings related to HTML parsing
* fixed: PHP warnings when link URLs contain special regex characters

= 4.1.0 =
*Release Date - March 26, 2025*

* added: exclude private BuddyBoss media from Easy IO with page:buddyboss exclusion
* added: ability for 3rd party plugins to hook into Lazy Load HTML parser
* changed: improved performance of custom *_option functions on multisite
* fixed: Easy IO rewriting some URLs when full page exclusions are used

= 4.0.0 =
*Release Date - November 26, 2024*

* added: Above the Fold setting for Lazy Load (previously EIO_LAZY_FOLD override)
* changed: gravatar images excluded from Above the Fold/EIO_LAZY_FOLD counts
* fixed: Easy IO adding images to srcset combined with broken WooCommerce gallery thumbnails causes oversized image sizes to be loaded
* fixed: Easy IO srcset filler using incorrect width for calculations

= Earlier versions =
Please refer to the separate changelog.txt file.

== Credits ==

Written by Shane Bishop of [Exactly WWW](https://ewww.io). Special thanks to my [Lord and Savior](https://www.iamsecond.com/). Easy IO and HTML parsing classes based upon the Photon module from Jetpack.
