# Excepciones y archivos

## Excepciones

```python
try:
    numero = int(input("Introduce un número: "))
    resultado = 10 / numero
except ValueError:
    print("La entrada no es un número entero")
except ZeroDivisionError:
    print("No se puede dividir entre cero")
else:
    print("Resultado:", resultado)
finally:
    print("Operación finalizada")
```

Si una operación puede fallar por una causa conocida, captura la excepción específica. No ocultes errores importantes con bloques vacíos.

Puedes crear tus propios errores:

```python
if numero < 0:
    raise ValueError("El número debe ser positivo")
```

## Lectura y escritura

Usa `pathlib` para trabajar con rutas de forma legible:

```python
from pathlib import Path

ruta = Path("datos.txt")
ruta.write_text("Hola desde Python\n", encoding="utf-8")
contenido = ruta.read_text(encoding="utf-8")
print(contenido)
```

Para operaciones grandes o acceso compartido, trabaja con un contexto:

```python
from pathlib import Path

ruta = Path("registros.csv")
with ruta.open("a", encoding="utf-8") as archivo:
    archivo.write("ana,activo\n")
```

El contexto cerrará el archivo aunque aparezca una excepción.

## Directorios

```python
from pathlib import Path

base = Path("copias")
base.mkdir(parents=True, exist_ok=True)

for ruta in base.glob("*.txt"):
    print(ruta.name)
```

Comprueba permisos y evita sobrescribir datos críticos sin confirmar la intención del usuario.
