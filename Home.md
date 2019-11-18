# Required WP Plugins

* [Reveal IDs](https://wordpress.org/plugins/reveal-ids-for-wp-admin-25/)
* [WP Component](https://wordpress.org/plugins/wpcomponent/)
* [WPML (WordPress Multilingual Plugin)](https://wpml.org/)
* WPML recommend a [ list of social sharing plugins](https://wpml.org/documentation/plugins-compatibility/?wpv-plugin-functionality=social-media&wpv_post_search=&wpv_filter_submit=Search) that are compatible.
* [WP Super Cache](https://wordpress.org/plugins/wp-super-cache/)

## Referencing related plugins that _you should_ be install

* [Google Site kit](https://webmasters.googleblog.com/2019/10/site-kit-is-now-available-for-all.html)

### Schema.org within your theme

I did NOT tried (yet) to integrate « [SCHEMA.ORG](https://schema.org/docs/documents.html) » using Wordpress plugins so I can not recommand one product over an other. But I worked at coding rich snippets within dynamique pages before and I can tell that it's a delicate process that requires to ALWAYS validate your markup (using [Google Search's Structure Data Testing Tool](https://search.google.com/structured-data/testing-tool/u/0/?hl=en)).

So feel free to read this post and decide by yourself whichone suits your needs : _[Schema Wordpress Plugins - Improve CTR & Website Ranking](https://www.joomdev.com/blog/entry/best-schema-wordpress-plugins)_.

## Recommanded favorites

* [Link Manager](https://wordpress.org/plugins/link-manager/) : This plugin will enable the **External Links, also known as Blogroll)** feature within your theme. This feature is **SO** useful to allow the theme editors the liberty of managing partnership visibility with associations, memberships or accreditations of a corporation. These links can be put into **categories, imported, exported, added, deleted, and edited**. Those helps acheive better ranking in search engine bots (SEO). Here a tutorial on [how to manage links](https://codex.wordpress.org/Links_Add_New_Screen).
    * OR if you don't like depending on plugins, just add this to **functionc.php** : `add_filter( 'pre_option_link_manager_enabled', '__return_true' );`
* [WP Slick Slider and Image Carousel](https://wordpress.org/plugins/wp-slick-slider-and-image-carousel/) is a robust responsive slider based on the excellent [jQuery Slick carousel](https://kenwheeler.github.io/slick/). I have a minimalistic tutorial regarding how to [custom style it here](https://jsfiddle.net/MartinDubeNet/fdtx1k8s/).

# Wordpress development references

1. **[_wpHierarchy.com_](https://wphierarchy.com/) :** 
Interactive visualization of the Wordpress template hierarchy.
2. **[_underscores.me_](http://underscores.me/) :** 
A free, open sourced [on Github](/automattic/_s), starter theme maintain by _Automatic_, the company behind the Wordpress solution. This theme, **NOT to be used as _Parent Theme_**, is given away to Wordpress.org developers as a clean vanilla theme to start from when integrating mockups as a one time custom theme.

## Beginners help

* **Getting Started with WP.ORG Custom Theming :** <https://developer.wordpress.org/themes/getting-started/>
* « **[_The Wordpress loop explained for beginners_](https://www.elegantthemes.com/blog/tips-tricks/the-wordpress-loop-explained-for-beginners)** » is simply the best blog post I've find to get an easy for (non experienced PHP) coders to understand this WP basic feature.

## Important Functions for Cutom Theming

* **the_excerpt :** https://developer.wordpress.org/reference/functions/the_excerpt/

## Code validation

* **Wordpress validation tools :** <https://developer.wordpress.org/themes/advanced-topics/validating-your-theme/>
