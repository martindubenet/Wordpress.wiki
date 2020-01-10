Because I want the proper way to load my compiled Sass (.scss) files as my theme stylesheet within `wp_head` and add more JavaScript files within the `wp_foot`.

And I also want to load the extended `.css` and `.css.map` files to use my web-inspector when developping on my workstation's localhost.

Versionning files fix the cached CSS issues. So if localhost, `$fakeVersionNumber` match the date as « Year+Day+Hours+Min+Sec ». Else, `$fakeVersionNumber` match only « Year+Day » so the version change once a day.

***

Edit **/functions.php** and add the following code to it:

	/**
	 * Enqueue scripts and styles with conditionnal REMOTE_ADDR.
	 */
	function wpubp1_scripts() {

		// List all stylesheets
		wp_register_style( 'wpubp1-minified', get_template_directory_uri() . '/css/theme.min.css', array(), null, 'all' );
		wp_register_style( 'wpubp1-local', get_template_directory_uri() . '/css/theme.css', array(), $fakeVersionNumber, 'all' );
		wp_register_style( 'wpubp1-localmap', get_template_directory_uri() . '/css/theme.css.map', array(), 
		$fakeVersionNumber, 'all' );
		wp_register_style( 'wpubp1-childtheme-minified', get_stylesheet_directory_uri() . '/css/child-theme.min.css', array(), 
		$fakeVersionNumber, 'all' );
		wp_register_style( 'wpubp1-childtheme-local', get_stylesheet_directory_uri() . '/css/child-theme.css', array(), 
		$fakeVersionNumber, 'all' );
		wp_register_style( 'wpubp1-childtheme-localmap', get_stylesheet_directory_uri() . '/css/child-theme.css.map', array(), 
		$fakeVersionNumber, 'all' );
		
		// Enqueue all stylesheets
		wp_enqueue_style( 'wp_style', get_stylesheet_uri() );

		// Conditional loading for DEV (localhost)
		if (in_array($_SERVER['REMOTE_ADDR'], array('127.0.0.1', '::1'))) {
			// localhost
			$fakeVersionNumber = date('yzHis');
			wp_enqueue_style( 'wpubp1-local' );
			wp_enqueue_style( 'wpubp1-localmap' );

			if ( get_stylesheet_directory_uri() === get_stylesheet_directory_uri() ) {
				wp_enqueue_style( 'wpubp1-childtheme-local' );
				wp_enqueue_style( 'wpubp1-childtheme-localmap' );
			}
		} else {
			// NOT local
			$fakeVersionNumber = date('yz');
			wp_enqueue_style( 'wpubp1-minified' );

			// if this theme is not equal to parent theme, load the `child-theme.css`
			if ( get_stylesheet_directory_uri() === get_stylesheet_directory_uri() ) {
				wp_enqueue_style( 'wpubp1-childtheme-minified' );
			}
		}

		// Conditional loading for CHILD THEME DEV (localhost)
		if ( get_stylesheet_directory_uri() === get_stylesheet_directory_uri() ) {
			$fakeVersionNumber = date('yzHis');
			wp_enqueue_style( 'wpubp1-childtheme-local' );
			wp_enqueue_style( 'wpubp1-childtheme-localmap' );
		} else {
			// NOT local
			$fakeVersionNumber = date('yz');
			wp_enqueue_style( 'wpubp1-childtheme-minified' );
		}

		// bootstrap4 requirements
		wp_enqueue_script( 'bs4_jquery3', 'https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js', null, null, true );
		wp_enqueue_script( 'bs4_popperjs', 'https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.16.0/popper.min.js');
		wp_enqueue_script( 'bs4_minified', 'https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/js/bootstrap.min.js' );

		// underscores scripts
		wp_enqueue_script( 'wpubp1-navigation', get_template_directory_uri() . '/js/navigation.js', array(), $fakeVersionNumber, true );
		wp_enqueue_script( 'wpubp1-skip-link-focus-fix', get_template_directory_uri() . '/js/skip-link-focus-fix.js', array(), $fakeVersionNumber, true );

		if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
			wp_enqueue_script( 'comment-reply' );
		}

		// custom scripts
		wp_enqueue_script( 'wpubp1-ux', get_template_directory_uri() . '/js/theme.js', array(), $fakeVersionNumber, true );
	}
	add_action( 'wp_enqueue_scripts', 'wpubp1_scripts' );