# Conversión de tipos en PHP

PHP puede convertir tipos de forma automática o mediante una conversión explícita.

## Conversión a entero

El operador `(int)` convierte un valor a entero:

```php
<?php
$nota = 7.50;
echo "La nota es: " . (int) $nota;

$valor = "18 euros";
echo "El valor es: " . (int) $valor;

$altura = "170";
echo "La altura es: " . (int) $altura;
?>
```

Las conversiones producen, respectivamente:

```text
La nota es: 7
El valor es: 18
La altura es: 170
```

Si la parte convertible de una cadena no comienza por un número válido, el resultado puede ser `0`. Para datos externos conviene validar primero con filtros o expresiones regulares.

## Conversiones habituales

| Conversión | Sintaxis |
| --- | --- |
| Entero | `(int) $valor` |
| Decimal | `(float) $valor` |
| Cadena | `(string) $valor` |
| Booleano | `(bool) $valor` |

## Conversión con funciones

PHP ofrece funciones como `intval()`, `floatval()` y `strval()`:

```php
<?php
echo intval("42");
echo floatval("3.14");
echo strval(100);
?>
```

Para entradas y parámetros HTTP utiliza funciones de validación antes de ejecutar operaciones críticas:

```php
<?php
$entrada = filter_input(INPUT_POST, "edad", FILTER_VALIDATE_INT);

if ($entrada === false || $entrada === null) {
    echo "Edad no válida";
} else {
    echo "Edad: " . $entrada;
}
?>
```
