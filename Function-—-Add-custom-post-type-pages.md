```
/**
 * Add custom post-type `Job post`.
 *
 * @link http://codex.wordpress.org/Function_Reference/register_post_type : codex_book_init
 */
function wpubp1_jobPostType_init() {
	$labels = array(
		'name'               => _x( 'Jobs', 'post type general name', 'wpubp1' ),
		'singular_name'      => _x( 'Job', 'post type singular name', 'wpubp1' ),
		'menu_name'          => _x( 'Job posts', 'admin menu', 'wpubp1' ),
		'name_admin_bar'     => _x( 'Job', 'add new on admin bar', 'wpubp1' ),
		'add_new'            => _x( 'Add New', 'job', 'wpubp1' ),
		'add_new_item'       => __( 'Add New Job Post', 'wpubp1' ),
		'new_item'           => __( 'New Job Post', 'wpubp1' ),
		'edit_item'          => __( 'Edit Job Post', 'wpubp1' ),
		'view_item'          => __( 'View Job Post', 'wpubp1' ),
		'all_items'          => __( 'All Job Posts', 'wpubp1' ),
		'search_items'       => __( 'Search Job Posts', 'wpubp1' ),
		'parent_item_colon'  => __( 'Parent Job Posts:', 'wpubp1' ),
		'not_found'          => __( 'No job posts found.', 'wpubp1' ),
		'not_found_in_trash' => __( 'No job posts found in Trash.', 'wpubp1' )
	);

	$args = array(
		'labels'             => $labels,
		'description'        => __( 'Description.', 'wpubp1' ),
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

	register_post_type( 'book', $args );
}
add_action( 'init', 'wpubp1_jobPostType_init' );
```