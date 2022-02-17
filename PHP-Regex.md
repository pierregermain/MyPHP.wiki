# Regex

Simple example:

```
$cadena = "abcdefghijklmnñopqrstuvwz";
//buscamos 'abc'
echo preg_match("/abc/", $cadena);
// Devuelve 1
```

Nunca usaremos expresiones regulares para hacer búsquedas simples como estas.
Para ello disponemos de las funciones strstr() o strpos().

## Metachars
```
\ carácter de escape
^ inicio de cadena
$ final de cadena
. cualquier carácter
* cero o mas
+ uno o mas
? cero o una
|  alternar
() agrupar
[] clase de carácter
{} número de veces
```



Example \

```
$cadena = "https://www.example.com";
//buscamos 'https://'
echo preg_match("/https:\/\//", $cadena);
// Devuelve 1
```

Example ^ 

```
$cadena2 = "Consulta esta URL http://www.example.com";
echo preg_match("/^http/", $cadena2);
// Devuelve 0
```

Example $

```
$cadena = "abcdefghijklmnñopqrstuvwz";
//buscamos z al final de la cadena
echo preg_match("/z$/", $cadena);
// Devuelve 1
```
Example .

```
$cadena = "abc";
echo preg_match_all("/./", $cadena);
// Devuelve 3
```

Example *

```
$string1 = "Drupal 8";
echo preg_match("/Drupal *8/", $string1); // Devuelve 1

$string4 = "Drupal .8";
echo preg_match("/Drupal *8/", $string4); // Devuelve 0
```

Example +

```
$string2 = "Drupal8";
echo preg_match("/Drupal +8/", $string2); // Devuelve 0
$string3 = "Drupal
8";
echo preg_match("/Drupal +8/", $string3); // Devuelve 1
```

Example ?

```
$string2 = "Drupal8";
echo preg_match("/Drupal ?8/", $string2); // Devuelve 1
$string3 = "Drupal
8";
echo preg_match("/Drupal ?8/", $string3); // Devuelve 0
```

Example |

```
$string1 = "Drupal 8";
echo preg_match("/7|8/", $string1); // Devuelve 1
```

Example ()

```
$string1 = "Drupal 8";
echo preg_match("/Drupal (7|8)/", $string1); // Devuelve 1
```

### []

```
[a-z]. Cualquier carácter entre la a y la z minúsculas.
[A-Z]. Cualquier carácter entre la A y la Z mayúsculas.
[a-zA-Z]. Cualquier carácter entre la a y la z y entre la A y la Z.
[a-zA-Z0-9_]. Cualquier carácter alfanumérico (letras y números) o guión bajo.
[aeiou]. Cualquier vocal en minúscula.
```

Example [] +

```
$string1 = "Drupal 8";
echo preg_match("/Drupal [0-9]/", $string1); // Devuelve 1

$string2 = "Drupal es un CMS";
echo preg_match("/Drupal [78]?/", $string2); // Devuelve 1

$string2 = "Drupal es un CMS";
echo preg_match("/Drupal [0-9]+/", $string2); // Devuelve 0
```

### {}
```
{3}. Se debe repetir 3 veces.
{2,5}. Se debe repetir de 2 a 5 veces.
{2,}. Se debe repetir 2 veces o más.
```
Example {}

```
$string1 = "Aab12345";
echo preg_match("/^[A-Z][a-z]{2}[0-9]{3,}/", $string1);
// Devuelve 1
```  

## Modificadores

```
i: caseinsensitive
m: multiple lines
```

Example:
```
$string2 = "DRUPAL 8";
echo preg_match("/drupal/i", $string2); // Devuelve 1
```

## Secuencias especiales

| Secuencia  |  Equivalencia | Descripción  |
|---|---|---|
| \d  | [0-9]  | Cualquier carácter numérico  |
| \D  |  [^0-9]  | Cualquier carácter no numérico  |
| \n  |   | Carácter de nueva línea (o salto de línea).  |
| \r  |   | Retorno de carro.  |
| \t  |   |   Tabulador. |
| \s  | [ \t\n\r\f\v]   |  Cualquier carácter de espacio en blanco |
| \S  | [^ \t\n\r\f\v]  | Cualquier carácter que no es un espacio en blanco  |
| \w | [a-zA-Z0-9_] | Cualquier carácter alfanumérico (+ guión bajo) |
| \W| [^a-zA-Z0-9_] | Cualquier carácter no alfanumérico |

## Regex functions

### preg_match

```
int preg_match ($patron, $cadena, [$matches])
```
La función devuelve 1 si el patrón se encuentra dentro de la cadena, y 0 si no. Devuelve FALSE si ocurrió un error. El parámetro optativo $matches, pasado por referencia, devuelve un array con la ocurrencia encontrada.

```
$cadena = "aEbcdsdHsuaakSnaeeS";

//busca una letra minúscula seguida de una letra mayúscula
echo preg_match("/[a-z][A-Z]/", $cadena, $matches);
// Devuelve 1

print_r($matches);
// Devuelve aE
```

### preg_match_all

```
int preg_match_all ($patron, $cadena, [$matches])
```
La función preg_match_all() devuelve el número de ocurrencias. El parámetro
$matches devuelve un array con todas las cadenas que concuerdan con el patrón.

### preg_replace

```
mixed preg_replace ($patrón, $reemplazo, $cadena)
```
Realiza una búsqueda y sustitución de todas las ocurrencias con el patrón.

### preg_grep

```
array preg_grep ($patron, $input)
```
Dado de un array, busca los elementos que coinciden con el patrón y devuelve un
nuevo array únicamente con esos elementos.

## Aserciones

https://desarrollowp.com/blog/tutoriales/buscando-patron-con-expresiones-regulares/

(...)

# Functions

```
/**
 * Validate string is an ASCII string. (Returns true if valid)
 *
 * @param string $formfield
 *   The validated element.
 */
function _validateStringIsAscii($string) {
  if (preg_match('!^[A-Za-z0-9-_.]+$!', $string)) {
    return TRUE;
  }
  return FALSE;
}

```
