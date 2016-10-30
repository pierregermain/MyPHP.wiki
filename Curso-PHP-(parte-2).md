# 21 Funciones

Ejemplo de Hola Mundo

```
<?php


function nombre_funcion () {
  echo 'hola mundo';
}

nombre_funcion();

?>
```

# 22 Funciones con Argumentos

```
<?php


function nombre_funcion ($t1,$t2) {
  echo $t1.' '.$t2;
}

$e1 = 'hola';
$e2 = 'mundo';

nombre_funcion($e1,$e2);

?>
```

#23 Funciones con retorno


```

<?php

// Ejemplo 1

function nombre_funcion () {
  return 'hola mundo<br>';
}

echo nombre_funcion();

// Ejemplo 2

function add($a,$b){
  return $a+$b;
}

function div($a,$b){
  return $a/$b;
}

$x = 2;
$y = 4;

// ($x + $y)/ $x
echo div(add($x,$y),$x);
?>


```

#24 Variables Globales y Funciones

```
<?php

echo $user_ip = $_SERVER['REMOTE_ADDR'];

function tu_ip(){
  // esto no va a devolver la ip ya que la variable no esta definida localmente en la función
  echo '<br>Ejemplo 1,Tu IP es'.$user_ip;
}

function tu_ip_global(){

  $user_ip = 'super-null';

  // le decimos a la función que acceda a la variable definida antes
  // es lo que se llama definir la variable de manera global
  // significa que van a acceder a la versión global de la variable, no la interna
  // el valor anterior es machacado por el valor global.
  global $user_ip;

  echo '<br>Ejemplo 2,Tu IP es'.$user_ip;
}

tu_ip();
tu_ip_global();

?>
```

# 25 Funciones Strings

## 25-1 Contar Palabras

```
<?php

echo $string = 'Esto es ! ejemplo de String. .';
echo '<br>';

// Contar palabras
echo str_word_count($string);
echo '<br>';
// Esto también cuanta palabras
echo str_word_count($string,0);
echo '<br>';

// Contar palabras incluyendo carácteres especiales
echo 'Contar con carácteres especiales ';
echo str_word_count($string,0,'.!');
echo '<br>';

// Producir un array cada elemento con 1 palabras
print_r (str_word_count($string,1));
echo '<br>';

// Producir un array, cada índice nos indica la posición de la palabra
print_r (str_word_count($string,2));
echo '<br>';

// Producir un array, cada índice nos indica la posición de la palabra
// Incluir además carácteres especiales
print_r (str_word_count($string,2,'.!'));
echo '<br>';

?>

``` 

## 25-2 Generador de contraseñas

```
<?php

echo $string = 'Esto es un ejemplo de String!';
echo '<br>';

// Mezclar los carácteres del string
// Cada vez que recargas la página te genera una nueva mezcla
echo str_shuffle($string);
echo '<br>';

// Generador de contraseñas
$pwd = '1234567890qwertyuiopasdfghjklzxcvbnm!@$%&*';
$pwd = str_shuffle($pwd);
echo $pwd.'<br>';

// Cortar un string desde la posición cero, de longitud 12
$pwd = substr($pwd,0,12);
echo $pwd;
echo '<br>';

// Obtener la longitud de un string
echo strlen($pwd);
echo '<br>';

// Cortar un string por la mitad desde la posición cero
$pwd = substr($pwd,0,strlen($pwd)/2);
echo $pwd;
echo '<br>';


?>
```

## 25-3 Ver similitud de Strings

