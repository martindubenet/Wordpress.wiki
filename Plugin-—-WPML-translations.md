WPML includes its own automatic update and install process. After you install the base WPML plugin once, you can auto-install its components and receive upgrades directly to the WordPress admin.

# Step by step installation instructions

https://wpml.org/faq/install-wpml/

1. Login to [WPML.org](https://wpml.org/account/).
2. Buy the licence option that best fits your needs: « _**Blog**_ », « _**CMS**_ » or « _**Agency**_ ». « _CMS_ » is recommanded but take the latest if you're planing on developping more then 3 sites this year.
3. [Download the plugin's ZIP files](https://wpml.org/account/downloads/) on your workstation.
4. Upload the plugin's folders on the server.
5. Follow the [Installation instructions from WPML](https://wpml.org/faq/install-wpml/).

**Note:** If you don't have an FTP account to access the server you can **_Upload Plugin_** using the button available on the « _Add New Plugin_ » page from the Dashboard.

![Upload New Plugins](https://wpml.org/wp-content/uploads/2012/08/upload-plugin.jpg)


***

## WPML instructions

### [Developers Information](https://wpml.org/documentation/support/)



### [Translating your contents](https://wpml.org/documentation/translating-your-contents/)

1. [List of supported Themes](https://wpml.org/documentation/theme-compatibility/)
2. [List of supported Plugins](https://wpml.org/documentation/plugins-compatibility/)

#### [Translating the theme you created](https://wpml.org/documentation/support/translating-the-theme-you-created/)

| Context | Code Before | Code After |
| --- | --- | --- |
| **String with echo** | `Name <?php if ($req) echo ('(required)'); ?>` | `<?php _e('Name', 'wpml_theme'); ?> <?php if ($req) _e('(required)', 'wpml_theme'); ?>` |
| **<input> with echo** | `<input type="text" name="author" id="author" value="<?php echo $comment_author; ?>" />` | `<input type="text" name="author" id="author" value="<?php echo $comment_author; ?>" />` |
| **Conditional without echo** | `<?php comments_number('No Responses', 'One Response', '% Responses');?>` | `<?php comments_number(__( 'No Responses', 'wpml_theme'), __('One Response', 'wpml_theme'), __('% Responses', 'wpml_theme'));?>` |
| **With parameters** | `by <?php get_the_author(); ?>` | `<?php printf( __('by %s', 'wpml_theme' ), get_the_author() ); ?>` |

#### [Translate your theme using .mo files](https://wpml.org/documentation/support/translating-the-theme-you-created/#collecting-all-the-theme-strings)

> _Install the free version of [PoEdit](https://poedit.net/)_

#### [Translating content created with page builders](https://wpml.org/documentation/translating-your-contents/page-builders/)

Also available as a [video tutorial: _Using WPML to easily translate pages you build visually_](https://www.youtube.com/watch?v=AzxsHDjMA48).

##### Supported page builders plugins

* WPBakery Page Builder
* Divi Builder
* Cornerstone
* Avia Builder (Enfold theme)
* Beaver Builder
* [Fusion Builder](https://theme-fusion.com/documentation/avada/translations/translation-basics/) (Avada theme)
* [Elementor](https://wpml.org/documentation/plugins-compatibility/elementor/)
* SiteOrigin Page Builder

