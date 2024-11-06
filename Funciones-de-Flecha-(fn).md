# Funciones Flecha (fn)

"fn" es una palabra clave en PHP introducida en PHP 7.4 para representar lo que se conoce como la función de flecha, una versión más corta de la función anónima en PHP. Pequeño tutorial:

## Creación de funciones de flecha

La sintaxis de las funciones de flecha se ve así:

```php
$variableDeFuncion = fn(Variables_de_Entrada) => Expresion_de_Salida;
```

Tomemos un ejemplo sencillo donde una función añade dos números (usaré "echo" al final para que veas los resultados directamente):

```php
$add = fn($a, $b) => $a + $b;
echo $add(1, 2); // Salida: 3
```

En este caso, `$a` y `$b` son los dos números que queremos sumar, y nuestra expresión de salida es `$a + $b`, que representa la suma de nuestros números de entrada.

**¿Por qué usar las funciones de flecha?**

Las funciones de flecha **capturan las variables del entorno circundante** automáticamente:

```php
$x = 1;
$addX = fn($b) => $x + $b;
echo $addX(2); // Salida: 3
```

En este caso, el valor de `$x` es capturado automáticamente del entorno circundante cuando la función de flecha se crea. Esto es algo que no haría una función anónima normal sin decirle explícitamente qué hacer, lo que lo hace muy útil en muchos casos y reduce la cantidad de código que necesitamos escribir.

**La Versatilidad de las funciones de flecha**

Las funciones de flecha se utilizan a menudo como funciones de "callback" en otros métodos, para operaciones como ordenar o filtrar los datos. Aquí está un ejemplo simple:

```php
$numbers = [1, 2, 3, 4, 5];
$squares = array_map(fn($n) => $n ** 2, $numbers);
print_r($squares); // Salida: Array(1, 4, 9, 16, 25)
```

En este caso, hemos usado array_map para aplicar la función de flecha a cada elemento de nuestro array. Esto nos devuelve un nuevo array donde cada número ha sido reemplazado por su cuadrado.
 
Código equivalente:
```php
<?php
function square($n)
{
  return ($n ** 2);
}

$a = [1, 2, 3, 4, 5];
$b = array_map('square', $a);
print_r($b);
?>

// Salida:
Array
(
    [0] => 1
    [1] => 4
    [2] => 9
    [3] => 16
    [4] => 25
)
```

Código equivalente con funciones anónimas:
```php
$numbers = [1, 2, 3, 4, 5];
$squares = array_map(function($n) {
    return $n ** 2;
}, $numbers);
print_r($squares); // Salida: Array ( [0] => 1 [1] => 4 [2] => 9 [3] => 16 [4] => 25 )
```

