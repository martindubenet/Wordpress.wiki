The following blocks of code will allow customisation of **Gutenberg's Block Options** from the aside menu.

> _Read more about_ [Theme Support](https://developer.wordpress.org/block-editor/developers/themes/theme-support/) _for developpers_

### `/functions.php`

```
/**
 * Customizing Gutenberg's Block Options
 * tutorial: www.youtube.com/watch?v=J71to18QaXs&list=PLriKzYyLb28lHhftzU7Z_DJ32mvLy4KKH&index=2
 */
require get_template_directory() . '/inc/gutenberg-text-settings.php';
require get_template_directory() . '/inc/gutenberg-color-settings.php';
```

### `/inc/gutenberg-text-settings.php`

```
<?php

/**
 * Custom Gutenberg Block
 */

function my_gutenberg_text_settings () {

	add_theme_support( 'editor-font-sizes',
		array(

			array(
				'name' => 'Default text',
				'slug' => 'Slug',
				'size' => 16
			),
			array(
				'name' => 'Heading 2',
				'slug' => 'Slug',
				'size' => 32
			)
		)
	);
}

add_action( 'init', 'my_gutenberg_text_settings' );
?>
```

### `/inc/gutenberg-color-settings.php`

```
<?php

/**
 * Custom Gutenberg Block
 */

function my_gutenberg_color_settings () {

	add_theme_support( 'editor-color-palette',
		array(

			array(
				'name' => 'Primary',
				'slug' => 'Slug',
				'color' => '#E10000'
			),
			array(
				'name' => 'Dark (text)',
				'slug' => 'Slug',
				'color' => '#313131'
			),
			array(
				'name' => 'Gray Darker',
				'slug' => 'Slug',
				'color' => '#707070'
			),
			array(
				'name' => 'Gray Dark',
				'slug' => 'Slug',
				'color' => '#707070'
			),
			array(
				'name' => 'Gray',
				'slug' => 'Slug',
				'color' => '#D1CDCD'
			),
			array(
				'name' => 'Gray Light',
				'slug' => 'Slug',
				'color' => '#EFEFEF'
			),
			array(
				'name' => 'Gray Lighter',
				'slug' => 'Slug',
				'color' => '#FAFAFA'
			),
			array(
				'name' => 'Light',
				'slug' => 'Slug',
				'color' => '#FFFFFF'
			),
			array(
				'name' => 'Info alert',
				'slug' => 'Slug',
				'color' => '#32ACF3'
			),
			array(
				'name' => 'Success alert',
				'slug' => 'Slug',
				'color' => '#28A745'
			),
			array(
				'name' => 'Danger alert',
				'slug' => 'Slug',
				'color' => '#DC3545'
			),
			array(
				'name' => 'Warning alert',
				'slug' => 'Slug',
				'color' => '#FFC107'
			)
		)
	);
}

add_action( 'init', 'my_gutenberg_color_settings' );

?>
```