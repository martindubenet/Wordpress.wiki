Because I want the proper way to load my compiled Sass (.scss) files as my theme stylesheet within `wp_head` and add more JavaScript files within the `wp_foot`...

Edit **/functions.php** and add the following code to it:


	/**
	 * Enqueue scripts and styles with conditionnal REMOTE_ADDR.
	 */
	function mytheme_cssjs_scripts() {

		// List all stylesheets
		wp_register_style( 'ub_base-minified', get_template_directory_uri() . '/css/theme.min.css', array(), null, 'all' );
		wp_register_style( 'ub_base-local', get_template_directory_uri() . '/css/theme.css', array(), null, 'all' );
		wp_register_style( 'ub_base-localmap', get_template_directory_uri() . '/css/theme.css.map', array(), null, 'all' );
		// Enqueue all stylesheets
		wp_enqueue_style( 'wp_style', get_stylesheet_uri() );

		// Conditional loading for DEV (localhost)
		if (in_array($_SERVER['REMOTE_ADDR'], array('127.0.0.1', '::1'))) {
			// localhost
			wp_enqueue_style( 'ub_base-local' );
			wp_enqueue_style( 'ub_base-localmap' );
		} else {
			// NOT local
			wp_enqueue_style( 'ub_base-minified' );
		}

		// bootstrap4 requirements
		wp_enqueue_script( 'jquery3', 'https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js' );
		wp_enqueue_script( 'popperjs', 'https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.16.0/popper.min.js');
		wp_enqueue_script( 'bootstrap4_js', 'https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/js/bootstrap.min.js' );

		// underscores scripts
		wp_enqueue_script( 'ub_base-navigation', get_template_directory_uri() . '/js/navigation.js', array(), '20151215', true );
		wp_enqueue_script( 'ub_base-skip-link-focus-fix', get_template_directory_uri() . '/js/skip-link-focus-fix.js', array(), '20151215', true );

		if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
			wp_enqueue_script( 'comment-reply' );
		}
	}
	add_action( 'wp_enqueue_scripts', 'mytheme_cssjs_scripts' );