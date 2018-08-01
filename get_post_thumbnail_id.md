### Function

    get_post_gallery_ids( $postID, $maxImages, $returnType );

### Description

`get_post_gallery_ids()` behaves nearly identically to the built-in `get_post_thumbnail_id()` function. Themes call it from single post/page templates, such as `page.php`. It returns the ID numbers for the images that are saved as the current post's Featured Gallery. These numbers can be returned as a PHP array, or as a comma-delimited string.

The theme is responsible for converting these ID numbers into image URLs, and using those URLs in an HTML gallery.

### Parameters

* $postID:
  * Type: Integer
  * Description: The ID of the post/page that you are loading.
  * Default Value: null (which becomes the post ID of the current Post, if the function is called from inside the Loop)
  * Possible Values: Any valid post ID, or null.

* $maxImages:
  * Type: Integer
  * Description: The max number of images to return. If set to -1, all images will be returned.
  * Default Value: -1
  * Possible Values: Any integer from -1 up through infinity.

* $returnType:
  * Type: String
  * Description: The format of the returned image IDs.
  * Default Value: 'array'
  * Valid Values: 'array', 'string'
    * 'array' will cause the function to return the image IDs as a PHP array.
    * 'string' will cause the function to return the image IDs as a comma delimited string.


### Examples

**Example 1:** Set inside the Loop. This returns all images in the Featured Gallery, as an array, then loops through to display each using an HTML `<img>` tag.

    $galleryArray = get_post_gallery_ids();

    foreach ( $galleryArray as $id ) {

        echo '<img src="' . wp_get_attachment_url( $id ) .'">';

    }

**Example 2:** Set inside the Loop. This behaves exactly the same as Example 1, it just has all parameters specifically set to their defaults, to demonstrate what is happening.

    $galleryArray = get_post_gallery_ids( null, -1, 'array' );

    foreach ( $galleryArray as $id ) {

        echo '<img src="' . wp_get_attachment_url( $id ) .'">';

    }

**Example 3:** Set inside the Loop. This returns the first two images in the Featured Gallery, as an array, then loops through to display each using an HTML `<img>` tag.

    $galleryArray = get_post_gallery_ids( null, 2 );

    foreach ( $galleryArray as $id ) {

        echo '<img src="' . wp_get_attachment_url( $id ) .'">';

    }

**Example 4:** Set outside the Loop. This uses a specified post ID (431) and returns all images in that post's Featured Gallery, as an array, then loops through to display each using an HTML `<img>` tag.

    $galleryArray = get_post_gallery_ids( 431 );

    foreach ( $galleryArray as $id ) {

        echo '<img src="' . wp_get_attachment_url( $id ) .'">';

    }

**Example 5:** Set inside the Loop. This returns all images in the Featured Gallery, as an string, then echos that string to the page. I personally don't see how returning the IDs as a string is useful, but it was requested as a feature a long time ago.

    $galleryString = get_post_gallery_ids( null, -1, 'string' );

    echo $galleryString; // THIS WOULD ECHO SOMETHING LIKE: 34,6422,4364