# Condicionales en PHP

Las estructuras condicionales permiten decidir qué instrucciones ejecutar según una o varias condiciones.

## Operadores lógicos

| Operador | Significado |
| --- | --- |
| `&&` o `and` | Verdadero si ambas condiciones son verdaderas. |
| `\|\|` o `or` | Verdadero si al menos una condición es verdadera. |
| `!` | Invierte un valor booleano. |

```php
<?php
$suspensos = 5;
$partes = 3;
$expulsado = $suspensos >= 6 || $partes >= 3;
var_dump($expulsado);
?>
```

La salida es `true` porque `$partes` es igual a `3`.

## if y else

```php
<?php
$matriculado = true;

if ($matriculado) {
    echo "El alumno está matriculado";
} else {
    echo "El alumno no está matriculado";
}
?>
```

## elseif

```php
<?php
$matriculado = true;
$seguroEscolar = false;

if ($matriculado && $seguroEscolar) {
    echo "El alumno está matriculado y tiene seguro escolar";
} elseif ($matriculado && !$seguroEscolar) {
    echo "El alumno está matriculado pero no tiene seguro escolar";
} else {
    echo "El alumno no está matriculado";
}
?>
```

## Sintaxis alternativa

Esta sintaxis resulta útil al mezclar PHP y HTML:

```php
<?php
$a = 10;
$b = 20;

if ($a > $b):
?>
    <p>A es mayor que B</p>
<?php
elseif ($a < $b):
?>
    <p>A es menor que B</p>
<?php
else:
?>
    <p>A es igual a B</p>
<?php
endif;
?>
```

En este ejemplo se muestra el segundo párrafo porque `A` es menor que `B`.
