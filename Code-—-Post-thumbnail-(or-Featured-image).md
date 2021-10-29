[codex.wordpress.org/Post_Thumbnails](https://codex.wordpress.org/Post_Thumbnails)

The **POST IMAGE** is the hero image that is used as teaser to get user's attention so they click to read more about this content. This feature is turned off by default.

## Enable Post Thumbnails in your theme

1. Go to wp/theme repository.
2. Edit the file « functions.php ».
3. Add the following line of code at the end of the file, just before the closing PHP tag «`?>`» if you have one (_the last closing tag is not required by PHP_) :

```php
add_theme_support( 'post-thumbnails' );
```

## If post_thumbnail (or Featured image) is define

### `og:image` in header.php

If a `post_thumbnail` is defined, print the post_thumbnail (_image a la une_) as `og:image`.
Else, print the `/screenshot.png` from the theme.

```php
<?php
    if ( has_post_thumbnail() ) {
        $large_image_url = wp_get_attachment_image_src( get_post_thumbnail_id(), 'large' );
            if ( ! empty( $large_image_url[0] ) ) {
                printf(
                    '<meta property="og:image" content="%1$s">',
                    esc_url( $large_image_url[0] )
                );
            }
    } else {
        echo '<meta property="og:image" content="'. get_template_directory_uri() .'/screenshot.png">';
    }
?>
```

### page.php or post.php

Ready to integrate example of a traditional header of a news article that may OR may NOT have a _post thumbnail_ image.
Note in the array parameter that i've added the class `img-responsive`, as Bootstrap requires on the `<img>` tags.

#### Responsive layout flexibility
```php
`the_post_thumbnail()`
```
#### Loading performance

The `the_post_thumbnail()` native Wordpress function generates `srcset` attribute for alternative image sizes loading. This helps the loading performance of the page.
```php
<!-- post_thumbnail -->
<?php if(has_post_thumbnail()) { ?>
    <figure class="content-page-thumbnail">
        <?php the_post_thumbnail('full', array('class' => 'img-responsive')); ?>
    </figure>
    <div class="content-page-thumbnail content-page-title">
        <h1><?php the_title(); ?></h1>
    </div>
<?php } else { ?>
    <div class="content-page-title no-thumbnail">
        <h1><?php the_title(); ?></h1>
    </div>
<?php } ?>
```
####
# Tutorial regarding Featured image

1. [How to Require a Featured Image in WordPress](https://www.youtube.com/watch?v=CfatG6QxcYs)