```
<?php

// Vamos a ver ejemplos para ver similitud entre Strings.

// Ejemplo 1
echo $s1 = 'Hola, me llamo Pierre y estoy repasando la teoría de PHP.';
echo '<br>';
echo $s2 = 'Hey, soy Ely y estoy durmiendo ahora mismo en la cama que tengo mucho sueño';
echo '<br>';

similar_text($s1,$s2,$resultado);

echo $resultado.'<br><br>';

// Ejemplo 2

echo $s1 = 'Hola, me llamo Pierre y estoy repasando la teoría de PHP.';
echo '<br>';
echo $s2 = 'Hola, me llamo Pierre Willfried y estoy estudiando la PHP.';
echo '<br>';

similar_text($s1,$s2,$resultado);

echo $resultado.'<br><br>';

// Ejemplo 3

echo $s1 = 'Hola';
echo '<br>';
echo $s2 = 'Hola, me llamo Pierre Willfried y estoy estudiando la PHP.';
echo '<br>';

similar_text($s1,$s2,$resultado);

echo $resultado.'<br><br>';

// Ejemplo 4

echo $s1 = 'Hola, me llamo Pierre y estoy repasando la teoría de PHP.';
echo '<br>';
echo $s2 = 'Hola, me llamo Pierre W y estoy repasando la teoría PHP.';
echo '<br>';

similar_text($s1,$s2,$resultado);

echo $resultado.'<br><br>';
?>
```

## 25-4 trim

```
// Vamos a ver ejemplos para ver similitud entre Strings.

// Ejemplo 1
// Recortar espacios en blanco al princpio y al fin del String

echo $string = " Esto es un ejemplo de String. ";
echo '<br>';

echo $longitud = strlen($string);
echo '<br>';
echo '<br>';

echo $string = trim($string);
echo '<br>';

echo $longitud = strlen($string);
echo '<br>';
echo '<br>';

// Ejemplo 2
// Quitar carácteres desde el princpio y fin

echo $string = " XXX tiene un carácter en blanco al principio  pero no al final XXX";
echo '<br>';

// Esto no quita el 'Esto' ya que hay un carácter en blanco al principio
echo $string = trim($string,'XXX');
echo '<br>';
echo '<br>';

// Ejemplo 3
// Quitar carácteres desde el princpio y fin

echo $string = "XXX no tiene carácter blanco ni al principio ni al fin XXX";
echo '<br>';

// Esto no quita el 'Esto' ya que hay un carácter en blanco al principio
echo $string = trim($string,'XXX');
echo '<br>';
echo '<br>';

```


#25 - 5 Más Funciones de String

## rtrim y ltrim

Vimos antes que *trim* nos sirve para recortar un string por los lados derechos e izquierdos. Si sólo queremos recortar un string por uno de los lados vamos a usar *rtrim* y *ltrim*

Ejemplo

```
<?php

// Recorte con rtrim
// Recortar espacios en blanco a la derecha

echo $string = " Esto es un ejemplo de String.      ";
echo '<br>';

echo $longitud = strlen($string);
echo '<br>';
echo '<br>';

echo $string = rtrim($string);
echo '<br>';

echo $longitud = strlen($string);
echo '<br>';
echo '<br>';

// Recorte con ltrim
// Recortar espacios en blanco a la derecha

echo $string = " Esto es un ejemplo de String. ";
echo '<br>';

echo $longitud = strlen($string);
echo '<br>';
echo '<br>';

echo $string = ltrim($string);
echo '<br>';

echo $longitud = strlen($string);
echo '<br>';
echo '<br>';
?>
```

#25 - 6 Más Funciones de String

## addslashes y stripslashes

```
<?php

// Usuario de conexión
echo $user = "pierre";
echo '<br>';
// Inyección de SQL en el formulario
echo $password = " ' OR '2' = '2 ";
echo '<br>';

// A) Ejemplo de construcción de una query sin tener cuidado de inyección de código
echo $query = "SELECT * FROM user where user = '$user' AND pass = '$password'";
echo '<br>';
echo '<br>';

// Para evitar este tipo de inyecciones
// Uso de addslashes

$password = addslashes($password);
echo $password;
echo '<br>';

// B) Ejemplo de construcción de una query con addslashes
// lo que hace es añadir barras invertidas a los símbolos especiales
echo $query = "SELECT * FROM user where user = '$user' AND pass = '$password'";
echo '<br>';
echo '<br>';

// C) Deshacer addslashes con stripslashes

$password = stripslashes($password);
echo $password;
echo '<br>';
echo '<br>';

// D) Uso de htmlentities para que no te guarde
// html puro

$string = "<strong> Hello</strong>";
echo $string;
echo '<br>';
echo htmlentities($string);

?>
```









