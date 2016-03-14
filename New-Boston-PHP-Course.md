Source: https://www.youtube.com/playlist?list=PL442FA2C127377F07

# 1 - Introducción a PHP

 - Recursive acronym for *PHP: Hypertext Preprocessor*
 - Compilado por parte del servidor: El usuario no puede ver el código
 - www.php.net/manual/en tiene un buen buscador de funciones, etc.
 - Intérprete: *Zend Engine* escrito en C, Software Libre

# 2 - Instalando XAMPP (con Docker)

Al contrario de lo normal, voy a seguir este tutorial usando docker.

https://hub.docker.com/_/php/

Creamos carpeta `~/webapps/bostonphp`
Creamos el fichero `DockerFile`

```
FROM php:5.6-apache
COPY `~/webapps/bostonphp /var/www/html/
```

Desde la misma carpeta ejecutamos
```
docker build -t my-php-app .
docker run -it --rm --name bostonphp bostonphpapp
```

