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

```
class User {
  private static $instance;
  private $name;
  public static function getInstance($name) {
    if (!isset(self::$instance)) {
      // Instanciación de la clase, llama a __construct()
      self::$instance = new self($name);
    }
    else{
      print 'Has already been instantiated';
    }
    return self::$instance;
  }
  private function __construct($name) {
    $this->name = $name;
  }
  private function __clone() {
  }
  public function getName() {
    return $this->name;
  }
}
$user1 = User::getInstance('Fran');
$user2 = User::getInstance('Pierre');
print $user2->getName(); // Imprime Fran
```