The following blocks of code will allow customisation of **Gutenberg's Block Options** from the aside menu.

The exemple below is suited for a **parent theme** but if in a child theme, where `function gutenberg_block_settings()`

> _Read more about_ [Theme Support](https://developer.wordpress.org/block-editor/developers/themes/theme-support/) _for developpers_

## Child theme

Just paste this in your child theme's « **/functions.php** » page:

```
/**
 * Customizing Gutenberg's Block Options
 * @link https://developer.wordpress.org/block-editor/developers/themes/theme-support/
 */
function gutenberg_block_settings() {
	
	// Text
	add_theme_support( 'editor-font-sizes',
		array(

			array(
				'name' => __('Default text', 'wpub-scintendance1'),
				'slug' => 'base',
				'size' => 16
			),
			array(
				'name' => __('Heading 2 ↑↑↑', 'wpub-scintendance1'),
				'slug' => 'heading-level-2',
				'size' => 32
			),
			array(
				'name' => __('Heading 3 ↑↑', 'wpub-scintendance1'),
				'slug' => 'heading-level-3',
				'size' => 22
			),
			array(
				'name' => __('Heading 4 ↑', 'wpub-scintendance1'),
				'slug' => 'heading-level-4',
				'size' => 20
			),
			array(
				'name' => __('Small ↓', 'wpub-scintendance1'),
				'slug' => 'small',
				'size' => 14
			),
			array(
				'name' => __('X-small ↓↓', 'wpub-scintendance1'),
				'slug' => 'smallest',
				'size' => 12
			)
		)
	);

	// Colors
	add_theme_support( 'editor-color-palette',
		array(

			array(
				'name' => 'Primary',
				'slug' => 'primary',
				'color' => '#E10000'
			),
			array(
				'name' => 'Dark (text)',
				'slug' => 'dark',
				'color' => '#313131'
			),
			array(
				'name' => 'Gray Darker',
				'slug' => 'gray-darker',
				'color' => '#707070'
			),
			array(
				'name' => 'Gray Dark',
				'slug' => 'gray-dark',
				'color' => '#707070'
			),
			array(
				'name' => 'Gray',
				'slug' => 'gray',
				'color' => '#D1CDCD'
			),
			array(
				'name' => 'Gray Light',
				'slug' => 'gray-light',
				'color' => '#EFEFEF'
			),
			array(
				'name' => 'Gray Lighter',
				'slug' => 'gray-lighter',
				'color' => '#FAFAFA'
			),
			array(
				'name' => 'White',
				'slug' => 'white',
				'color' => '#FFFFFF'
			),
			array(
				'name' => 'Info alert',
				'slug' => 'alert-info',
				'color' => '#32ACF3'
			),
			array(
				'name' => 'Success alert',
				'slug' => 'alert-success',
				'color' => '#28A745'
			),
			array(
				'name' => 'Danger alert',
				'slug' => 'alert-danger',
				'color' => '#DC3545'
			),
			array(
				'name' => 'Warning alert',
				'slug' => 'alert-warning',
				'color' => '#FFC107'
			)
		)
	);
	
}

add_action( 'after_setup_theme', 'gutenberg_block_settings' );
?>
```

## Parent theme

If in a parent theme, you should use Wordpress « /inc » repository to store your function. Then import it using the `require get_the_template_directory()` method as shown below.

### `/functions.php`

```
/**
 * Customizing Gutenberg's Block Options
 * @link https://developer.wordpress.org/block-editor/developers/themes/theme-support/
 */
require get_template_directory() . '/inc/gutenberg-block-settings.php';
```

### `/inc/gutenberg-block-settings.php`

```
<?php
/**
 * Customizing Gutenberg's Block Options
 * @link https://developer.wordpress.org/block-editor/developers/themes/theme-support/
 */
function gutenberg_block_settings() {
  ...(copy/paste the function here)...
}
add_action( 'init', 'gutenberg_block_settings' );
?>
```