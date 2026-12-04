# Variables y constantes en PHP

Las variables comienzan con el símbolo `$`. PHP asigna el tipo según el valor almacenado, aunque el código puede modificarlo con conversiones explícitas.

## Declarar variables

```php
<?php
$mensaje = "Hola mundo";
$numero = 5;
$activo = true;
$precio = 3.14;

var_dump($mensaje);
var_dump($numero);
var_dump($activo);
var_dump($precio);
?>
```

## Tipos básicos

| Tipo | Ejemplo |
| --- | --- |
| Cadena | `"Linux Core"` |
| Entero | `42` |
| Decimal | `3.14` |
| Booleano | `true` o `false` |
| Nulo | `null` |
| Array | `["Ana", "Ben"]` |

## Constantes

Las constantes no llevan el prefijo `$` y se suelen escribir en mayúsculas:

```php
<?php
const PI = 3.1416;

echo PI;
?>
```

Desde PHP 5.3, `const` define constantes en el ámbito global o dentro de clases y espacios de nombres. Para variables globales aisladas también puede utilizarse `define()`:

```php
<?php
define("TAMANO_BUFFER", 4096);
echo TAMANO_BUFFER;
?>
```

Las variables pueden inspeccionarse con `var_dump()` o mostrarse con `echo`, según necesites el tipo o simplemente su representación textual.
