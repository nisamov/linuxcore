# Funciones en Python

Una función agrupa instrucciones reutilizables y puede recibir parámetros y devolver valores.

```python
def saludar(nombre="usuario"):
    """Devuelve un saludo personalizable."""
    return f"Hola, {nombre}"

print(saludar())
print(saludar("Ana"))
```

## Argumentos variables

```python
def sumar(*numeros):
    """Devuelve la suma de todos los números recibidos."""
    return sum(numeros)

print(sumar(2, 3, 5))
```

## Argumentos con nombre

```python
def crear_usuario(nombre, *, activo=True):
    """Crea un diccionario con los datos básicos de un usuario."""
    return {"nombre": nombre, "activo": activo}

print(crear_usuario("Eva", activo=False))
```

## Lambda

Las funciones lambda permiten expresar operaciones muy breves:

```python
doblar = lambda numero: numero * 2
print(doblar(8))
```

## Anotaciones de tipo

```python
def dividir(dividendo: float, divisor: float) -> float:
    if divisor == 0:
        raise ValueError("El divisor no puede ser cero")
    return dividendo / divisor

print(dividir(10, 2))
```

Las anotaciones documentan las interfaces, pero no reemplazan las validaciones cuando se reciben datos externos.
