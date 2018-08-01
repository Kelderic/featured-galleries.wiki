### Show the Sidebar In Media Manager

By default, the sidebar is hidden in the media manager/uploader popup. However, if you'd like it to be shown, there is an easy filter that you can add to your functions.php file. Example:

    function show_fg_sidebar( $show_sidebar ) {

        return true; // $show_sidebar = false by default

    } add_filter( 'fg_show_sidebar', 'show_fg_sidebar' );