# Common Functions

## Functions for Theme Dev

### Header

`echo( get_template_directory_uri() . 'style.css' )` will print the URL of the **parent** theme's directory + the file `style.css`. If you need the **child theme** URL, use `echo( get_stylesheet_directory_uri() . 'style.css' )`.

`language_attributes()` , 
[wp_head](https://developer.wordpress.org/reference/hooks/wp_head/) , 
[bloginfo](https://developer.wordpress.org/reference/functions/bloginfo/) , 
[wp_nav_menu](https://codex.wordpress.org/Navigation_Menus)

### Miscelionious

#### Echo translation ready strings of text

Very useful for short strings used as, for example, `title` attributes that you want to get translated by [WPML](/martindubenet/Wordpress/wiki/Plugin-—-WPML-translations) later on.

	<?php esc_html_e( 'Skip to content', 'themeUI nav' ); ?>


#### Detect if this is a child theme

If this theme's URI is not equal to parent theme's URI, then _We are in a child theme_

	<?php
	if ( get_stylesheet_directory_uri() === get_stylesheet_directory_uri() ) :
	?>
		We are in a child theme
	<?php
	endif;
	?>
