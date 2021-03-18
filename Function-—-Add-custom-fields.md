> _A **Custom Field** is composed of a `key` and a `value` metadatas associated with a post type. You only need to create a new `key` once, after which you can assign a `value` to that key **for every post** (of the same type), if you so desire. You can also assign more than one `value` to a `key`._

* https://wordpress.org/support/article/custom-fields/
* tutorial « [_WordPress Custom Fields 101: Tips, Tricks, and Hacks_](https://www.wpbeginner.com/wp-tutorials/wordpress-custom-fields-101-tips-tricks-and-hacks/) »

# Adding Custom Fields (_CF_) data

### Output _CF_ in the theme :

Use [`the_meta()`](https://developer.wordpress.org/reference/functions/the_meta/) function to display a list of post custom fields.

> Note : _This function will ignore meta_keys that begin with an underscore (`_*`)._

### Input _CF_ in a post :

1. Edit the post or page,
1. Click on the _vertical ellipsis_ « **⋮** » button (located at the top of the right sidebar of the screen),
1. From the contextual menu, click « _**Options**_ »,
1. From the « _Options_ » modal window,
   * Check the ✅ « _**Custom fields**_ » option located the _Advanced panels_ section,
   * Click « _**Enable & Reload**_ » button.
1. This will enable the _**Custom Fields**_ widget located under the main (Gutenberg) text editor area.

![Custom Fields widget](https://i0.wp.com/wordpress.org/support/files/2018/10/custom_field_example.jpg)
