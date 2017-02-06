# if post_thumbnail is define
[codex.wordpress.org/Post_Thumbnails](https://codex.wordpress.org/Post_Thumbnails)  

## page.php or post.php

    <!-- THUMBNAIL -->
    <?php if(has_post_thumbnail()) { ?>
        <div class="content-page-thumbnail">
            <?php the_post_thumbnail('full', array('class' => 'img-responsive')); ?>
        </div>
        <div class="content-page-thumbnail-title">
            <h1><?php the_title(); ?></h1>
        </div>
    <?php } else { ?>
        <h1><?php the_title(); ?></h1>
    <?php } ?>