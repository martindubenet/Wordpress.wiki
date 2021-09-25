> WAMP: « **W**_indows_ **A**_pache_ **M**_ySQL_ **P**_HP_ ». Also available as [**MAMP** for macOS](https://github.com/martindubenet/Wordpress/wiki/Setup-—-solution-MAMP-for-local-Wordpress-development)
>
> Bash terminal command line to go to my local Wamp environment: `cd c: && cd /c/wamp64/www/`
----



# Setting-up WAMPserver

> _Always useful to have these PHP var_ `$localhost_ip = "127.0.0.1";` VS `$this_server_ip = $_SERVER['REMOTE_ADDR'];` _when setting up a web dev environment._

## Install WAMPserver

1. Download `wampserverX.X.X_x64.exe`

> _**NOTE 1:** First, I was expecting to download WAMPSERVER from "http://www.wampserver.com/en/" but it was just NOT that easy since, as off december 19th 2019, the english version of the site was redirecting me to a php addon instead of the real (full) installer "wampserver3.2.0_x64.exe". By the time I discovered that the French version of "http://www.wampserver.com/" offer the good link I had lost a few hours of work._

2. Launch it and make sure to check **`✅ MySQL` in the installer window** since it is no more installed by default.
3. After getting it installed, Start it. You should get a green icon if everything is OK.

4. Define your [timezone](https://www.php.net/manual/en/timezones.php) in WAMP Menu ➥ PHP ➥ php.ini ➥ **date.timezone ="~UTC~"** : `date.timezone ="America/New_York"`

5. GO to http://localhost/phpmyadmin/.

> _**NOTE 2: No password!** When starting phpMyAdmin, you will be asked for a user name and password. After installing Wampserver 3, the default username is "root" (without quotes) and there is no password, which means that you must leave the form Password box empty._

### Create my local **MySQL** database

6. In the browser:
   * Go to **http://localhost/**
   * From the WAMP Dashboard, click on [**phpmyadmin**](http://localhost/phpmyadmin/)

| Login window | Value |
| --- | --- |
| **Username** | `root` |
| **Password** | _leave empty_ |
| **Server Choice** | Select `MySQL` instead of ~`MariaDB`~ |

<p>&nbsp;</p>

# Create your local database

7. [Setup **MySQL** for local Wordpress development](https://github.com/martindubenet/Wordpress/wiki/Setup-MySQL-for-local-Wordpress-development)