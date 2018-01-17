[codex.wordpress.org/Post_Thumbnails](https://codex.wordpress.org/Post_Thumbnails)  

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