## Useful themes by [Automattic](https://automattic.com/)

1. [Underscores](https://underscores.me/) is a webapp that generates a starter theme developped by Automattic meant to be used as base to construct a parent theme from.
   * Based on « [_s](https://github.com/automattic/_s) »
   * Requires [composer](https://getcomposer.org/)
   * Used by [many ThemeForest products](https://themeforest.net/attributes/framework/underscores?compatible_with=WPML%2CBootstrap&rating_min=4#content).
1. [P2 theme](https://en-ca.wordpress.org/themes/p2/) is a theme developped by Automattic that turns a Wordpress site into a custom, privatly own, Twitter style wall of communications. Perfect for small business team communication.

---

## /functions.php

If only French language:
```
define('WPLANG', 'fr_FR');
```
But if the site is english OR bilingual:
```
define('WPLANG', 'en_CA');
```
If you already know the domain name on PROD server you can encode it here:
```
define( 'WP_SITEURL', 'https://example.com' );
```

## Plugins

### NPM packages for Wordpress theme

Installing the following plugins via NPM offers the advantage of setting a common ground for development. Those plugins will be available from within the `node-modules/`

> Using Node NPM
> 1. Launch your Bash Terminal.
> 2. Change Directory `$ cd` to position yourself at the root of your theme's directory.
> 3. In the Bash Terminal type : `$ npm install`.
> 4. Install each of the following plugins using their `$ npm` command line.

* [**Bootstrap**](https://www.npmjs.com/package/bootstrap)
* [**Font Awesome 5**](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers)
* ~[**Gulp** and **Gulp Sass**](https://www.npmjs.com/package/gulp-sass) for [automating SASS compilation](https://code.visualstudio.com/docs/languages/css#_automating-sassless-compilation).~ — _Adds way too much dependencies. I prefer to use_ **Live Sass Compiler** _plugin in my_ [VS Code editor](/martindubenet/wed-dev/wiki/app-•-Visual-Studio-Code).
* ~[**jQuery**](https://www.npmjs.com/package/jquery)~ — _Link to minified version on CDN instead_.


### [Timber](https://upstatement.com/timber/)

**Twig** templating plugin for Wordpress Theme development using a more MVC approach.

## Custom class

### NavWalker

[wp-bootstrap-navwalker](https://wp-bootstrap.github.io/wp-bootstrap-navwalker/) : A custom WordPress _Nav Walker_ Class to fully implement the Bootstrap 4 navigation style in a custom theme using the WordPress built in [wp_nav_menu](https://codex.wordpress.org/Navigation_Menus) feature. 
Read more about it [_Proper WordPress menus with Bootstrap 4_](https://www.adampatterson.ca/2017/proper-wordpress-menus-bootstrap-4/).

Code example

	<?php
	wp_nav_menu( array(
		'theme_location'	=> 'header-main-nav',
		'container'		=> 'section',
		'menu_id'		=> 'headerMainMenu',
		'menu_class'		=> 'collapse navbar-collapse',
		'walker'		=> new wp_bootstrap_navwalker()
	) );
	?>