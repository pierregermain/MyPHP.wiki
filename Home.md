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