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

