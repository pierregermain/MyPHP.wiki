# Métodos para enviar y obtener información

- a través de la URL, en forma de parámetros (método get).
- enviar la información introducida al servidor (métodos get/post).
- Almacenar la información en variables de sesión.

# Variables superglobales

## variable $_GET

Ejemplo:
```
http://www.example.com/news.php?year=2023&month=9&day=4
$_GET["year"] = 2020;
```
## variable $_POST

Ejemplo:
```
Fichero formulario.php

<html>
 <head>
 <title>Formulario POST</title>
</head>
<body>
  <form name="formulario1" method="post" action="procesar.php">
    <select name="year">
      <option value="1978">1978</option>
      <option value="2000">2000</option>
    </select>
    <input type="submit" name="enviar">
  </form>
</body>

Fichero procesar.php

<?php
if (isset($_POST["year"])){
  $year = $_POST["year"];
  echo "La fecha es $year";
}