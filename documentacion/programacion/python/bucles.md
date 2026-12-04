# Bucles en Python

## for

```python
usuarios = ["ana", "ben", "eva"]

for usuario in usuarios:
    print("Usuario:", usuario)

for numero in range(5):
    print(numero)

for indice, usuario in enumerate(usuarios, start=1):
    print(indice, usuario)
```

## while

```python
intentos = 0

while intentos < 3:
    print("Intento", intentos + 1)
    intentos += 1
```

## break y continue

`break` termina el bucle. `continue` pasa directamente a la siguiente iteración.

```python
for numero in range(10):
    if numero == 4:
        break

for numero in range(6):
    if numero % 2 == 0:
        continue
    print("Impar:", numero)
```
