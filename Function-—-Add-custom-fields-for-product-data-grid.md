A [Custom Field](https://wordpress.org/support/article/custom-fields/) is composed of a `key` and a `value` metadatas **stored in the database** and associated with a post type. You only need to create a new `key` once, after which you can assign a `value` to that key **for every post** (of the same type), if you so desire. You can also assign more than one `value` to a `key`.

### Tutorials
1. [WordPress Custom Fields 101: Tips, Tricks, and Hacks](https://www.wpbeginner.com/wp-tutorials/wordpress-custom-fields-101-tips-tricks-and-hacks/)
1. [Adding **WooCommerce** custom fields programmatically](https://pluginrepublic.com/woocommerce-custom-fields/#add-woocommerce-custom-fields-programmatically)

<p>&nbsp;</p>

## Adding Custom Fields (_CF_) data

### Input _CF_ in a post :

1. Edit the post or page,
1. Click on the _vertical ellipsis_ « **⋮** » button (located at the top of the right sidebar of the screen),
1. From the contextual menu, click « _**Options**_ »,
1. From the « _Options_ » modal window,
   * Check the ✅ « _**Custom fields**_ » option located the _Advanced panels_ section,
   * Click « _**Enable & Reload**_ » button.
1. This will enable the _**Custom Fields**_ widget located under the main (Gutenberg) text editor area.

![Custom Fields widget](https://i0.wp.com/wordpress.org/support/files/2018/10/custom_field_example.jpg)

### Output _CF_ in the theme :

Use [`the_meta()`](https://developer.wordpress.org/reference/functions/the_meta/) function to display a list of post custom fields.

> Note : _This function will ignore meta_keys that begin with an underscore (`_*`)._

## Display _CF_ as an HTML Description List `section.post-meta-dl`

```
function the_meta_dl() {
    $keys = get_post_custom_keys();
    if ( $keys ) {
        $dl_html = '';
        foreach ( (array) $keys as $key ) {
            $keyt = trim( $key );
            if ( is_protected_meta( $keyt, 'post' ) ) {
                continue;
            }
 
            $values = array_map( 'trim', get_post_custom_values( $key ) );
            $value  = implode( ', ', $values );
 
            $html = sprintf(
                '<dl class="meta-set"><dt class="post-meta-key">%s</dt><dd>%s</dd></dl>\n',
                /* translators: %s: Post custom field name. */
                sprintf( _x( '%s:', 'Post custom field name' ), $key ),
                $value
            );
 
            /**
             * Filters the HTML output of the definition list element within the post custom fields section.
             *
             * @since 2.2.0
             *
             * @param string $html  The HTML output for the li element.
             * @param string $key   Meta key.
             * @param string $value Meta value.
             */
            $dl_html .= apply_filters( 'the_meta_key', $html, $key, $value );
        }
 
        if ( $dl_html ) {
            echo '<section class="post-meta-list">\n{$li_html}</section>\n';
        }
    }
}
```

<p>&nbsp;</p>

## Plugin _Custom Field Suite_

[mgibbs189.github.io/custom-field-suite/](https://mgibbs189.github.io/custom-field-suite/)

Available for **FREE** via [on GitHub](https://github.com/mgibbs189/custom-field-suite) or [Wordpress.org](https://wordpress.org/plugins/custom-field-suite/)

Code exemple for your theme page: `<?php echo CFS()->get( 'your_field_name' ); ?>`

![Edit Field Group](https://ps.w.org/custom-field-suite/assets/screenshot-3.png)

<p>&nbsp;</p>

## Plugin _Advanced Custom Fields_

![ACF logo](https://ps.w.org/advanced-custom-fields/assets/icon-256x256.png)

> [**FREE**](https://wordpress.org/plugins/advanced-custom-fields/) or [PRO](https://www.advancedcustomfields.com/pro/) version are available.

It is highly recommanded to use « [_Advanced Custom Fields_](https://www.advancedcustomfields.com/) »  plugin to manage custom fields in your site. See a bunch of [code examples](https://www.advancedcustomfields.com/resources/code-examples/).

* **[ACF Documentations](https://www.advancedcustomfields.com/resources/) :**
   * [Displaying _CF_ values within your theme](https://www.advancedcustomfields.com/resources/displaying-custom-field-values-in-your-theme/),
   * [Multilingual Custom Fields](https://www.advancedcustomfields.com/resources/multilingual-custom-fields/) supports WPML.
   * Functions :
      * [`get_field_object()`](https://www.advancedcustomfields.com/resources/get_field_object/) to display the `key` and/or `value` within your theme page.
   * Guide :
      * [Creating a new field type](https://www.advancedcustomfields.com/resources/creating-a-new-field-type/) using the starter kit [_ACF Field Type Template_](https://github.com/AdvancedCustomFields/acf-field-type-template) from Github.
      * [Dynamically populate a select field’s choices](https://www.advancedcustomfields.com/resources/dynamically-populate-a-select-fields-choices/)
* **ACF Child Plugins :**
   1. [Advanced Custom Fields options import/export](https://wordpress.org/plugins/acf-options-importexport/)
