A tutorial on [how to change your user password through phpMyAdmin](https://wordpress.org/support/article/resetting-your-password/#through-phpmyadmin) when you can't remember it for `/wp-login.php`.

# Required WP Plugins

* [JetPack](https://wordpress.org/plugins/jetpack/)
* [Show IDs by 99 Robots](https://wordpress.org/plugins/wpsite-show-ids/)
* [WP Component](https://wordpress.org/plugins/wpcomponent/) _This plugin hasn’t been tested with the latest 3 major releases of WordPress._
* [WPML (WordPress Multilingual Plugin)](/martindubenet/Wordpress/wiki/Plugin-—-WPML-translations)
* WPML recommend a [ list of social sharing plugins](https://wpml.org/documentation/plugins-compatibility/?wpv-plugin-functionality=social-media&wpv_post_search=&wpv_filter_submit=Search) that are compatible.
* [WP Super Cache](https://wordpress.org/plugins/wp-super-cache/)

# Wordpress development references

1. **[_wpHierarchy.com_](https://wphierarchy.com/) :** 
Interactive visualization of the [Wordpress template hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/).
2. **[_underscores.me_](http://underscores.me/) :** 
A free, open sourced [on Github](/automattic/_s), starter theme maintain by _Automatic_, the company behind the Wordpress solution. This theme, **NOT to be used as _Parent Theme_**, is given away to Wordpress.org developers as a clean vanilla theme to start from when integrating mockups as a one time custom theme.

## Helpful ressources

* [Codex](https://codex.wordpress.org/)
* [WordPress Support](https://wordpress.org/support/) (_portal_)
  * [WordPress Lessons](https://wordpress.org/support/article/wordpress-lessons/)
* [Wordpress.tv](https://wordpress.tv/) : Free videos tutorials
* **Getting Started with WP.ORG Custom Theming :** <https://developer.wordpress.org/themes/getting-started/>
* « **[_The Wordpress loop explained for beginners_](https://www.elegantthemes.com/blog/tips-tricks/the-wordpress-loop-explained-for-beginners)** » is simply the best blog post I've find to get an easy for (non experienced PHP) coders to understand this WP basic feature.
* [SmashingMagazine's Wordpress](https://www.smashingmagazine.com/category/wordpress/) related articles.

## Custom Theme Development

### Theme Unit Test Data
WordPress's theme unit test data is an XML data file, maintained by [Automattic](https://automattic.com/), that contains dummy content for WordPress theme development. It is used by WordPress theme developers to test their themes. It is also used by WordPress theme review team to test the themes for inclusion in WordPress theme directory.

1. Download this XML file : https://wpcom-themes.svn.automattic.com/demo/theme-unit-test-data.xml
2. Then go to your Wordpress site Dashboard. From the side menu, go to `Tools` > `Import`.
3. From the IMPORT window, click on **Wordpress > Install now** (last option at he bottom).
4. Click **Activate Plugin & Run Importer**.
5. Click the **Choose** button and select the XML file you downloaded (from step 1).
6. Your done. You shouild now have a wide variaty of contents to develop your theme with.

### Important Functions for Custom Theming

| [**developer.wordpress.org/reference/functions**](https://developer.wordpress.org/reference/functions/) |
| --- |

* `add_editor_style` : https://developer.wordpress.org/reference/functions/add_editor_style/
* `esc_html_e` : https://developer.wordpress.org/reference/functions/esc_html_e/
* `get_header` : https://codex.wordpress.org/Function_Reference/get_header/
* `register_post_type` : https://developer.wordpress.org/reference/functions/register_post_type/
* `the_excerpt` : https://developer.wordpress.org/reference/functions/the_excerpt/
* `wp_nav_menu` : https://developer.wordpress.org/reference/functions/wp_nav_menu/

## Code validation

* **Wordpress validation tools :** <https://developer.wordpress.org/themes/advanced-topics/validating-your-theme/>
