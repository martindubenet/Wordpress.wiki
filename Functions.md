# Common Functions

| Function | Description | Example |
| --- | --- | --- |
| [bloginfo()](https://developer.wordpress.org/reference/functions/bloginfo/) | Displays information about the current site depending on what parameter you pass it. | |
| get_template_directory_uri() | Prints the complete path of the (parent only) theme. | `echo( get_template_directory_uri() . 'css/parent-style.css' )` |
| get_stylesheet_directory_uri() | Prints the complete path of the actual (child) theme. | `echo( get_stylesheet_directory_uri() . 'css/child-style.css' )` |
| language_attributes() | Prints the language selected in the Dashboard Settings | `<html <?php language_attributes(); ?> >` |
| register_nav_menus() | Prints an unordered list of the navigation that is designed via the [wp_nav_menu](https://codex.wordpress.org/Navigation_Menus) feature from the Dashboard's Style/Menus. | `<?php wp_nav_menu( array( 'theme_location' => 'header-main-nav', 'container' => 'section', 'menu_id' => 'headerMainMenu',  'menu_class' => 'collapse navbar-collapse', 'walker' => new wp_bootstrap_navwalker() ) ); ?>` |

## For Theme Dev

### NavWalker

[wp-bootstrap-navwalker](https://wp-bootstrap.github.io/wp-bootstrap-navwalker/) : A custom Wordpress walker to implement the Twitter Bootstrap dropdown navigation using the Wordpress built in menu manager. 
Read more about it [_Proper WordPress menus with Bootstrap 4_](https://www.adampatterson.ca/2017/proper-wordpress-menus-bootstrap-4/).

### Miscelionious

#### Echo translation ready strings of text

Very useful for short strings used as, for example, `title` attributes that you want to get translated by [WPML](/martindubenet/Wordpress/wiki/Plugin-—-WPML-translations) later on.

	<?php esc_html_e( 'Skip to content', 'themeUI nav' ); ?>


#### Detect if this is a child theme

If this theme's URI is not equal to parent theme's URI, then _We are in a child theme_.

	<?php
	if ( get_stylesheet_directory_uri() === get_stylesheet_directory_uri() ) :
	?>
		We are in a child theme
	<?php
	endif;
	?>
