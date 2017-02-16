## `function.php`

    // Setting the post excerpt lenght
    function my_wp_excerpt_wordcount($length) {
        return 36; /* desired quantity of words within the_excerpt */
    }
    add_filter('excerpt_length', 'my_wp_excerpt_wordcount');