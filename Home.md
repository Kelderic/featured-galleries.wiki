Hi there! Welcome to the Featured Galleries wiki. This wiki is the main source of documentation for developers working with (or contributing to) the Featured Galleries WordPress plugin.

_Please note, this plugin is **not for end users**. This plugin is meant to theme developers, or theme setup-ers. Regulars users can add this to an existing site, but you need to understand basic PHP, because this plugin only handles the backend._

### Setup Overview

This plugin handles Featured Galleries in the same way that WordPress handles Featured Images. IE, it handles the backend/admin part of gallery creation by adding an admin metabox that lets users open the MediaManager and select images. Image IDs are then saved in post metadata, and themes are responsible for using PHP code to get those image IDs, convert them to image URLs, and display them on the page.

WordPress comes with [`get_post_thumbnail_id()`](https://developer.wordpress.org/reference/functions/get_post_thumbnail_id/) built-in. Featured Galleries adds [`get_post_gallery_ids`](https://github.com/Kelderic/featured-galleries/wiki/get_post_gallery_ids). As long as it is used on a single post or page template, it doesn't need to be passed any parameters. In that case, by default, it will return a PHP array with the ID's of all images in the post's Featured Gallery. However, you can also customize the returned value to suit your needs, with up to three parameters.

For details on how to use this function, see [`get_post_gallery_ids`](https://github.com/Kelderic/featured-galleries/wiki/get_post_gallery_ids) docs.

### Working with Custom Post Types

By default, Featured Galleries are enabled on Posts and Pages. The plugin comes with a filter, [`fg_post_types`](https://github.com/Kelderic/featured-galleries/wiki/fg_post_types) to allow you to easily integrate featured galleries into any custom post type(s).

### Optional: [Customizing The MediaManager Modal](https://github.com/Kelderic/featured-galleries/wiki/Customizing-The-MediaManager-Modal)
