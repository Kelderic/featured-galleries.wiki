### Adding Featured Galleries to a Custom Post Type

I've included a hook to allow you to easily integrate featured galleries into a custom post type. In your theme `functions.php` file, simply add something along these lines:
   
    function add_featured_galleries_to_ctp( $post_types ) {

        array_push($post_types, 'custom_post_type'); // ($post_types comes in as array('post','page'). If you don't want FGs on those, you can just return a custom array instead of adding to it. )

        return $post_types;

    }

    add_filter('fg_post_types', 'add_featured_galleries_to_ctp' );

That would add Featured Galleries to the custom post type with the slug of 'custom_post_type'. To add it to a custom post type with a slug of 'books', you'd do this:

    function add_featured_galleries_to_ctp( $post_types ) {
        array_push($post_types, 'books'); // ($post_types comes in as array('post','page'). If you don't want FGs on those, you can just return a custom array instead of adding to it. )
        return $post_types;
    }
    add_filter('fg_post_types', 'add_featured_galleries_to_ctp' );