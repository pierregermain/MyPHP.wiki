# El patrón Factory Method

Añade un método a una clase que según sus parámetros permite instanciar a subclases.

Ejemplo:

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

Definimos una clase *abstracta* llamada `Motor`, desde la que heredan subclases `MotorDiesel` y `MotorGasolina`. La clase abstracta obliga a
que las clases hijas implementen los métodos `encender()`, `acelerar()` y `apagar()`.