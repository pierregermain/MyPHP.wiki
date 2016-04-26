# Ejemplo sin namespace

```
// Ejemplo.php

<?php

class Ejemplo
{
  public function hazAlgo()
  {
    echo 'hola';
  }
}
```

Para usar esta clase sin namespace

```
<?php

requiere 'Ejemplo.php';
$ejemplo = new Ejemplo();
```

# Ejemplo con namespace


```
// Ejemplo.php

<?php

namespace Germain\Ejemplo;

class Ejemplo
{
  public function hazAlgo()
  {
    echo 'hola';
  }
}
```

### Para usar esta clase con namespace (directamente)

```
<?php

requiere 'Ejemplo.php';

$ejemplo = new \Pierre\Ejemplo(); 
// También se podría usar 
$ejemplo = new $Pierre/Ejemplo();
```

### Para usar esta clase con namespace (importando)

```
<?php

requiere 'Ejemplo.php';
use \Pierre\Ejemplo();
// También se podría usar
use Pierre/Ejemplo();

$ejemplo = Ejemplo();
```

### Para usar esta clase con namespace (importando con alias)

```
<?php

requiere 'Ejemplo.php';
use \Pierre\Ejemplo() as SuperEjemplo;
// También se podría usar
use Pierre\Ejemplo() as SuperEjemplo;

$ejemplo = SuperEjemplo();
```