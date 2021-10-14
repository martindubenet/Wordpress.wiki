&#91;&nbsp; [Home]() &nbsp;&#93;&#91;&nbsp; [Plugins](/martindubenet/Wordpress/wiki/Plugins) &nbsp;&#93;&#91;&nbsp; _Functions_ &nbsp;&#93;&#91;&nbsp; [MySQL &amp; PHP setup](/martindubenet/Wordpress/wiki/Functions#:~:text=setup%20%E2%80%94%20PHP%20and%20MySQL%20for%20Wordpress%20development%20on%20M1%20macs) &nbsp;&#93;


## Common Functions

| Function | Description | Example |
| --- | --- | --- |
| [bloginfo()](https://developer.wordpress.org/reference/functions/bloginfo/) | Displays information about the current site depending on what parameter you pass it. | |
| get_template_directory_uri() | Prints the complete path of the (parent only) theme. | `echo( get_template_directory_uri() . 'css/parent-style.css' )` |
| get_stylesheet_directory_uri() | Prints the complete path of the actual (child) theme. | `echo( get_stylesheet_directory_uri() . 'css/child-style.css' )` |
| language_attributes() | Prints the language selected in the Dashboard Settings | `<html <?php language_attributes(); ?> >` |
| register_nav_menus() | Prints an unordered list of the navigation that is designed via the [wp_nav_menu](https://codex.wordpress.org/Navigation_Menus) feature from the Dashboard's Style/Menus. | `<?php wp_nav_menu( array( 'theme_location' => 'header-main-nav', 'container' => 'section', 'menu_id' => 'headerMainMenu',  'menu_class' => 'collapse navbar-collapse', 'walker' => new wp_bootstrap_navwalker() ) ); ?>` |
| [get_the_excerpt()](https://developer.wordpress.org/reference/functions/the_excerpt/) | Display the post excerpt. | `<meta name="description" content="<?php echo wp_strip_all_tags( get_the_excerpt(), true ); ?>" />` |  

## For theme developers

### Get Header, Footer and Sidebar within your template `page-example.php`

    <?php
    /**
     * Template Name: Example
     */
    get_header();
    ?>

    ...

    <?php
    get_sidebar();
    get_footer();
    ?>


### Echo translation ready strings of text

Very useful for short strings used as, for example, `title` attributes that you want to get translated by [WPML](/martindubenet/Wordpress/wiki/Plugin-—-WPML-translations) later on.

	<?php esc_html_e( 'Skip to content', 'themeUI nav' ); ?>


### Detect if this is a child theme

If this theme's URI is not equal to parent theme's URI, then _We are in a child theme_.

	<?php
	if ( get_stylesheet_directory_uri() === get_stylesheet_directory_uri() ) :
	?>
		We are in a child theme
	<?php
	endif;
	?>
