# 21 Funciones (t30)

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

# 24 Variables Globales y Funciones (t33)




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

## 25-2 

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
