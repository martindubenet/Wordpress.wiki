[codex.wordpress.org/Post_Thumbnails](https://codex.wordpress.org/Post_Thumbnails)

The **POST IMAGE** is the hero image that is used as teaser to user's attention to make them click to read more about this content. This feature is turned off by default.

# Enable Post Thumbnails in your theme

1. Go to wp/theme repository.
2. Edit the file « functions.php ».
3. Add the following line of code at the end of the file, just before the closing PHP tag « `?>` » :

```
add_theme_support( 'post-thumbnails' );
```

# If post_thumbnail (or Featured image) is define

## page.php or post.php

Ready to integrate example of a traditional header of a news article that may OR may NOT have a primary image.
Note the use of the, required by Bootstrap, class `img-responsive` on the `<img>` tag.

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

# Tutorial regarding Featured image

1. [How to Require a Featured Image in WordPress](https://www.youtube.com/watch?v=CfatG6QxcYs)