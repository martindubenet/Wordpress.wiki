# https://wordpress.org/plugins/woocommerce/

> WooCommerce is the world’s most popular (and FREE) open-source eCommerce solution. It is also [translation ready and supported](https://wpml.org/documentation/related-projects/woocommerce-multilingual/) by [_WPML_ plugin](/martindubenet/Wordpress/wiki/Plugin-%E2%80%94-WPML-translations).


<p>&nbsp;</p>

## Tutoriel pour les produits vendus au Québec

1. [Configuration manuelle des taxes de ventes du Canada dans Woocommerce](https://www.wenovio.com/2020/07/13/guide-woocommerce-configuration-manuelle-des-taxes-du-canada/)

### Activer la taxe
1. Sidebar menu &nbsp;↦&nbsp; « _**Woocommerce**_ »  &nbsp;↦&nbsp; Onglet « _**Général**_ »,
1. Descendre à la ligne « _**Activer la taxe**_ »,
1. Cocher l'option « **✅ Activer le calcul et le coût des taxes** »


<p>&nbsp;</p>

## WooCommerce's StoreFront master theme

> https://docs.woocommerce.com/documentation/themes/storefront/

**StoreFront** is the default (free) master theme maintained by WooCommerce. They sale a bunch of plugins to extend the default functionality and features.

* [Codex for StoreFront](https://docs.woocommerce.com/documentation/themes/storefront/woocommerce-codex-storefront/)
* [StoreFront Extensions](https://docs.woocommerce.com/documentation/themes/storefront/extensions-storefront/)
* [StoreFront Child Themes](https://docs.woocommerce.com/documentation/themes/storefront/child-themes/)


<p>&nbsp;</p>

## Custom theme development tutorials

1. [Start with WooCommerce in 5 Steps](https://docs.woocommerce.com/document/start-with-woocommerce-in-5-steps/)
1. [WooCommerce Theme Developer Handbook](https://docs.woocommerce.com/document/woocommerce-theme-developer-handbook/)

### Best practices to customize WooCommerce plugin from your theme

[Use **hooks** within your functions.php (or plugin)](https://docs.woocommerce.com/document/woocommerce-theme-developer-handbook/#section-3) to polulate the « `woocommerce.php`» template using your theme's `page.php` markup as a reference.

#### Overriding WooCommerce templates

[Edit files in an **upgrade-safe method** using overrides](https://docs.woocommerce.com/document/template-structure/). Copy the template into a directory within your theme named `/woocommerce` keeping the same file structure but removing the `/templates/` subdirectory.

#### Style WooCommerce via _functions.php_

> [_Disable the default stylesheet_](https://docs.woocommerce.com/document/disable-the-default-stylesheet/)

1. Stop WooCommerce plugin from loading all or specific stylesheets using their `woocommerce_enqueue_styles` method.
1. Add your custom stylesheets within their plugin using the `wp_enqueue_woocommerce_style` allowing you to overrule _woocommerce.css_.

### Available features

#### Enable Product Gallery

> _This is optional. You do not have to support all 3 parts of the gallery._

```
add_theme_support( 'wc-product-gallery-zoom' );
add_theme_support( 'wc-product-gallery-lightbox' );
add_theme_support( 'wc-product-gallery-slider' );
```

### WooCommerce data file xml for theme developer


<p>&nbsp;</p>

## Woocommerce Sub-Plugins

1. [Deposits for Woocommerce (_Free_)](https://wordpress.org/plugins/deposits-for-woocommerce/) by [CodeiXER](https://codeixer.com/).
1. [Woocommerce Deposits](https://docs.woocommerce.com/document/woocommerce-deposits/) by **Woocommerce**.