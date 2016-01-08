This is an example of how to style the archive template for the testimonials. These will be displayed in columns and resemble quote blocks.

    <?php

	// Force full width content
	add_filter( 'genesis_pre_get_option_site_layout', '__genesis_return_full_width_content' );

	// Remove entry header having title and post info incl. markup
	remove_action( 'genesis_entry_header', 'genesis_entry_header_markup_open', 5 );
	remove_action( 'genesis_entry_header', 'genesis_do_post_title' );
	remove_action( 'genesis_entry_header', 'genesis_post_info', 12 );
	remove_action( 'genesis_entry_header', 'genesis_entry_header_markup_close', 15 );

	// Remove entry meta from entry footer
	remove_action( 'genesis_entry_footer', 'genesis_post_meta' );


	// Title and byline in entry content - opening markup
	add_action( 'genesis_entry_content', 'sk_title_byline_markup' );
	function sk_title_byline_markup() {
		echo '<div class="title-byline">';
	}

	// Title
	add_action( 'genesis_entry_content', 'genesis_do_post_title' );

	// Byline and closing markup
	add_action( 'genesis_entry_content', 'sk_display_byline' );
	function sk_display_byline() {
		echo '<p class="byline">' . get_post_meta( get_the_ID(), '_byline', true ) . '</p>';
		echo '</div>'; // end .title-byline
	}

	// Display Featured image in entry footer
	add_action( 'genesis_entry_footer', 'sk_display_featured_image' );
	function sk_display_featured_image() {
		if ( $image = genesis_get_image( 'format=url&size=testifier-thumbnail' ) ) {
			printf( '<div class="testifier-photo"><a href="%s" rel="bookmark"><img src="%s" alt="%s" /></a></div>', get_permalink(), $image, the_title_attribute( 'echo=0' ) );

		}
	}

	/**
	 * Display as Columns. Thanks Bill Erickson.
	 *
	 */
	function mc_testimonial_post_class( $classes ) {

		if ( is_main_query() ) { // conditional to ensure that column classes do not apply to Featured widgets
			$columns = 3; // Set the number of columns here

			$column_classes = array( '', '', 'one-half', 'one-third', 'one-fourth', 'one-fifth', 'one-sixth' );
			$classes[] = $column_classes[$columns];
			global $wp_query;
			if( 0 == $wp_query->current_post || 0 == $wp_query->current_post % $columns )
				$classes[] = 'first';
		}

		return $classes;
	}
	add_filter( 'post_class', 'mc_testimonial_post_class' );

	// Force excerpts
	add_filter( 'genesis_pre_get_option_content_archive', 'sk_show_excerpts' );
	function sk_show_excerpts() {
		return 'excerpts';
	}

	// Modify the length of excerpts
	add_filter( 'excerpt_length', 'sp_excerpt_length' );
	function sp_excerpt_length( $length ) {
		return 30; // pull first 30 words
	}

	// Modify the Excerpt read more link
	add_filter( 'excerpt_more', 'new_excerpt_more' );
	function new_excerpt_more( $more ) {
	    return '... <a class="more-link" href="' . get_permalink() . '">Read More</a>';
	}

	genesis();