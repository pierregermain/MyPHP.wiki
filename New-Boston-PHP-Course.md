Source: https://www.youtube.com/playlist?list=PL442FA2C127377F07

# 1 - Introducción a PHP

 - Recursive acronym for *PHP: Hypertext Preprocessor*
 - Compilado por parte del servidor: El usuario no puede ver el código
 - www.php.net/manual/en tiene un buen buscador de funciones, etc.
 - Intérprete: *Zend Engine* escrito en C, Software Libre

# 2 - Instalando Apache PHP (con Docker)

Al contrario de lo normal (es instalar LAMP), voy a seguir este tutorial usando docker.

[hub.docker.com/_/php/](https://hub.docker.com/_/php/)

 - Creamos carpeta `~/webapps/bostonphp`
 - Creamos el fichero `Dockerfile` (*case-sensitive*)
 - Creamos carpeta `src` que guarda nuestro código php.
 - Creamos fichero `index.php` dentro de la carpeta `src`.

```
[bostonphp] cat Dockerfile 
FROM php:5.6-apache
COPY src /var/www/html/
```

```
[src] cat index.php 
<?php
echo '<strong>hola mundo</strong>';
?>
```

Ficheros que tenemos hasta ahora:
```
[bostonphp] 
├── Dockerfile
└── src
    └── index.php
```

Desde la misma carpeta ejecutamos
```
docker build -t boston-php-app .
docker run -it --rm --name bostonphp boston-php-app
```

Con nuestro navegador nos vamos a la IP del contenedor, y voila, debe salir el mensaje **Hola Mundo**
