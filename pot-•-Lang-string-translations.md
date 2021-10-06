## en_US first!

When dealign with translations (in WordPress) it is mandatory to compose your strings of text in **_US English_ (`en_US`)**, not in any other (Canadian) English variant. Since Wordpress, like most of the webapps today, is coded by/for Americans. And both our primary tools and the vanilla Wordpress.org applications are set as `en_US` by default.

This means that if you composed your strings of text in _French_, _Spanish_ or whatever other language this means that you FIRST need to translate your sources files right away, **BEFORE starting** your `pot` template otherwise you will hit a wall later on. 

## Tools

### App

Save yourself nightmares and install the **free [Poedit.net](https://poedit.net/)** standalone app.

### Files

```
./yourPlugin/languages/fr_CA.mo
./yourPlugin/languages/fr_CA.po
./yourPlugin/languages/fr_FR.mo
./yourPlugin/languages/fr_FR.po
./yourPlugin/languages/yourPlugin.pot
```

## How

> _Both `po` and `mo` are generated simultaniously by Poedit._

| nomenclature | name | definition |
| :---: |--- |---
| **.pot** | _Portable Object Template_ | The «t» stands for « _Template_ », it is the parent file. Regroup all your strings within this `.pot` and keep it up-to-date. DO NOT DELETE EXISTING ENTRIES, this will generate conflicts with the `.po/.mo` child files.
| **.po** | _Portable Object_ |  Human readable version of the translated keys from the `pot` parent file.
| **.mo** | _Machine Object_ |  Binary data version of the translated keys from the `pot` parent file.
| `#:` | Reference | This parameter is for (relative to root) path and line number (`example.php:19`) where to find the string. You can list multiple values by seperating them with a _white space_.
| `#.` | Comment for translators | Use with plural IDs so the editor app knows how to handle it.
| `msgctxt ""` | _Message Context_ | _OPTIONAL!_ Comments for the translators. Helps to explain where the string(s) is/are used.
| `msgid ""` | _Message ID_ | The original string (in en_US)
| `msgid_plural ""` | Plural variant of the ID
| `msgstr ""` | _Message String_ | The translation. **ALWYS LEAVE the _message string_ value empty in `pot` files**

1. Regroup all your strings within a `.pot` named according to your Theme/Plugin directory,
1. In your Theme/Plugin declaration, the comments at the biginning of the main file (`./yourPlugin/yourPlugin.php`), add the `Domain Path` parameter : `Domain Path: /languages`.

example.pot
```
#: comments.php:40
#. translators: 1: Comments count number, 2: Post title.
msgctxt "Comments title"
msgid "%1$s thought on %2$s"
msgid_plural "%1$s thoughts on %2$s"
msgstr[0] ""
msgstr[1] ""
```


## References
* https://www.smashingmagazine.com/2018/01/internationalize-your-wordpress-website/