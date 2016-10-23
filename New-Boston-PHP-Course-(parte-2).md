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

