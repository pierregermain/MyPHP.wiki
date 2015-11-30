Welcome to the MyPHP wiki!


# Creación de Clases e instanciar Objetos

```
<?php
class miClase
{
  public function __construct()
  {
    echo "Hola";
  }
}
$miObjeto = new miClase();
?>
```
  - *__construct* se ejecuta automáticamente

# Operadores

```

<?php
class miClase
{
  public function __construct()
  {
    echo "Hola Mundo\n";

    // Variables
    $nombre = "juan";// String
    $edad = "13"; // Entero
    $meses = "15.5"; // Decimales
    
    echo "nombre:".$nombre."\n";
    
    // Array v1
    $arreglo[0] = $nombre;
    $arreglo[1] = $edad;
    $arreglo[2] = $meses;
    
    echo "edad:".$arreglo[1]."\n";
    
    // Array v2
    $monedas = array
      (0=> 'peso', 
       1=> 'dolar', 
       2=> 'euro'); 
    echo "peso:".$monedas[0]."\n";

    // Operadores
    $a = 6;
    $b = 4;
    $c = $a + $b; // suma
    $d = $a - $b; // resta
    $e = $a * $b; // multiplicacion
    $f = $a % $b; // resto
    echo "f:".$f."\n";

    // Comparación de valores
    if ($a >  $b) {echo "mayor\n";}
    if ($a >= $b) {echo "mayor o igual\n";}
    if ($b <  $a) {echo "menor\n";}
    if ($a <= $a) {echo "menor o igual\n";}
    if ($a == $a) {echo "igual\n";}

    // Comparación de tipo de dato
    $aa = 3;
    $bb = '3';
    if ($aa === $bb) {
      echo "si es el mismo tipo de dato"."\n";
    }
    else {
      echo "no es el mismo tipo de dato"."\n";
    }

    // OPERADORES LÓGICOS
    // Meter los operadores logicos
    // en parentesis porque el "="
    // tiene preferencia sobre ellos

    // And 
    $a = true;
    $b = false;
    $cc = ($a and $b);
    $cc = ($a & $b);
    if ($cc == true){
      echo "cc: true\n";
    }
    else {
      echo "cc: false\n";
   }

    // Or 
    $dd = ($a or $b);
    $dd = ($a || $b);
    if ($dd == true){
      echo "dd: true\n";
    }
    else {
      echo "dd: false\n";
   }
    echo "dd:".$c."\n";


    // Incremento y decremento
    $a++;
    $a--;
     
  }
}
$miObjeto = new miClase();
?>
```