# Operadores en Python

## Operadores aritméticos

| Operador | Uso | Ejemplo |
| --- | --- | --- |
| `+` | Suma | `a + b` |
| `-` | Resta | `a - b` |
| `*` | Multiplicación | `a * b` |
| `/` | División decimal | `10 / 3` |
| `//` | División entera | `10 // 3` |
| `%` | Resto | `10 % 3` |
| `**` | Potencia | `2 ** 3` |

## Operadores de comparación

```python
print(5 == 5)  # True
print(5 != 3)  # True
print(3 < 5)   # True
print(5 >= 5)  # True
```

Las comparaciones devuelven un valor booleano: `True` o `False`.

## Operadores lógicos

| Operador | Significado |
| --- | --- |
| `and` | Verdadero si ambas condiciones lo son. |
| `or` | Verdadero si al menos una condición lo es. |
| `not` | Invierte el resultado booleano. |

```python
edad = 20
socio = True

if edad >= 18 and socio:
    print("Acceso permitido")

if edad < 18 or not socio:
    print("Acceso limitado")
```

## Operadores de asignación

```python
numero = 10
numero += 5
numero -= 2
numero *= 3
numero /= 2
```

## Pertenencia e identidad

```python
usuarios = ["ana", "ben"]

print("ana" in usuarios)
print("eva" not in usuarios)

lista_a = []
lista_b = []
print(lista_a is lista_b)  # False: son objetos distintos
```

Usa `==` para comparar valores y `is` para comprobar si dos referencias apuntan al mismo objeto. La identidad no debe usarse para comparar cadenas o números pequeños como si fuera igualdad numérica.
