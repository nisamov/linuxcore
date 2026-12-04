# Chuleta rápida de Python

## Sintaxis básica

```python
nombre = "Ana"
edad = 25
print(f"{nombre} tiene {edad} años")
```

## Tipos frecuentes

| Tipo | Ejemplo |
| --- | --- |
| `str` | `"Linux"` |
| `int` | `42` |
| `float` | `3.14` |
| `bool` | `True`, `False` |
| `list` | `[1, 2, 3]` |
| `tuple` | `(1, 2, 3)` |
| `set` | `{1, 2, 3}` |
| `dict` | `{"nombre": "Ana"}` |
| `None` | `None` |

## Condicionales

```python
if edad >= 18:
    print("Mayor de edad")
elif edad >= 13:
    print("Adolescente")
else:
    print("Menor")
```

## Bucles

```python
for elemento in lista:
    print(elemento)

for indice in range(5):
    print(indice)

while condicion:
    hacer_algo()
```

## Funciones

```python
def sumar(a: int, b: int) -> int:
    return a + b
```

## Diccionarios

```python
usuario = {"nombre": "Ana", "activo": True}
print(usuario["nombre"])
print(usuario.get("correo", "Sin correo"))
```

## Archivos

```python
from pathlib import Path

ruta = Path("datos.txt")
texto = ruta.read_text(encoding="utf-8")
ruta.write_text("Nuevo contenido", encoding="utf-8")
```

## Excepciones

```python
try:
    valor = int("texto")
except ValueError:
    print("Conversión inválida")
```

## Entorno virtual

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python script.py
deactivate
```

## Comandos útiles

| Comando | Acción |
| --- | --- |
| `python3 --version` | Muestra la versión instalada. |
| `python3 archivo.py` | Ejecuta un script. |
| `python3 -m pytest` | Ejecuta pruebas con pytest. |
| `python3 -m pip list` | Lista paquetes instalados. |
| `python3 -m compileall .` | Comprueba y compila archivos Python. |
