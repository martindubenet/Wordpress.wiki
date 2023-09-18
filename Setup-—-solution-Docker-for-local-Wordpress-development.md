> _Since Docker is used in the company that I'm working for and that is recommanded in the 6th of « [7 Best Local WordPress Development Environments in 2023](https://jetpack.com/blog/local-wordpress-development-environment/) » by Automatic on JetPack.com, I decided to give it a try._
> _I found this tutorial about « [How to Deploy WordPress Image as a Docker Container](https://www.hostinger.com/tutorials/run-docker-wordpress#h-how-to-install-docker-on-macos) » that seems straightforward._

# Docker
Free version for personnal usage

1. Download https://www.docker.com/products/personal/
1. Install it, then run this line in Terminal to validate it has been installed.
    > ```docker compose version```
1. In Docker app, go to «**_Images_**» and pull (_download_) these required images:
   1. [wordpress](https://hub.docker.com/_/wordpress)
   1. [mysql](https://hub.docker.com/_/mysql)
   1. [phpmyadmin](https://hub.docker.com/_/phpmyadmin)