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


```

```








