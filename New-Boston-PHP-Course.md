Source: https://www.youtube.com/playlist?list=PL442FA2C127377F07

# 1 - Introducción a PHP

 - Recursive acronym for *PHP: Hypertext Preprocessor*
 - Compilado por parte del servidor: El usuario no puede ver el código
 - www.php.net/manual/en tiene un buen buscador de funciones, etc.
 - Intérprete: *Zend Engine* escrito en C, Software Libre

# 2 - Instalando Apache PHP (con Docker)

Al contrario de lo normal (es instalar LAMP), voy a seguir este tutorial usando docker.

[hub.docker.com/_/php/](https://hub.docker.com/_/php/)

Creamos el siguiente sistema de directorios/ficheros

```
[bostonphp] 
├── Dockerfile
└── src
    └── index.php
```

```
#Dockerfile
FROM php:5.6-apache
COPY src /var/www/html/
```

```
#index.php 
<?php
echo '<strong>hola mundo</strong>';
?>
```

Desde la misma carpeta ejecutamos
```
docker build -t boston-php-app .
docker run -it --rm --name bostonphp boston-php-app
```

 
 La opción *-it* significa que es interactivo (creo que no hace falta), pero la opción *-rm* significa que al final se va a destruir la instancia  del contenedor, y esa opción si es muy recomendle usarla para que podam os volver a levantar instancias de forma fácil sin destruir la instancia  anterior.


Con nuestro navegador nos vamos a la IP del contenedor, y voila, debe salir el mensaje **Hola Mundo**

Ahora que ya esta funcionando podemos usar el siguiente comando *run* para que al realizar cambios en nuestro local se vea también en nuestro contenedor

```
 docker run -it --rm -v ~/webapps/bostonphp/src:/var/www/html/:rw --name bostonphp boston-php-app
 ```

# Creando tu primer fichero PHP

 - Dependiendo de cómo instalas apache tu directorio donde guardas los ficheros php estará en una ruta o en otra. En nuestro caso el directorio webapps es */var/www/html*. A partir de ahora voy a llamar a esa ruta nuestro webapps.
 - Muchas veces a dicho directorio también se le da el nombre de *htdocs*. En nuestro caso hemos configurado docker para que use el directorio */var/www/html*.
 - Vamos a crear un fichero nuevo llamada *mi-primer-fichero.php* en nuestro directorio de webapps. Recordemos que dicho fichero estará en *bostonphp/src* que se corresponde con */var/www/html* en nuestro docker
 - Dicho fichero por ahora estará vacío.

