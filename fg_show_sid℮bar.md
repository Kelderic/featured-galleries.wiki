### Filter

```php
add_filter( 'fg_show_sidebar', 'show_featured_galleries_mediamanagermodal_sidebar' );
```

### Description

This filter allows themes to show, rather than hide, the right sidebar on the media manager modal, by filtering a boolean which is set to `false` by default.

### Callback Parameters

* $postTypes:
  * Type: Array
  * Description: An array of post types which featured galleries will be enabled on
  * Default Value: `['post','page']`
  * Possible Values: An array with text values. Any text value which isn't a valid post type will be ignored 

* $showSidebar:

  * Type: Boolean
  * Description: A boolean which controls whether the right sidebar will be shown in the Media Manager Modal
  * Default Value: `false`
  * Possible Values: `false`, `true`


### Examples


```php
function show_featured_galleries_mediamanagermodal_sidebar( $showSidebar ) {

    $showSidebar = true;

    return $showSidebar ;

}

add_filter( 'fg_show_sidebar', 'show_featured_galleries_mediamanagermodal_sidebar' );
````