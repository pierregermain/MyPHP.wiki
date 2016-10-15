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
 - Si nos vamos a http://172.17.0.2/mi-primer-fichero.php no muestra nada.

 - Hola Mundo:

```
<?php
echo " Hola Mundo
?>
```
# 00 Función phpinfo

Usando este fichero podemos ver toda la información relacionada con nuestra instancia de PHP.

```
<?php
  phpinfo();
?>
```
Recuerda no tener este fichero en producción

## El Fichero php.ini

 - Primero hay que saber cómo encontrar dicho fichero. En dicho fichero viene toda la configuración de nuestra instancia de PHP.
    - Desde la terminal y con la función phpinfo().
 - Muchas veces hay errores que se pueden quitar modificando dicho fichero.
 - Hay que reiniciar Apache para que se tomen los nuevos valores introducidos.

## Identación
 - En Drupal usamos dos espacios.
 - Configurar bien tu editor para que los haga automáticamente.

# 01 Echo

 - Salida al Navegador
 - Usamos " para poder meter variables dentro del Echo.
 - Usamos ' para no usar variables dentro del echo sino concatenando con el punto (.).
 - No deberíamos usar html dentro del echo, se puede hacer, pero hay mejores maneras.

```
<?php
echo '<strong>hola mundo</strong>';
?>
```

# 02 Print
 - Manera tradicional
 - Más lento que Echo
 - Deberíamos usar Echo en vez de Echo
 - Print debe usar parentesis al funcionar cómo una función.


```
<?php
print ('<strong>hola mundo</strong>');
?>
```

# 03 HTML con PHP

 - Usar comillas simples para el echo, y usar comillas sobles

```
// Usar comillas simples es más rápido para el intérprete
echo '<input type="text" name="name">';
```

# 04 Integrar PHP en HTML

 - Ejemplo de meter una variable PHP en HTML.
 - Hacemos todo desde una línea para que sea más limpio el código.

```
<?php
$text = 'Hola Mundo';
?>

<input type="text" value="<?php echo $text; ?>">
```

# 05 Comentarios

```
<?php

/* Comentario de
varias líneas /*

// Comentario de una línea
$text = 'Hola Mundo';
echo $text;

?>
```

# 06 Reportar Errores

 - Para ver si esta activado irse al fichero `php.ini` y buscar `error_reporting`
 - Los tipos de errores empiezan con `E_`, por ejemplo `E_ALL`
 - Muchas veces tendremos `error_reporting = 0`, en tal caso no se mostrarán los errores.

 - Ejemplo: No usar un punto y coma

```
<?php

// Línea a la que le falta un punto y coma
$text = 'Hola Mundo'
echo $text;

?>

```

 - Dicho Fichero al ejecutarlo si no tenemos error_reporting activado nos mandará un WSOD (White Screen of Death)
 - Dicho Fichero al ejecutarlo si tenemos error_reporting activado nos devolverá:


*Parse error: syntax error, unexpected 'echo' (T_ECHO) in /var/www/html/06-errores.php on line 5*



























