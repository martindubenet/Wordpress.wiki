> Reference: [_Setting up a WordPress development environment on an M1 Mac_](https://jrizmal.medium.com/setting-up-a-wordpress-development-environment-on-an-m1-mac-b0f4728982ae) by [Jaka Rizmal](https://jrizmal.medium.com/).


## Install 

1. Homebrew : `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
1. PHP : `brew install php`
1. MySQL :
   1. `brew install mysql`
   1. `brew services start mysql`
1. Composer : (optional) _Read the article for instructions_

<p>&nbsp;</p>

----

## Run PHP server

Open a dedicated **Terminal** windows (or tab) and copy/paste the follwing command to Start the server.
```
php -S localhost:8000
```
<p>&nbsp;</p>
<p>&nbsp;</p>