# El patrón Factory Method

Añade un método a una clase que según sus parámetros permite instanciar a subclases.

## Ejemplo

 - Vehicle
   - $brand
   - $type
     - Car
     - Motorbike

```(php)
class Vehicle {

  public $brand;

  public static function create($type, $brand) {
    $vehicle = ucwords($type);
    if (class_exists($vehicle)) {
      return new $vehicle($brand);
    }
    else {
      throw new Exception("No vehicle found of class $type.");
    }
  }
}

class Car extends Vehicle {
  public function __construct($brand){
    $this->brand = $brand;
  }
}

class Motorbike extends Vehicle {
  public function __construct($brand){
    $this->brand = $brand;
  }
}


```

$car = Vehicle::create('car','Ford');

# El patrón Singleton

El patrón Singleton fuerza a que una clase solo pueda ser instanciada una vez. Por
tanto, solo habrá un objeto de esa clase.

```
class User {
  private static $instance;
  public static function getInstance() {
    if (!isset(self::$instance)) {
      // Instanciación de la clase, llama a __construct()
      self::$instance = new self();
    }
    return self::$instance;
  }
  private function __construct() {
    // Hacer cosas con la clase
  }
  private function __clone() {
  }
}
$user1 = User::getInstance();
$user2 = User::getInstance();
if ($user1 === $user2) print "Se trata del mismo objeto";
// Devuelve: Se trata del mismo objeto
```

# El patrón Adapter

 - Sirve para reutilizar varias clases dentro de una clase contenedor.
 - Dentro de la clase contenedor usamos esas clases mediante métodos y propiedades.
 - Sirve para poder usar liberías externas que no se deben modificar

## Ejemplo

 - Clase *abstracta* llamada `Motor`, desde la que hereda subclase `MotorDiesel`. 
 - La clase abstracta obliga a que las clases hijas implementen el método `encender()`.

```
<?php

abstract class Motor {
  abstract public function encender();
}

class MotorDiesel extends Motor {
  public function __construct() {
    print "Nuevo motor Diesel<br>";
  }
  public function encender() {
    print "Enciende el motor<br>";
  }
}
// nos llega un nuevo MotorElectrico con un funcionamiento algo diferente a lo esperado por nuestro sistema:
class MotorElectrico {
  private $conectado;
  public function __construct() {
    print "Nuevo motor electrico<br>";
    $this->conectado = FALSE;
  }
  public function conectar() {
    print "Conecta motor electrico<br>";
    $this->conectado = TRUE;
  }
}
//Sin modificar esta clase, crearemos una nueva clase MotorElectricoAdapter que sirva como adaptador y enlace con la clase "externa".
class MotorElectricoAdapter extends Motor{
  private $motorElectrico;
  public function __construct(){
    $this->motorElectrico = new MotorElectrico();
    print "Creando adaptador para motor Electrico<br>";
  }
  public function encender() {
    $this->motorElectrico->conectar();
    $this->motorElectrico->activar();
  }
}
$motorDiesel = new MotorDiesel();
$motorDiesel->encender();
$motorElectrico = new MotorElectricoAdapter();
$motorElectrico->encender();
```