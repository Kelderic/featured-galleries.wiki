Hi there! Welcome to the Featured Galleries wiki. This wiki is the main source of documentation for developers working with (or contributing to) the Featured Galleries WordPress plugin.

# Instructions for Front-end Theme Integration:

Just like with Featured Images themes will need to call a Featured Gallery in any template file where the Featured Gallery should appear. I've tried to make this as intuitive as possible.

Just like WordPress comes with `get_post_thumbnail_id()` built-in, you can use `get_post_gallery_ids()` to call the Featured Gallery. As long as it is used inside the loop, it doesn't need to be passed any parameters. In that case, by default, it will return a PHP array with the ID's of all images in the post's Featured Gallery. However, you can also customize the returned value to suit your needs, with up to three parameters.

    get_post_gallery_ids( $postID, $maxImages, $returnType );

**Parameters:**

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