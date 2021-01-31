# Create your local database

In the browser:
   * MAMP: http://localhost:8888/phpmyadmin/
   * WAMP: http://localhost:3308/phpmyadmin/

### Fill in your database infos

7. Before launching it, copy/paste `/wp-config-sample.php` from the root directery of Wordpress.
8. Rename that copied file to `/wp-config.php`.
9. Open `/wp-config.php` to edit the following MySQL settings:

> _Since WAMPserver now install **MariaDB** by default, if you use the traditional MySQL database set-up, you need to add the **Port defined for MySQL** value that is defined on the `localhost` page. So far mine is `3308` but that can change._

```
// ** MySQL settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define( 'DB_NAME', 'database_name_here' );

/** MySQL database username */
define( 'DB_USER', 'root' );

/** MySQL database password */
define( 'DB_PASSWORD', '' );

/** MySQL hostname */
define( 'DB_HOST', 'localhost:3308' );
```

## Launch Worspress for the first time

10. **http:&#47;&#47;localhost/**MY_WP_SITE**/admin/install.php**
11. The `install.php` will ask to choose the default language for the admin view.
12. Fillin the basic informations for your Wordpress site: `Site Title`, `Use name`, `Password`, `Your Email` and, if your are developping a new site live on a server, make sure to check the option `Search Engine Visibility ✅` so the `<meta name="robots">` content value will display **noindex,nofollow** until you uncheck it from the Dashboard.
13. Click _Install Wordpress_ and **you're done!**