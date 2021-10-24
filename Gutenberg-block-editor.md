### Features

* Default blocks
   1. Common Blocks
   1. Embeds
   1. Formatting
   1. Layout Elements
   1. Widgets
* Optional blocks (_needs to be enable_)
   1. My Custom Blocks

![Native Gutenberg Blocks](https://miro.medium.com/max/1400/0*-OGV0O7MU6fD8Vie.png)

> _Read this to overview all that Gutenberg as to offer : «&nbsp;[WordPress Gutenberg Blocks List, Toolbars and Options](https://medium.com/@AmDee_Elyssa/wordpress-gutenberg-blocks-list-toolbars-and-options-4a679d7822f9)&nbsp;»._



&nbsp;

## Create a common custom blocks via Gutenberg

> _The contents of these custom blocks are statics. If you edit it in a specific post it is gonna get updated in EVERY pages or posts where it has been used._

1. Whether you are in a _Page_ or a _Post_ does not matter for the following instructions, just make sur to **publish it at the end**,
1. Position yourself **within the Guteinberg** editor,
1. **Make a content** that you want to reuse in other pages or posts. Wheter your content is created from _**View**_ or _**HTML**_ mode does not matter.
1. From the Guteinberg contextual menu, chose the following options in that same order:
   1. _**Create a group**_,
   2. _**Save as a custom block**_.
1. **Name it**. This name is gonna be helpful to access it quickly via the **Block Searchbar**.
1. **Publish** the page where this block has been created first,
1. From there your custom block is listend under the «_**My Custom Blocks**_».

> _Example from **Advanced Custom Fields (ACF)** on how to register a custom block type using their [`acf_register_block_type()` function](https://www.advancedcustomfields.com/resources/acf_register_block_type/) with their [block API v2](https://www.advancedcustomfields.com/resources/block-api-v2/)._

&nbsp;

## Theme Support

* https://developer.wordpress.org/block-editor/developers/themes/theme-support/
* [Function `add_theme_support()`](https://developer.wordpress.org/reference/functions/add_theme_support/)
   * https://developer.wordpress.org/block-editor/how-to-guides/themes/theme-support/

#### Native parameters

* custom-background
* custom-header
* custom-header-uploads
* custom-logo
* html5
* post-formats
* post-thumbnails
* responsive-embeds
* starter-content
* title-tag


&nbsp;

## Gutenberg Components

* Patheon's eBook [A Developer’s Adoption Guide to WordPress Gutenberg Editor](https://pantheon.io/sites/default/files/pdf/Pantheon-ebook-GutenbergAdoptionGuide.pdf) (pdf)
* List of all [React Components](https://github.com/WordPress/gutenberg/tree/master/packages/components/src/)


### Tutorials

* « **[_Block Editor: How To_](https://developer.wordpress.org/block-editor/how-to-guides/)** » from _Developer.Wordpress.org_.
* **[Gutenberg from Scratch](https://www.youtube.com/watch?v=J71to18QaXs&list=PLriKzYyLb28lHhftzU7Z_DJ32mvLy4KKH) playlist:**
  1. Customize Global Theme Features: https://youtu.be/J71to18QaXs
  1. How to Create a Custom Block: https://youtu.be/2CGFLwSoDbY
  1. NPM Build Setup for Gutenberg: https://youtu.be/jwIpsW3UoUI
  1. How to Create and Set Attributes: https://youtu.be/tML_46IPjcc
  1. How to Use the RichText Markup Element: https://youtu.be/_mLPsCDvK3Q
  1. How to Use the ColorPalette Element: https://youtu.be/wj6HkXMplNY
  1. Create a Custom Media Uploader: https://youtu.be/QHpUELUrwpo
  1. Background Image, Colors, and Range Controller: https://youtu.be/OnhB92-wQRo
  1. Front-end Style and Editor Style: https://youtu.be/TD51P6HRLcA

### Blocks Development

* Gutenberg handbook: https://developer.wordpress.org/block-editor/reference-guides/block-api/block-registration/



&nbsp;

## Gutenberg Block Pattern to replace Page Builder plugins

The time has come. The WordPress Gutenberg block editor has become reliable enough to power your existing website. You can now eschew that aged page builder plugin in favor of a native content editor.

1. Learn the _Gutenberg Block Pattern **API**_ : https://developer.wordpress.org/block-editor/developers/block-api/block-patterns/
1. Create a simple _Gutenberg Block **Pattern**_ in WordPress : https://speckyboy.com/create-simple-gutenberg-block-pattern-wordpress/
1. Switch from a _Page Builder_ to the WordPress _Gutenberg Block **Editor**_ : https://speckyboy.com/page-builder-wordpress-gutenberg-block-editor/


## Coding parallax effects via Gutenberg

1. [Add Parallax Effect to Background Image by Gutenberg Editor](https://leap-in.com/add-parallax-effect-to-gutenberg-background-image-in-wordpress-5-0-5minssample-attached/)
1. _How to Create a Parallax Scrolling Effect on Any WordPress Theme_ > [Method 2: Parallax Scrolling Effect With CSS](https://www.greengeeks.com/tutorials/how-to-create-a-parallax-effect-on-any-wordpress-theme/)