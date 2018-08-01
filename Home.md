Hi there! Welcome to the Featured Galleries wiki. This wiki is the main source of documentation for developers working with (or contributing to) the Featured Galleries WordPress plugin.

_Please note, this plugin is **not for end users**. This plugin is meant to theme developers, or theme setup-ers. Regulars users can add this to an existing site, but you need to understand basic PHP, because this plugin only handles the backend._

### Setup Overview

This plugin handles the backend/admin part of gallery creation. It adds a metabox that lets users open the MediaManager and select images. It handles saving the IDs of the selected images to post metadata.

What you are responsible for is adding the HTML gallery code to your theme files, and using the PHP API provided by Featured Galleries to retrieve the image IDs and convert them to image URLs.

### Step 1: Front-End Theme Integration

As stated above, the main responsibility of someone using Featured Galleries is to integrate it into a theme. This can be done by using the `get_post_gallery_ids()` function that is provided by the plugin. When used on a single post or page, the function will return the ID numbers of the images that are included in the Featured Gallery linked to that page.

For details on how to use this function, see [Front-End Integration Instructions](https://github.com/Kelderic/featured-galleries/wiki/Front-End-Theme-Integration)

### Step 2: [Working with Custom Post Types](https://github.com/Kelderic/featured-galleries/wiki/Working-with-Custom-Post-Types)


### Optional: [Customizing The MediaManager Modal](https://github.com/Kelderic/featured-galleries/wiki/Customizing-The-MediaManager-Modal)
