> MAMP: « **M**_acOS_ **A**_pache_ **M**_ySQL_ **P**_HP_ ». Also available as [**WAMP** for Windows](https://github.com/martindubenet/Wordpress/wiki/Setup-—-solution-WAMP-for-local-Wordpress-development)
>
> Bash terminal command line to go to my local Wamp environment: `cd /Volumes/usbT7r/Projects/www/`
----

> _Old documentation from **Codex** on « [How to install Wordpress with MAMP](https://codex.wordpress.org/Installing_WordPress_Locally_on_Your_Mac_With_MAMP#Step_3:_Starting_MAMP_Servers_.26_Creating_The_Database) » is available but it may be depricated (!?)._

<p>&nbsp;</p>

| First make sure that **Homebrew** is [installed](https://gist.github.com/lvoogdt/538d93ae35297b35e8b56db95b49469c#installing-homebrew) |
| :---: |

<p>&nbsp;</p>

1. Download and install latest version from https://www.mamp.info/en/downloads/ (it will include _MAMP PRO_ for free trial but it is not required).
1. Launch MAMP (free version is the gray elephant icon).
1. From the MAMP window click on `Preferences`
   * PHP-cache: **Off**.
1. Then click on `Preferences ➥ Ports` to access your **Apache**, **MySQL** and **Nginx** port numbers.
   * Apache default port: `8888`
   * MySQL default port: `8889`
1. Define your timezone in `Finder ➥ Applications ➥ MAMP ➥ bin ➥ php ➥ php*.*.* ➥ conf ➥ php.ini`:
   * ~`date.timezone ="UTC"`~
   * `date.timezone ="America/New_York"`.
1. Back to MAMP window, click on `Start/Stop` (in the upper right corner).
1. In the browser:
   * http://localhost:8888/
   * http://localhost:8888/phpmyadmin/

## Customise MAMP's index

* File location: `Applications/MAMP/bin/mamp/index.php`
* Add a link to **phpmyadmin** : `<p class="py-5" style="text-align: center;"><a class="btn btn-info px-5 py-3" style="text-align:center;" href="http://localhost:8888/phpmyadmin" target="phpmyadmin">phpmyadmin</a></p>`

<p>&nbsp;</p>

# Create your local database

7. [Setup **MySQL** for local Wordpress development](https://github.com/martindubenet/Wordpress/wiki/Setup-MySQL-for-local-Wordpress-development)