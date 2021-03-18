> _NOTE: Adding the labels `'thisTheme'` makes it compatible with the multi-lingual plugin **WPML**._

## CTPs (_Custom Post Type_)

You can find online _custom Post Type_ generator such as [cpt-generator.propernoun.co](https://cpt-generator.propernoun.co) that will save you a lot of time.

### Jobpost CTP

Google's structured data schema for [_job posting_](https://developers.google.com/search/docs/data-types/job-posting)

```
/**
 * Add custom post-type `Job post`.
 *
 * @link http://codex.wordpress.org/Function_Reference/register_post_type : codex_book_init
 */
function customTheme_jobPostType_init() {
	$labels = array(
		'name'               => _x( 'Jobs', 'post type general name', 'thisTheme' ),
		'singular_name'      => _x( 'Job', 'post type singular name', 'thisTheme' ),
		'menu_name'          => _x( 'Job posts', 'admin menu', 'thisTheme' ),
		'name_admin_bar'     => _x( 'Job', 'add new on admin bar', 'thisTheme' ),
		'add_new'            => _x( 'Add New', 'job', 'thisTheme' ),
		'add_new_item'       => __( 'Add New Job Post', 'thisTheme' ),
		'new_item'           => __( 'New Job Post', 'thisTheme' ),
		'edit_item'          => __( 'Edit Job Post', 'thisTheme' ),
		'view_item'          => __( 'View Job Post', 'thisTheme' ),
		'all_items'          => __( 'All Job Posts', 'thisTheme' ),
		'search_items'       => __( 'Search Job Posts', 'thisTheme' ),
		'parent_item_colon'  => __( 'Parent Job Posts:', 'thisTheme' ),
		'not_found'          => __( 'No job posts found.', 'thisTheme' ),
		'not_found_in_trash' => __( 'No job posts found in Trash.', 'thisTheme' )
	);

	$args = array(
		'labels'             => $labels,
		'description'        => __( 'Description.', 'thisTheme' ),
		'public'             => true,
		'publicly_queryable' => true,
		'show_ui'            => true,
		'show_in_menu'       => true,
		'query_var'          => true,
		'rewrite'            => array( 'slug' => 'job-post' ),
		'capability_type'    => 'post',
		'has_archive'        => false,
		'hierarchical'       => false,
		'menu_position'      => 5, // positionned below `posts` in the side Admin Menu
		'menu_icon'          => 'dashicons-id', // developer.wordpress.org/resource/dashicons/#id
		'show_in_rest'       => true, // enable gutenberg editor
		'supports'           => array( 'title', 'editor', 'author', 'thumbnail', 'custom-fields', 'excerpt', 'comments' )
	);

	register_post_type( 'jobpost', $args );
}
add_action( 'init', 'customTheme_jobPostType_init' );
```

### [💼](https://www.fileformat.info/info/unicode/char/1f4bc/index.htm) [Portfolio](https://www.cloudways.com/blog/gutenberg-wordpress-custom-post-type/) CPT
Structured data schema for [portfolio]()

```
/* Register Custom Post Type for Portfolio */
function cw_post_type() {

    register_post_type( 'portfolio',
        // WordPress CPT Options Start
        array(
            'labels' => array(
                'name' => __( 'Portfolio' ),
                'singular_name' => __( 'Portfolio' )
            ),
            'has_archive' => true,
            'public' => true,
            'rewrite' => array('slug' => 'portfolio'),
            'show_in_rest' => true,
            'supports' => array('editor')
        )
    );
}
 
add_action( 'init', 'cw_post_type' );
```

### [🍷](https://www.fileformat.info/info/unicode/char/1f377/index.htm) Wine
Structured data schema [Winery](https://schema.org/Winery) and [Product](https://developers.google.com/search/docs/data-types/product)

```
/* Register Custom Post Type for Wine Bottle */
function cw_post_type() {

    register_post_type( 'wine',
        // WordPress CPT Options Start
        array(
            'labels' => array(
                'name' => __( 'Wines' ),
                'singular_name' => __( 'Wine' ),
		'add_new'            => _x( 'Add new', 'job', 'thisTheme' ),
		'add_new_item'       => __( 'Add a new wine', 'thisTheme' ),
		'new_item'           => __( 'New wine', 'thisTheme' ),
		'edit_item'          => __( 'Edit wine', 'thisTheme' ),
		'view_item'          => __( 'View the wine', 'thisTheme' ),
		'all_items'          => __( 'All wines', 'thisTheme' ),
		'search_items'       => __( 'Search a wine', 'thisTheme' ),
		'not_found'          => __( 'No wine found.', 'thisTheme' ),
		'not_found_in_trash' => __( 'No wine found in trash.', 'thisTheme' )
            ),
            'has_archive' => true,
            'public' => true,
            'rewrite' => array('slug' => 'wine'),
            'show_in_rest' => true,
            'supports' => array('editor')
        )
    );
}
 
add_action( 'init', 'cw_post_type' );
```


## Gutenberg editor

In the code snippet above, you need to set `'show_in_rest' => true` to enable the new [Gutenberg editor in custom post-type](https://wordpress.stackexchange.com/a/331516/179690).

## Custom Fields Metabox

1. **functions.php:** In the code snippet above, in the last lines, regarding the `support` array, you nee to list `custom-fields`.
2. From the dashboard, go to your post page and follow this tutorial: https://kaspars.net/blog/custom-fields-metabox-gutenberg