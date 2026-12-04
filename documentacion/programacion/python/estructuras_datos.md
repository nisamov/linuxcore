# Listas, tuplas, conjuntos y diccionarios

## Listas

Una lista mantiene el orden y puede modificarse:

```python
usuarios = ["ana", "ben"]
usuarios.append("eva")
usuarios.insert(0, "zoe")
usuarios.remove("ben")

print(usuarios[0])
print(usuarios[-1])
print(len(usuarios))
```

## Tuplas

Una tupla mantiene el orden, pero no puede modificarse después de crearse:

```python
coordenadas = (40.4168, -3.7038)
latitud, longitud = coordenadas
print(latitud, longitud)
```

## Conjuntos

Un conjunto contiene elementos únicos y no garantiza una posición estable:

```python
roles = {"usuario", "editor"}
roles.add("administrador")
roles.discard("usuario")

print("editor" in roles)
```

## Diccionarios

Un diccionario relaciona claves únicas con valores:

```python
usuario = {
    "nombre": "Ana",
    "edad": 25,
    "activo": True,
}

usuario["edad"] = 26
print(usuario.get("correo", "Sin correo"))

for clave, valor in usuario.items():
    print(clave, valor)
```

## Comprensiones

Las comprensiones crean colecciones nuevas de forma concisa:

```python
numeros = range(1, 11)
pares = [numero for numero in numeros if numero % 2 == 0]
cuadrados = {numero: numero ** 2 for numero in numeros}
```

No las uses cuando dificulten la lectura o requieran varias operaciones complejas.
