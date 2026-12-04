# Funciones en PHP

Una función agrupa instrucciones reutilizables. Se define con `function`, un nombre y paréntesis. Los argumentos se reciben dentro de los paréntesis y una función puede devolver un valor con `return`.

## Función sin valor de retorno

```php
<?php
function saludar($nombre)
{
    echo "Hola, " . $nombre . "!";
}

saludar("Juan");
?>
```

Salida: `Hola, Juan!`

## Función con valor de retorno

```php
<?php
function sumar($a, $b)
{
    return $a + $b;
}

$resultado = sumar(5, 3);
echo "El resultado de la suma es: " . $resultado;
?>
```

Salida: `El resultado de la suma es: 8`

## Ejemplo con condición

```php
<?php
function esPar($numero)
{
    return $numero % 2 === 0;
}

$numero = 4;

if (esPar($numero)) {
    echo $numero . " es un número par.";
} else {
    echo $numero . " es un número impar.";
}
?>
```

## Parámetros y tipos

PHP permite declarar tipos para mejorar la seguridad y legibilidad:

```php
<?php
function dividir(float $dividendo, float $divisor): float
{
    if ($divisor == 0) {
        throw new InvalidArgumentException("El divisor no puede ser cero");
    }

    return $dividendo / $divisor;
}

try {
    echo dividir(10, 2);
} catch (InvalidArgumentException $error) {
    echo $error->getMessage();
}
?>
```

Las funciones deben tener nombres descriptivos y una responsabilidad clara. Una función demasiado extensa o con muchos efectos secundarios es más difícil de probar y mantener.
