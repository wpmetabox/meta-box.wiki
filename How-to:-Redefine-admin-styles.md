Currently the only way to remove/replace the default style definitions (a.k.a. jQueryUI Theme) is to write a custom plugin and remove/replace files on their hooks after _meta box core_ loaded them.

The following plugin is untested (the inspector works): Please remove this line, if you can confirm that it works.

bc.. <?php
/*
Plugin Name: Meta Box Style Police
Plugin URI: https://github.com/rilwis/meta-box.git
Description: Inspect & replace styles for the meta box class bundle
Author: Franz Josef Kaiser
Version: 0.1
License: GNU GPL v2
Author URI: https://github.com/franz-josef-kaiser
*/

/**
 * Unregister default and add new styles
 * You'll have to inspect what's currently registered and remove stuff
 * yourself
 * @example Replace jQueryUI theme
 * @return void
 */
function meta_box_styles_reloaded()
{
	# >>>> Pick what you need, remove the rest
		// Shared: Time & Date
		wp_dequeue_style( 'jquery-ui-theme' );
		wp_dequeue_style( 'jquery-ui-datepicker' );
		wp_dequeue_style( 'jquery-ui-slider' );
		// Time
		wp_dequeue_style( 'jquery-ui-timepicker' );
		wp_dequeue_style( 'rwmb-time' );
		// Date
		wp_dequeue_style( 'rwmb-date' );
		// Color
		wp_dequeue_style( 'rwmb-color' );
		// TinyMCE / WYSIWYG - visual editor
		wp_dequeue_style( 'rwmb-meta-box-wysiwyg' );
		// Image Upload
		wp_dequeue_style( 'rwmb-image' );
		// File Upload
		wp_dequeue_style( 'rwmb-file' );
	# <<<<

	# >>>> Register your new libraries
		$url = "YOUR_CUSTOM_URL/whatever";
		wp_enqueue_style( 'jquery-ui-theme', "{$url}/file.css", array(), '1.8.16' );
		wp_enqueue_style( 'jquery-ui-datepicker', "{$url}/file.css", array( 'jquery-ui-core', 'jquery-ui-theme' ), '1.8.16' );
		wp_enqueue_style( 'jquery-ui-slider', "{$url}/file.css", array( 'jquery-ui-core', 'jquery-ui-theme' ), '1.8.16' );
		wp_enqueue_style( 'jquery-ui-timepicker', "{$url}/file.css", array( 'jquery-ui-datepicker', 'jquery-ui-slider' ), '1.8.16' );
	# <<<<
}
add_action( 'admin_print_styles-post.php', 'meta_box_styles_reloaded', 20 );
add_action( 'admin_print_styles-post-new.php', 'meta_box_styles_reloaded', 20 );


/**
 * Inspector
 * Shows all attached styles for post new/edit screens
 * 
 * @since 4.0.1
 * @return void
 */
function meta_box_styles_inspector()
{
	# inspect:
	echo '<pre>'; 
		print_r( $GLOBALS['wp_filter']['admin_print_styles-post.php'] ); 
		print_r( $GLOBALS['wp_filter']['admin_print_styles-post-new.php'] ); 
	echo '</pre>';
}
# Uncomment to inspect:
# add_action( 'shutdown', 'meta_box_styles_inspector' );
?>