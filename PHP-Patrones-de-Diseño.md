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

// MotorElectrico (clase "externa")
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

// Crearemos una nueva clase adaptador que enlace con la clase "externa".
class MotorElectricoAdapter extends Motor{
  private $motorElectrico;
  public function __construct(){
    $this->motorElectrico = new MotorElectrico();
    print "Creando adaptador para motor Electrico<br>";
  }
  public function encender() {
    $this->motorElectrico->conectar();
  }
}

// En nuestro sistema no instanciaremos directamente la clase externa
// (MotorElectrico), sino que usaremos la clase adaptadora como intermediaria:
$motorDiesel = new MotorDiesel();
$motorDiesel->encender();
$motorElectrico = new MotorElectricoAdapter();
$motorElectrico->encender();
```

# Patrón Decorador

Sirve para añadir funcionalidad a otra clase instanciada (sin modificarla)

## Ejemplo:
BookDecorator es Decorator de Book: Añade un método que te devuelve formateado el autor y título del libro

```
<?php
class Book {
  private $title;
  private $author;
  public function __construct($title, $author) {
    $this->title = $title;
    $this->author = $author;
  }
  public function getTitle() {
    return $this->title;
  }
  public function getAuthor() {
    return $this->author;
  }
}
class BookDecorator {
  protected $book;
  public function __construct(Book $original_book) {
    $this->book = $original_book;
  }
  function getTitleAndAuthor() {
    return "<strong>" . $this->book->getTitle() .
      "</strong> by " . $this->book->getAuthor();
  }
}
$book = new Book("The Girl on the Train", "Paula Hawkins");
$bookFormatter = new BookDecorator($book);
print $bookFormatter->getTitleAndAuthor();
```

# Patrón Strategy
- Es un patrón de comportamiento
- Sirve para en tiempo de ejecución decidir que camino seguir

## Ejemplo

```
// Obligamos con esta interfaz a que se tenga que implementar el showTitleAndAuthor.
interface StrategyInterface {
  public function showTitleAndAuthor($book);
}

class Book {
  private $title;
  private $author;

  private $formatter;

  public function __construct($title, $author) {
    $this->title = $title;
    $this->author = $author;
  }
  public function getTitle() {
    return $this->title;
  }
  public function getAuthor() {
    return $this->author;
  }
  public function getTitleAndAuthor() {
    return $this->getTitle() . ' by ' . $this->getAuthor();
  }
  public function setFormatter(StrategyInterface $formatterType) {
    $this->formatter = $formatterType;
  }
  public function getTitleAndAuthorFormatted() {
    return $this->formatter->showTitleAndAuthor($this);
  }
}

class StrategyUpper implements StrategyInterface {
  public function showTitleAndAuthor($book) {
    return strtoupper($book->getTitleAndAuthor());
  }
}

$book = new Book("The Girl on the Train", "Paula Hawkins");
$book->setFormatter(new StrategyUpper());
print $book->getTitleAndAuthorFormatted() . "<br>";

```
# Patrón Observer
- Es un patrón de comportamiento
- Permite que uno o varios objetos Observadores sean notificados por el objeto observado llamdo Sujeto
- El sujeto implementa attach(), detach() y notify()
- El observador implementa update()
- En Php tenemos las clases SplSubject, SplObserver, SplObjectStorage para implementar este patrón.

# Patrón Dependency Injection (DI)

- Se suministran objetos a una clase en lugar de crearlos desde la propia clase.

## Ejemplo

 - Tenemos la interfaz EventLogInterface que obliga a implementar log()
 - Creamos dos clases EventLogFile y EventeLogDatabase que implementan log: Uno para escribir a fichero y otro a db
 - La DI es cuando creamos nuestra clase User podemos injectarle EventLogInterface para decirle si usar la clase EventLogFile o EventLogDatabase.

```
<?php

interface EventLogInterface {
  public function log($message);
}
class EventLogFile implements EventLogInterface {
  public function log($message) {
    //guarda el log en un archivo de log
  }
}
class EventLogDatabase implements EventLogInterface {
  public function log($message) {
    //guarda el log en la base de datos
  }
}

class User {
  protected $logDestination;
  protected $username;
  public function __construct($username, EventLogInterface $logDestination) {
    $this->username = $username;
    $this->logDestination = $logDestination;
  }
  public function login() {
    $this->logDestination->log("El usuario " . $this->username . " se
ha logueado correctamente.");
  }
  public function setLogDestination(EventLogInterface $logDestination) {
    $this->logDestination = $logDestination;
  }
}

// DI en el constructor
$user1 = new User("Fran", new EventLogFile());
$user1->login();

// DI usando método para ello
$user1->setLogDestination(new EventLogDatabase());
```
