### Download Advanced Custom Fields (ACF)
* **Free :** https://wordpress.org/plugins/advanced-custom-fields/
* **PRO :**
   1. [View pricing](https://www.advancedcustomfields.com/pro/#pricing-table),
   1. Buy it,
   1. [Download the latest _PRO_ version and get your licence key](https://www.advancedcustomfields.com/my-account/view-licenses/) from your account.
1. Read instructions:
   * [_Including ACF within a plugin or theme_](https://www.advancedcustomfields.com/resources/including-acf-within-a-plugin-or-theme/)

## How to use ACF

1. Analyse your needs,
1. From the Dashboard menu click on the **ACF**,
   1. **Add or Edit** your fields groups,
   1. **Location** : Define where those field(s) should appear within the Wordpress webapp (_post, page, page template, custom post, taxonomy_),
   1. **Settings** : Define the layout of this group.
1. Navigate to (ACF) **Tools** from the menu,
   1. Click the **Export the PHP** option to [register your fields](https://www.advancedcustomfields.com/resources/register-fields-via-php/),
   1. Copy/Paste the PHP lines within your theme’s `functions.php` file.
1. Use the proper [ACF function](https://www.advancedcustomfields.com/resources/#functions) to « [get the fields](https://www.advancedcustomfields.com/resources/get_fields/) » in your custom page template (ex.: `singular-product.php`).

> _A best practice is to encasulate the `'title'`, `'label'`, `'instructions'` or whatever values within the **translation ready format** `__('Value string', 'Instruction for translators', 'textDomain')` on the  for [multilingual fields](https://www.advancedcustomfields.com/resources/multilingual-custom-fields/)._