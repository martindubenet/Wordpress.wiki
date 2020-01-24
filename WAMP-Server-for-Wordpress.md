Bash terminal command line to go to my local Wamp environment:

    cd c: && cd /c/wamp64/www/

# Setting-up WAMPserver

## Install WAMPserver

1. Download `wampserverX.X.X_x64.exe`

> _**NOTE 1:** First, I was expecting to download WAMPSERVER from "http://www.wampserver.com/en/" but it was just NOT that easy since, as off december 19th 2019, the english version of the site was redirecting me to a php addon instead of the real (full) installer "wampserver3.2.0_x64.exe". By the time I discovered that the French version of "http://www.wampserver.com/" offer the good link I had lost a few hours of work._

2. Launch it and make sure to check **`✅ MySQL` in the installer window** since it is no more installed by default.
3. After getting it installed, Start it. You should get a green icon if everything is OK.

4. GO to http://localhost/phpmyadmin/.

> _**NOTE 2: No password!** When starting phpMyAdmin, you will be asked for a user name and password. After installing Wampserver 3, the default username is "root" (without quotes) and there is no password, which means that you must leave the form Password box empty._

5. In the login form: _USERNAME_: `root` ; Leave the _PASSWORD_ empty ; _SERVICE CHOICE_: **MySQL** option.
6. Following this video tutorial on [How to create database in phpMyAdmin WAMP SERVER](https://youtu.be/C-50GV2uUu0)

## Launch Worspress for the first time

7. Before launching it, copy/paste `/wp-config-sample.php` from the root directery of Wordpress.
8. Rename that copied file to `/wp-config.php`.
9. Open `/wp-config.php` to edit the following MySQL settings:

```
// ** MySQL settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define( 'DB_NAME', 'database_name_here' );

/** MySQL database username */
define( 'DB_USER', 'username_here' );

/** MySQL database password */
define( 'DB_PASSWORD', 'password_here' );

/** MySQL hostname */
define( 'DB_HOST', 'localhost' );
```
10. Fill in your database infos.

> Since WAMPserver now install **MariaDB** by default, if you use the traditional MySQL database set-up, you need to add the _**Port defined for MySQL**_ value that is defined on the `localhost` page. So far mine is `3308` but that can change.

```
/** MySQL hostname */
define( 'DB_HOST', 'localhost:3308' );
```

11. http://localhost/scintendance.com/admin/install.php
12. The `install.php` will ask to choose the default language for the admin view.
13. Fillin the basic informations for your Wordpress site: `Site Title`, `Use name`, `Password`, `Your Email` and, if your are developping a new site live on a server, make sure to check the option `Search Engine Visibility ✅` so the `<meta name="robots">` content value will display **noindex,nofollow** until you uncheck it from the Dashboard.
14. Click _Install Wordpress_ and **you're done!**