&#91;&nbsp; _Home_ &nbsp;&#93;&#91;&nbsp; [Plugins](/martindubenet/Wordpress/wiki/Plugins) &nbsp;&#93;&#91;&nbsp; [Functions](/martindubenet/Wordpress/wiki/Functions) &nbsp;&#93;&#91;&nbsp; [MySQL setup](/martindubenet/Wordpress/wiki/Setup-MySQL-for-local-Wordpress-development) &nbsp;&#93;

# ![wiki tab](https://martindube.net/assets/img/ext/github_wiki-martindubenet_heading--02.svg) WordPress
> ![autoportrait](https://martindube.net/assets/img/MartinDube-autoportrait-sketch2021.svg)<br/>
> _Welcome to my shared personnal notes. Navigate the **sidebar menu** to find all my precious documents. Search for keywords._

&nbsp;


#### Origins

On May 27h 2003 [Matt Mullenweg](https://en.wikipedia.org/wiki/Matt_Mullenweg) annonced the availability of the first version of WordPress. Since then Mullenweg founded [Automattic](https://automattic.com/about/) as corporation supervising the « Wordpress.COM » service while leaving the « Wordpress.ORG » as a PHP Open Source solution to be develop by the community.


&nbsp;

## Installing Wordpress.org

* `/wp-admin/install`
* `/wp-login.php`

### 1) Edit Post [Category id #1](###/wp-admin/term.php?taxonomy=category&tag_ID=1)

Cause nobody wants to publish within a non sense «**~Uncategorized~**» category, go and either **edit** the default category `name` and `slug` or create multiple categories if if you plan to publish more than just a blog post.

> Note: _The plural form is recommended since a category by nature contains multiple posts._

|| Original | English | French |
| :--- | :--- | :--- | :---
| Name | ~_Uncategorized_~ | _News_ | _Actualités_
| Slug | ~`uncategorized`~ | `news-post` | `actualites`

### 2) Delete or edit [Post id #1](###/wp-admin/edit.php)

> _Nobody wants the default «Hello World!» post online on their public site._

### 3) Edite existing [Page (post id #2)](###/wp-admin/post.php?post=2&action=edit)

1. Rename the title « Home »,
1. Replace the selected ~`Default`~ template by `Front page`,
1. Rename the slug to `home`.

### 4) Common Settings for Canadians

| nav | option
| :--- | :---
| [General](###/wp-admin/options-general.php) ➥ Site Title | _Your brand name (NOT the domain)_
| [General](###/wp-admin/options-general.php) ➥ Tagline | _A maximum of 66 characters to describe what this site is about_
| [General](###/wp-admin/options-general.php) ➥ Timezone | `New-York` _for Montrealers_
| [General](###/wp-admin/options-general.php) ➥ Date format | `Y-m-d`
| [General](###/wp-admin/options-general.php) ➥ Time format | `H:i`
| [Writing](###/wp-admin/options-writing.php) ➥ Default Post Category | _Anything but «Uncategorized»_
| [Reading](###/wp-admin/options-reading.php) ➥ Your homepage displays | ⦿ `A static page (select below)` ➥ _Choose your Home page_
| [Discussion](###/wp-admin/options-discussion.php) ➥ Other comment settings | ☑ `Users must be registered and logged in to comment`
| [Discussion](###/wp-admin/options-discussion.php) ➥ Before a comment appears | ☑ `Comment must be manually approved`
| [Discussion](###/wp-admin/options-discussion.php) ➥ Disallowed Comment Keys | `cash`<br>`fuck`<br>`subscrib`<br>`sex`<br>`vaccin`
| [Permalink](###/wp-admin/options-permalink.php) ➥ Custom Structure | `/%category%/%postname%/`



&nbsp;

## Required for theme and plugin development

### Applications

* [**Composer**](https://getcomposer.org/) : A Dependency Manager for PHP.
* [**WP-cli**](https://wp-cli.org/) : A Terminal command line interface to update plugins, configure multisite installations and much more, without using a web browser. Installing _WP-cli_ [on _macOS_ via _Homebrew_](https://make.wordpress.org/cli/handbook/guides/installing/#installing-via-homebrew) or [on _Windows_](https://make.wordpress.org/cli/handbook/guides/installing/#installing-on-windows).


&nbsp;

## Wordpress development references

For properly developing a Wordpress Theme or Plugin a good practice is to understand the mindset of the Wordpress developers themeself. A good start is the [_**Gutenberg**_ Editor](https://github.com/WordPress/gutenberg) project that public on December 2018 whit Wordpress version 5. This is the mile stone in WP development as _Gutenberg_ is the first project developed with the **JavaScript library [ReactJS](https://reactjs.org/)**.

> A great tutorial by Tom McFarlin called « [_Object-Oriented Programming in WordPress_](https://code.tutsplus.com/tutorials/object-oriented-programming-in-wordpress-an-introduction--cms-19916) » to use Object Oriented Programing (OOP). This involves creating **PHP classes** and methods.

### Wp Theme development

1. **[_wpHierarchy.com_](https://wphierarchy.com/)**<br>Interactive visualization of the [Wordpress template hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/).
1. **[_underscores.me_](http://underscores.me/)**<br>A free, open sourced [on Github](/automattic/_s), starter theme maintain by _Automatic_, the company behind the Wordpress solution. This theme, **NOT to be used as _Parent Theme_**, is given away to Wordpress.org developers as a clean vanilla theme to start from when integrating mockups as a one time custom theme.<br>Read the « [_underscores Installation](https://github.com/automattic/_s#installation) » guide.
1. [**VVV** (_Varying Vagrant Vagrants_)](https://varyingvagrantvagrants.org/)<br>_VVV_ is an open source local development environment focused on WordPress, powered by Vagrant. _VVV_ is ideal for developing themes and plugins as well as for contributing to WordPress core.

### Wp development stack

1. **NodeJS** node_modules via [npm](https://www.npmjs.com/) or [Webpack](https://webpack.js.org/),
1. **Dart Sass**

### Wp projects tools

1. [Wordpress Script](https://www.npmjs.com/package/@wordpress/scripts) Module.
1. **Vagrant** combined with [VirtualBox](https://www.virtualbox.org/) on Intel chips : [What Is Vagrant (And How Can You Use It for WordPress Development)?](https://www.elegantthemes.com/blog/wordpress/what-is-vagrant-and-how-can-you-use-it-for-wordpress-development).
1. [Docker](https://www.docker.com/) for [Apple Silicon (_M1_) chips](https://www.docker.com/blog/released-docker-desktop-for-mac-apple-silicon/).

&nbsp;

## Helpful ressources

* [Codex](https://codex.wordpress.org/)
* [Wordpress.StackExchange.com](https://wordpress.stackexchange.com/)
* [WordPress Support](https://wordpress.org/support/) (_portal_)
  * [WordPress Lessons](https://wordpress.org/support/article/wordpress-lessons/)
* [Wordpress.tv](https://wordpress.tv/) : Free videos tutorials
* **Getting Started with WP.ORG Custom Theming :** <https://developer.wordpress.org/themes/getting-started/>
* « **[_The Wordpress loop explained for beginners_](https://www.elegantthemes.com/blog/tips-tricks/the-wordpress-loop-explained-for-beginners)** » is simply the best blog post I've find to get an easy for (non experienced PHP) coders to understand this WP basic feature.
* [SmashingMagazine's Wordpress](https://www.smashingmagazine.com/category/wordpress/) related articles.

&nbsp;

## Custom Theme Development

> _See my_ [**Functions** _documentation here_](/martindubenet/Wordpress/wiki/Functions).

### Wordpress native icons

1. Choose by filtering from available [Dashicons **images**](https://developer.wordpress.org/resource/dashicons).
2. See the list of all available [**SVG files** of Dashicons](https://github.com/WordPress/dashicons/tree/master/sources/svg) on Github.

### Theme Unit Test Data
WordPress's theme unit test data is an XML data file, maintained by [Automattic](https://automattic.com/), that contains dummy content for WordPress theme development. It is used by WordPress theme developers to test their themes. It is also used by WordPress theme review team to test the themes for inclusion in WordPress theme directory.

1. Download this XML file : https://wpcom-themes.svn.automattic.com/demo/theme-unit-test-data.xml
2. Then go to your Wordpress site Dashboard. From the side menu, go to `Tools` > `Import`.
3. From the IMPORT window, click on **Wordpress > Install now** (last option at he bottom).
4. Click **Activate Plugin & Run Importer**.
5. Click the **Choose** button and select the XML file you downloaded (from step 1).
6. Your done. You shouild now have a wide variaty of contents to develop your theme with.

&nbsp;

## Code validation

* **Wordpress validation tools :** <https://developer.wordpress.org/themes/advanced-topics/validating-your-theme/>
