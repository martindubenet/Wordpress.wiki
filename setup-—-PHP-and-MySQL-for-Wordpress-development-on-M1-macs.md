&#91;&nbsp; [Home](/martindubenet/Wordpress/wiki) &nbsp;&#93;&#91;&nbsp; [Plugins](/martindubenet/Wordpress/wiki/Plugins) &nbsp;&#93;&#91;&nbsp; [Functions](/martindubenet/Wordpress/wiki/Functions) &nbsp;&#93;&#91;&nbsp; [MySQL setup](/martindubenet/Wordpress/wiki/Setup-MySQL-for-local-Wordpress-development) &nbsp;&#93;


&nbsp;

## First read

Read this post about [_Setting up a WordPress development environment on an **M1 Mac**_](https://jrizmal.medium.com/setting-up-a-wordpress-development-environment-on-an-m1-mac-b0f4728982ae) by [Jaka Rizmal](https://jrizmal.medium.com/).

The following instructions are related to that post.


&nbsp;

## Install 

1. Homebrew : `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
1. PHP : `brew install php`
1. MySQL :
   1. `brew install mysql`
   1. `brew services start mysql`
1. Composer : (optional) _Read the article for instructions_


&nbsp;

## Run PHP server

Open a dedicated **Terminal** windows (or tab) and copy/paste the follwing command to Start the server.
```
php -S localhost:8000
```

&nbsp;

&nbsp;