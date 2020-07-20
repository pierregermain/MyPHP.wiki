# Php Functions

## isset
```
if(isset($name)) {
  print $name;
}
```

## unset

```
unset($data1, $data2);
```

## is_null

```
if (is_null($value)) {
  $value = new DateTime('today');
}
```

See also is_int, is_numeric, is_string, is_object, is_bool, is_float, is_array

# Strings

## Length and position

```
$string = 'abc cddef ';
echo strlen($string);

$find = 'cd';
$pos = strpos($string, $find);
```

## Remove vocals

```
$vowels = ['a', 'e', 'i', 'o', 'u', 'A', 'E', 'I', 'O', 'U'];
$consonants = str_replace($vowels, "", "Learning Drupal with Pierre");
```

## Substring

`string substr ($string, start, [$length])`

```
$rest = substr("abcdef", 0, 3); // "abc"
$rest = substr("abcdef", -4, 3); // "cde"
$rest = substr("abcdef", -4, -3); // "cba"
```

## substr_replace

`mixed substr_replace ($string, $replacement, $start, [$length])`

Reemplaza desde posición 3 hasta posición 3 + 4 por '123'

```
echo substr_replace("ABCDEFGH", '123', 3, 4);
```
## substr_count

```
$text = 'Drupal community is the best of Drupal';
echo substr_count($text, 'Drupal');
// Devuelve 2
```

## strstr
```
$email = 'name@example.com';
$domain = strstr($email, '@');
echo $domain; // devuelve @example.com
```

## printf, sprintf

`string sprintf ($format, $args);`

```
$user = 'Pierre';
$subject = "Drupal 8"
$format = '%d loves %s';
$res = sprintf($format, $user, $subject);
// Pierre loves Drupal 8
```

## strtolower, strtoupper, ucfirst y ucwords

`string strtolower ($cadena)`

## trim, ltrim y rtrim
quita espacios etc.
`string trim ($cadena, [$character_mask])`

# Funciones de array

 - array_push($a,'value');
 - implode(', ',$a);
 - explode(',',$a);
 - count($a);
 - sort($a); rsort($a); asort($a); ksort($a); krsort($a);
 - print_r($a);
 - in_array('value',$a);
 - array_merge($a1, $a2, ...);

# Funciones de fecha

 - bool checkdate ($month, $day, $year);
 - string date ($format, [$timestamp])
 - int time();
 - int mktime ($hora, $minuto, $segundos, $mes, $dia, $año);

# Funciones de acceso a ficheros

```
string getcwd()
bool chdir ($directory)
string basename ($path)
string dirname ($path)
bool file_exists ($filename)
int filesize ($filename)

// Abrir fichero
$handle = fopen($fichero, "r");
// Leer fichero
string fread ($handle, $length)

// Leer todo el contenido del fichero sin abrirlo
string file_get_contents ($filename)
// Escribir fichero sin abrirlo
int file_put_contents ($filename, $data, [$flag])
// podemos usar el flag FILE_APPEND como tercer parámetro.
```

Ejemplo lectura línea a línea:

```
$fp = fopen($fichero, "r");
$content = '';
while (!feof($fp)) {
 $content .= fgets($fp);// Linea a linea
 $contentcsv = fgetcsv($fp); // Meter en array csv
}
```

```
bool copy ($source_path, $dest_path)
bool unlink ($filename)
fwrite() escribe en el fichero. 
```




