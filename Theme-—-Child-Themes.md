> A **Child theme** is a theme that depends on a parent theme to work properly. Common usage is when you want to customise an existing theme. A good start is to rely on themes managed by Automattic since WordPress 3.0 came out. They're all named _Twenty_ something. For this documentation we'll go with the [**_Twenty Twenty_**](https://wordpress.org/themes/twentytwenty/) theme as parent.

## Requirements

1. Local host environment ([Wamp](/martindubenet/Wordpress/wiki/Setup-—-solution-WAMP-for-local-Wordpress-development) or [Mamp](/martindubenet/Wordpress/wiki/Setup-—-solution-MAMP-for-local-Wordpress-development)).
1. Download a Wordpress solution from https://wordpress.org/download/
1. Parent theme: https://wordpress.org/themes/twentytwenty/<br>Download and install this parent theme within the `/wp-content/themes/` repository of your localhosted Wordpress site.
1. Create a new repository within that same folder: `/wp-content/themes/twentytwenty-child`.
1. Create the following folders and files in that new child repository:
   1. functions.php
   1. screenshot.png (_any 1200 x 900 pixels image will do_)
   1. style.css

### style.css : `Template`

Add `Template: twentytwenty` to the usual [required header comments](https://developer.wordpress.org/themes/basics/main-stylesheet-style-css/#basic-structure) to declare a theme.

```
Template:           twentytwenty
Theme Name:         Xxxxxxxxx
Text Domain:        twentychild
Author:             Xxxxxxxxx
Version:            0.0.1
License:            GNU General Public License v2 or later
License URI:        Any
```

### functions.php

```
<?php
/**
 * Enqueue scripts and styles with conditionnal REMOTE_ADDR.
 */
function twentychild_styles_scripts() {

	// IF developping on localhost clear browser’s cache often, ELSE once a week
	if (in_array($_SERVER['REMOTE_ADDR'], array('127.0.0.1', '::1'))) {
		$twentychild_fakeVersionNumber = date('yzHi.s'); // every seconds
	} else {
		$twentychild_fakeVersionNumber = date('y.W'); // every weekly
	}

	// theme styles
	wp_register_style( 'sass-compiled-css', get_stylesheet_directory_uri() . '/assets/css/theme.css', array(), $twentychild_fakeVersionNumber, 'screen');
	wp_enqueue_style( 'sass-compiled-css' );

	// theme scripts
	wp_enqueue_script( 'twentychild-theme', get_template_directory_uri() . '/assets/js/theme.js', array(), $twentychild_fakeVersionNumber, true );
}

add_action( 'wp_enqueue_scripts', 'twentychild_styles_scripts' );
?>
```