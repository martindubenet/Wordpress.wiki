> _A link tink to my [Ui common Fr/En strings to translate](https://docs.google.com/spreadsheets/d/1MNYv_yO8KUgvw3YZfq4B7tedrOCrR4WHf2uJqINbDL4/edit?usp=sharing)_

### References

1. «[_Translating WordPress_](https://translate.wordpress.org/)» project to get `.po` or contribute in translations for popular themes or plugins.
1. «[_Theme Guide: Internationalization_](https://developer.wordpress.com/themes/i18n/)» by Developer.Wordpress.com
1. «[_Translating the theme you created_](https://wpml.org/documentation/support/translating-the-theme-you-created/)» by WPML.
1. «[_Internationalize your wordpress site_](https://www.smashingmagazine.com/2018/01/internationalize-your-wordpress-website/)» by Lizzie Kardon on Smashing Magazine.
1. «[_How to Localize a WordPress Theme and Make it Translation Ready_](https://wpmudev.com/blog/how-to-localize-a-wordpress-theme-and-make-it-translation-ready/)» by Raelene Morey on _WP MU Dev_.
1. «[gettext](https://en.wikipedia.org/wiki/Gettext)» system and «[i18n](https://en.wikipedia.org/wiki/Internationalization_and_localization)» internationalization and localization protocols.

![String translation format](https://i.imgur.com/Vpn47xC.png)

1. **String** to translate,
1. **Plural** format,
1. **Counter** to specify starting from how many does the _Single form_ switch to it's _**Plural form**_. _Usually_ «&nbsp;2&nbsp;».
1. **Context** are comments to help the translators understand what this string is about,
3. **Text Domain** where the string is used according to gettext/i18n standards.<br>_In Wordpress that would be your theme’s `Text Domain` slug declared in `/style.css`._

&nbsp;

## Method

### `en_US` first!

> _Since 2014 the «[_Language Chooser in 4.0_](https://make.wordpress.org/core/2014/09/05/language-chooser-in-4-0/)» is setting the `WPLANG` parameter that defines the language of the Wordspress solution. This parameter’s value is useful **ONLY for unilingual websites** or specific function like the one below to [debug `slug`](#debug-slug-translation)._

When dealign with translations (in WordPress) it is mandatory to compose your strings of text in **_US English_ (`en_US`)**, not in any other (Canadian) English variant. Since Wordpress, like most of the webapps today, is coded by/for Americans. And both our primary tools and the vanilla Wordpress.org applications are set as `en_US` by default.

This means that if you composed your strings of text in _French_, _Spanish_ or whatever other language this means that you FIRST need to translate your sources files right away in `en_US` **BEFORE starting** your `pot` template otherwise you will hit a wall later on. 

### In your theme/plugin…

1. Regroup all your strings within a `.pot` file named according to the EXACT name of your Theme/Plugin directory,
1. In your PHP Theme/Plugin declaration, the comments at the biginning of the main file (`./anyplugin/anyplugin.php`), add the `Domain Path` parameter : `Domain Path: /languages/`.
1. Open `yourPlugin.pot` using the [Poedit](https://poedit.net/) free app,
   1. Specify in what lang you want to translate the PO Template,
   1. Translate the strings,
   1. Save the file as « _Language_ » and « _Country_ » [ in their ISO-639 format](https://www.fincher.org/Utilities/CountryLanguageList.shtml) : `fr_CA.po`.

### Files

```
./yourPlugin/languages/en_CA.mo
./yourPlugin/languages/en_CA.po
./yourPlugin/languages/fr_CA.mo
./yourPlugin/languages/fr_CA.po
./yourPlugin/languages/fr_FR.mo
./yourPlugin/languages/fr_FR.po
./yourPlugin/languages/yourPlugin.pot
```

### PHP method

> _If you need to integrate a_ `<br>` _(break line) within a string use the *Regular Expression*_ «`\n`».

> «`/// TRANSLATORS:`» _is 

| call method | description | example
| :--- | :--- | :---
| [`__()`](https://developer.wordpress.org/reference/functions/__/) | Echo the string within an argument of a function OR within an already existing `echo()`. | `<?php function {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`echo( __('String', 'Comment', Context') );`<br>`}; ?>`
| [`_e()`](https://developer.wordpress.org/reference/functions/_e/) | Shorthand for « `echo( __() )` » | `<?= _e('String', 'Comment', Context'); ?>`
| `printf()` | [PHP _Print Function_](https://www.php.net/manual/en/function.printf.php) to output (echo) a formatted string to the screen. Where its sibling, the [`sprintf()`](https://www.php.net/manual/en/function.sprintf.php) function returns the value. |
| `/// TRANSLATORS:` | Comments starting with with this nomenclature are used to give translators hints. | `/// TRANSLATORS: %s contains the user's name as specified in Preferences`<br>`printf(_("My name is %s.\n"), my_name)`;
| [`_n()`](https://developer.wordpress.org/reference/functions/_n/) | Same as `ngettext()` in a Wordpress function that translates and retrieves the singular or **plural form** based on the supplied count number (_usually 2_).  | `$cont = 2;`<br>`printf( _n( '%s person', '%s people', $count, 'Context' ), number_format_i18n( $count ));`
| [`_nx()`](https://developer.wordpress.org/reference/functions/_nx/) | Same type of Wordpress function as `_n()` but with with gettext context.  | `printf( _nx( '%s group', '%s groups', $people, 'group of people', 'Context' ), number_format_i18n( $people ) );`
| [`_n_noop()`](https://developer.wordpress.org/reference/functions/_n_noop/) | Registers plural strings **in POT file**, but does not translate them until declared within a `printf( translate_nooped_plural(…))`. |
| `%s` | _gettext_ function for dynamic text translation. to allow one parameter within a string
| `%1$s` &amp; `%2$s` | _gettext_ function to allow multiple parameters within a string. Requires to be echo within a `printf()` function. | `printf( __( 'Contains %1$s and %2$s' ), $var1, $var2 );`
| [`esc_url`](https://developer.wordpress.org/reference/functions/esc_url/), [`esc_html`](https://developer.wordpress.org/reference/functions/esc_html/) &amp; [`esc_html__`](https://developer.wordpress.org/reference/functions/esc_html__/) | Escaping HTML strings with dynamic attributes.
| [`esc_attr`](https://developer.wordpress.org/reference/functions/esc_attr/) &amp; [`esc_attr_e`](https://developer.wordpress.org/reference/functions/esc_attr_e/) | Without the `_e` (_echo_) suffix is for escaping simple HTML attributes. With `_e` it display translated text that has been escaped for safe use in an attribute.


&nbsp;

## Portable Object Template (_POT_) file

> _Both `po` and `mo` are generated simultaniously by [Poedit.net](https://poedit.net/) when editing a `.pot` file._

| nomenclature | name | definition |
| :---: |--- |---
| **.pot** | _Portable Object Template_ | The «t» stands for « _Template_ », it is the parent file. Regroup all your strings within this `.pot` and keep it up-to-date. DO NOT DELETE EXISTING ENTRIES, this will generate conflicts with the `.po/.mo` child files.
| **.po** | _Portable Object_ |  Human readable version of the translated keys from the `pot` parent file.
| **.mo** | _Machine Object_ |  Binary data version of the translated keys from the `pot` parent file.
| `#:` | Reference | This parameter is for (relative to root) path and line number (`example.php:19`) where to find the string. You can list multiple values by seperating them with a _white space_.
| `#.` | Comment for translators | Use with plural IDs so the editor app knows how to handle it.
| `msgctxt ""` | _Message Context_ | _OPTIONAL!_ Comments for the translators. Helps to explain where the string(s) is/are used.
| `msgid ""` | _Message ID_ | The original string (in en_US)
| `msgid_plural ""` | _Plural Message ID_ | _OPTIONAL!_ Plural variant of the ID string
| `msgstr ""` | _Message String_ | The translation. **ALWYS LEAVE the _message string_ value empty in `pot` files**

_underscore/languages/underscore.pot_
```
# Copyright (C) 2017 Automattic
msgid ""
msgstr ""
"Project-Id-Version: Any Plugin 1.0.0\n"
"Report-Msgid-Bugs-To: https://example.com/anyplugin\n"
"Last-Translator: Me <anyplugin@example.com>\n"
"POT-Creation-Date: 2016-12-23 16:00+0100\n"
"PO-Revision-Date: 2021-10-06 HO:MI+ZONE\n"
"X-Generator: Poedit 3.0\n"
"Language: en_US\n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"
"X-Generator: grunt-wp-i18n 0.5.4\n"

#: content.php:40
#. translators: 1: Comments count number, 2: Post title.
msgctxt "Comments title"
msgid "%1$s thought on %2$s"
msgid_plural "%1$s thoughts on %2$s"
msgstr[0] ""
msgstr[1] ""
```
_underscore/content.php_
```[php]
printf( // WPCS: XSS OK.
	/* translators: 1: Comments count number, 2: Post title. */
	esc_html( _nx( '%1$s thought on %2$s', '%1$s thoughts on %2$s', $anyplugin_comment_count, 'Comments title', 'anyplugin Comments' ) ),
	number_format_i18n( $anyplugin_comment_count ),
	'<q>' . get_the_title() . '</q>'
);
```

&nbsp;

## Debug slug translation

Back in October 10th 2011 Christopher Davis answered the StackExchange question «[_Theme localization of "slugs" (custom post types, taxonomies)_](https://wordpress.stackexchange.com/questions/30021/theme-localization-of-slugs-custom-post-types-taxonomies)». His detailed answer stayed since as _THE work around_ for translating the `'rewrite => array('slug')` parameter. He propose two options:

1. Use his «[_Custom-Post-Type Base_](https://gist.github.com/chrisguitarguy/1275867)» plugin to add a fields in the Dashboard menu **_Setting_ ➥ _Permalinks_** so the site editor can define his own slug value,
1. Using a function to rewrite the `slug` values [based on a predefined set of WPLANG values](https://gist.github.com/martindubenet/e23a58289c9e412e96d3288129c03ea9).


&nbsp;

## Tools

* https://wp-cli.org/

### Force the language

It is possible to over-rule the **language set** that a dashboard user has define in the database by declaring the « language and country » in its [i18n](https://en.wikipedia.org/wiki/Internationalization_and_localization) format.

```php
// Force language and country code for this site.
define ('WPLANG', 'fr_CA');
```

Useful PHP lines to get the first two letters from the `WPLANG` parameter in your theme plage.

```php
$page_lang	= substr( get_bloginfo ( 'language' ), 0, 2 );
if ($page_lang === 'fr') {
	$page_lang_fr = true;
} else {
	$page_lang_fr = false;
}
…
if ( $page_lang_fr === true ) {
    …
}
```

### App

Save yourself nightmares and install the **free [Poedit.net](https://poedit.net/)** standalone app.
