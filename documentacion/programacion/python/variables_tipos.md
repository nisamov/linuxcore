# Variables y tipos en Python

Python determina el tipo de una variable al asignar un valor.

```python
nombre = "Ana"
edad = 25
altura = 1.68
activo = True
direccion = None
PI = 3.14159

print(nombre, type(nombre).__name__)
print(edad, type(edad).__name__)
print(altura, type(altura).__name__)
print(activo, type(activo).__name__)
print(direccion, type(direccion).__name__)
```

## Conversiones

```python
numero_texto = "42"
numero = int(numero_texto)
texto_decimal = str(3.14)

print(numero + 8)
print(texto_decimal)
```

Una variable puede cambiar de tipo, pero conviene mantener tipos coherentes dentro del mismo ámbito. Las constantes no existen formalmente en Python; por convención se escriben en mayúsculas.
