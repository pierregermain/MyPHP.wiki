Source: https://www.youtube.com/playlist?list=PL442FA2C127377F07

# 1 - Introducción a PHP

 - Recursive acronym for *PHP: Hypertext Preprocessor*
 - Compilado por parte del servidor: El usuario no puede ver el código
 - www.php.net/manual/en tiene un buen buscador de funciones, etc.
 - Intérprete: *Zend Engine* escrito en C, Software Libre

# 2 - Instalando Apache PHP (con Docker)

Al contrario de lo normal (es instalar LAMP), voy a seguir este tutorial usando docker.

https://hub.docker.com/_/php/

Creamos carpeta `~/webapps/bostonphp`
Creamos el fichero `DockerFile`

```
FROM php:5.6-apache
COPY config/php.ini /usr/local/etc/php/
COPY `~/webapps/bostonphp /var/www/html/
```

Desde la misma carpeta ejecutamos
```
docker build -t my-php-app .
docker run -it --rm --name bostonphp bostonphpapp
```

Sin Docker file
```
$ docker run -d -p 80:80 --name my-apache-php-app -v "$PWD":/var/www/html php:5.6-apache
```

Si no va
https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-and-phpmyadmin-with-docker-compose-on-ubuntu-14-04
http://www.newmediacampaigns.com/blog/docker-for-php-developers