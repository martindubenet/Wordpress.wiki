Open `/functions.php`

Add the following function:

	/**
	 * Enqueue my scripts and styles with conditionnal REMOTE_ADDR
	 */
	function custom_css_js() {
		wp_enqueue_style( 'wp_stylesheet', get_stylesheet_uri() );
		wp_enqueue_style( 'ub_base-style', get_template_directory_uri() . '/css/theme.min.css', array(), null, 'all' );

		wp_enqueue_script( 'ub_base-navigation', get_template_directory_uri() . '/js/navigation.js', array(), '20151215', true );

		wp_enqueue_script( 'ub_base-skip-link-focus-fix', get_template_directory_uri() . '/js/skip-link-focus-fix.js', array(), '20151215', true );

		if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
			wp_enqueue_script( 'comment-reply' );
		}
	}
	add_action( 'wp_enqueue_scripts', 'custom_css_js' );