## Useful themes by [Automattic](https://automattic.com/)

1. [Underscores.me](https://underscores.me/) is a webapp that generates a starter theme developped by Automattic meant to be used as base to construct a parent theme from. This theme fundation is used by many [_ThemeForest_ products](https://themeforest.net/attributes/framework/underscores?compatible_with=WPML%2CBootstrap&rating_min=4#content).
   * Based on « [_s](https://github.com/automattic/_s) » developped by Automattic.
   * Requires **npm** and [PHP Composer](https://getcomposer.org/).
1. [P2 theme](https://en-ca.wordpress.org/themes/p2/) is a theme developped by Automattic that turns a Wordpress site into a custom, privatly own, Twitter style wall of communications. Perfect for small business team communication.



<p>&nbsp;</p>

## Useful functions.php

### Set-up function

Wrap the following options within a custom function.
```php
if ( ! function_exists( 'yourThemeSlug_setup' ) ) :

    function yourThemeSlug_setup(){
        …
    }
endif;
add_action( 'after_setup_theme', 'yourThemeSlug_setup' );
```

Make theme available for **translation** (_[WPML](/martindubenet/Wordpress/wiki/Plugin-%E2%80%94-WPML-translations)_). Translations can be filed in the `/languages/` directory. _This riquires your theme slug (`yourThemeSlug`) to be consistant accross all it's php files_.
```php
load_theme_textdomain( 'yourThemeSlug', get_template_directory() . '/languages' );
```

Let WordPress manage the document title.
```php
add_theme_support( 'title-tag' );
```

Enable support for Post Thumbnails on posts and pages.
```php
add_theme_support( 'post-thumbnails' );
```

Enable Excerpt (also) for pages
```php
add_post_type_support( 'page', 'excerpt' );
```

### Language

If only French language:
```php
define('WPLANG', 'fr_FR');

```
But if the site is english OR bilingual:
```php
define('WPLANG', 'en_CA');
```

### Force domaine name

If you already know the domain name on PROD server you can encode it here:
```php
define( 'WP_SITEURL', 'https://example.com' );
```

### Load custom stylesheets

When developing custom theme we usualy rely on the basic `/style.css` file as a theme definition and load our own set of [compiled **Sass** files](/martindubenet/wed-dev-design/wiki/css-•-SASS.scss-preprocessor) within the `/assets/css/` repository. To do so we load our custom (compiled) stylesheets using a custom function that will get within the DOM's `<head>` using the Wordpress [`wp_enqueue_scripts` hook](https://developer.wordpress.org/reference/hooks/wp_enqueue_scripts/).

#### Master theme VS child theme's stylesheets

1. Master theme : `get_template_directory_uri()`
1. Child theme  :&nbsp;&nbsp; `get_stylesheet_directory_uri()`

<p>&nbsp;</p>

#### Step-by-step function explanations

Part 1 : Declare the function
```php
/**
 * Enqueue scripts and styles within head tag.
 */
function myThemeHead_script() {
```

Part 2 : Are you browsing from a public server or from localhost (127.0.0.1)?

```php
	// if DEV on localhost
	if (in_array($_SERVER['REMOTE_ADDR'], array('127.0.0.1', '::1'))) {
		$myTheme_devOnLocalhost = true;
		$myTheme_fakeVersionNumber = date('yzHi.s'); // renewed every seconds
	} else {
		$myTheme_devOnLocalhost = false;
		$myTheme_fakeVersionNumber = date('y.W'); // renewed once a week.
	}
```

Part 3 : Declared all you custom stylesheets as variables
```php
	// List all stylesheets
	wp_register_style( 'myTheme-minified', get_template_directory_uri() . '/dist/css/theme.min.css', array(), null, 'all' );
	wp_register_style( 'myTheme-local', get_template_directory_uri() . '/dist/css/theme.css', array(), $myTheme_fakeVersionNumber, 'all' );
	wp_register_style( 'myTheme-localmap', get_template_directory_uri() . '/dist/css/theme.css.map', array(), 
	$myTheme_fakeVersionNumber, 'all' );
	wp_register_style( 'myTheme-childtheme-minified', get_stylesheet_directory_uri() . '/dist/css/child-theme.min.css', array(), 
	$myTheme_fakeVersionNumber, 'all' );
	wp_register_style( 'myTheme-childtheme-local', get_stylesheet_directory_uri() . '/dist/css/child-theme.css', array(), 
	$myTheme_fakeVersionNumber, 'all' );
	wp_register_style( 'myTheme-childtheme-localmap', get_stylesheet_directory_uri() . '/dist/css/child-theme.css.map', array(), 
	$myTheme_fakeVersionNumber, 'all' );
```

Part 4 : 
```php
	// Enqueue all stylesheets
	wp_enqueue_style( 'wp_style', get_stylesheet_uri() );
```

Part 5 : Master VS Child theme, which stylesheets? Dev local VS minified from public server?
```php
	// if DEV on localhost
	if ($myTheme_devOnLocalhost = true) {
		// IF this theme URI is not equal to parent theme URI
		if ( get_template_directory_uri() != get_stylesheet_directory_uri() ) {
			// load the `child-theme.css`
			wp_enqueue_style( 'myTheme-childtheme-local' );
			wp_enqueue_style( 'myTheme-childtheme-localmap' );
		} else {
			// load the `theme.css`
			wp_enqueue_style( 'myTheme-local' );
			wp_enqueue_style( 'myTheme-localmap' );
		}
	} else {
		// IF this theme URI is not equal to parent theme URI
		if ( get_template_directory_uri() != get_stylesheet_directory_uri() ) {
			wp_enqueue_style( 'myTheme-childtheme-minified' );
		} else {
			wp_enqueue_style( 'myTheme-minified' );
		}
	}
```

Part 6 : Load underscores (_s) JavaScript files
```php
	// underscores scripts
	wp_enqueue_script( 'myTheme-navigation', get_template_directory_uri() . '/dist/js/navigation.js', array(), $myTheme_fakeVersionNumber, true );
	wp_enqueue_script( 'myTheme-skip-link-focus-fix', get_template_directory_uri() . '/dist/js/skip-link-focus-fix.js', array(), $myTheme_fakeVersionNumber, true );

	if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
		wp_enqueue_script( 'comment-reply' );
	}
```

Part 7 : Load my custom JavaScript file
```php
	// custom scripts
	wp_enqueue_script( 'myTheme-ux', get_template_directory_uri() . '/dist/js/theme.js', array(), $myTheme_fakeVersionNumber, true );
```

Last part : Close the function
```php
}
add_action( 'wp_enqueue_scripts', 'myThemeHead_script' );
```


<p>&nbsp;</p>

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

<p>&nbsp;</p>

## Custom class

### NavWalker

[wp-bootstrap-navwalker](https://wp-bootstrap.github.io/wp-bootstrap-navwalker/) : A custom WordPress _Nav Walker_ Class to fully implement the Bootstrap 4 navigation style in a custom theme using the WordPress built in [wp_nav_menu](https://codex.wordpress.org/Navigation_Menus) feature. 
Read more about it [_Proper WordPress menus with Bootstrap 4_](https://www.adampatterson.ca/2017/proper-wordpress-menus-bootstrap-4/).

Code example
```php
<?php
wp_nav_menu( array(
    'theme_location'	=> 'header-main-nav',
    'container'		=> 'section',
    'menu_id'		=> 'headerMainMenu',
    'menu_class'		=> 'collapse navbar-collapse',
    'walker'		=> new wp_bootstrap_navwalker()
) );
?>
```