# Concatenación en PHP

El operador `.` une cadenas de texto:

```php
<?php
$nombre = "Juan ";
$apellido = "Pérez";

$completo = $nombre . $apellido;
echo $completo;
?>
```

La salida será `Juan Pérez`.

## Interpolación dentro de cadenas

PHP puede insertar variables dentro de cadenas entre comillas dobles:

```php
<?php
$instituto = "Instituto Ejemplo";
echo "Bienvenido al {$instituto}";
?>
```

Los nombres simples también pueden escribirse sin llaves:

```php
<?php
$nombre = "Ana";
echo "Hola, $nombre";
?>
```

Las llaves ayudan a evitar ambigüedades con propiedades, índices o texto inmediatamente seguido.

## Operador combinado

```php
<?php
$mensaje = "Linux";
$mensaje .= " Core";
echo $mensaje;
?>
```

`$mensaje .= " Core"` equivale a `$mensaje = $mensaje . " Core"`.
