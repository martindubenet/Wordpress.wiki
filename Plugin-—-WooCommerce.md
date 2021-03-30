> WooCommerce is the world’s most popular (and FREE) open-source eCommerce solution. It is also [translation ready and supported](https://wpml.org/documentation/related-projects/woocommerce-multilingual/) by [_WPML_ plugin](/martindubenet/Wordpress/wiki/Plugin-%E2%80%94-WPML-translations).

## Tutoriel pour les produits vendus au Québec

1. [Configuration manuelle des taxes de ventes du Canada dans Woocommerce](https://www.wenovio.com/2020/07/13/guide-woocommerce-configuration-manuelle-des-taxes-du-canada/)

### Activer la taxe
1. Sidebar menu &nbsp;↦&nbsp; « _**Woocommerce**_ »  &nbsp;↦&nbsp; Onglet « _**Général**_ »,
1. Descendre à la ligne « _**Activer la taxe**_ »,
1. Cocher l'option « **✅ Activer le calcul et le coût des taxes** »

## Development tutorials

1. [Start with WooCommerce in 5 Steps](https://docs.woocommerce.com/document/start-with-woocommerce-in-5-steps/)
1. [WooCommerce Theme Developer Handbook](https://docs.woocommerce.com/document/woocommerce-theme-developer-handbook/)

### Best Practice

[Use **hooks** within your functions.php (or plugin)](https://docs.woocommerce.com/document/woocommerce-theme-developer-handbook/#section-3) to polulate the « `woocommerce.php`» template using your theme's `page.php` markup as a reference.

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