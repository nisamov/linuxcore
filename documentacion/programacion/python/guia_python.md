# Guía de programación en Python

Python es un lenguaje interpretado, de tipado dinámico y sintaxis clara. Se usa en automatización, administración de sistemas, desarrollo web, análisis de datos, inteligencia artificial y aplicaciones de escritorio.

## Requisitos previos

- Python 3 instalado.
- Acceso a una terminal.
- Conocer el uso básico de rutas y archivos en Linux.

Comprueba la instalación:

```bash
python3 --version
```

Ejecuta una expresión directamente:

```bash
python3 -c 'print("Hola LinuxCore")'
```

## Crear y ejecutar un script

Crea un archivo llamado `saluda.py`:

```python
#!/usr/bin/env python3

nombre = "usuario"
print(f"Hola, {nombre}")
```

Ejecútalo:

```bash
python3 saluda.py
chmod 755 saluda.py
./saluda.py
```

La primera línea permite ejecutar el archivo como programa, aunque no es necesaria al invocarlo con `python3`.

## Variables y tipos

Python determina el tipo de una variable al asignar un valor:

```python
nombre = "Ana"
edad = 25
altura = 1.68
activo = True
direccion = None

print(type(nombre).__name__)
print(type(edad).__name__)
```

Las constantes no existen formalmente en Python. Por convención se escriben en mayúsculas:

```python
PI = 3.14159
TAMANO_BUFFER = 4096
```

Una variable puede cambiar de tipo, pero conviene mantener tipos coherentes dentro de un mismo programa:

```python
contador = 0
contador = contador + 1
```

## Entrada y salida

```python
nombre = input("Nombre: ").strip()
print(f"Hola, {nombre}")

numero = int(input("Número: "))
print(numero * 2)
```

Convierte la entrada antes de utilizarla como número. Una conversión inválida puede producir `ValueError`.

## Condiciones

```python
nota = 7

if nota >= 9:
    print("Sobresaliente")
elif nota >= 5:
    print("Aprobado")
else:
    print("Suspenso")
```

Python usa la sangría, normalmente cuatro espacios, para delimitar bloques.

## Bucles

```python
for usuario in ("ana", "ben", "eva"):
    print(usuario)

for numero in range(5):
    print(numero)

intentos = 0
while intentos < 3:
    print("Intento", intentos + 1)
    intentos += 1
```

## Funciones

```python
def saludar(nombre="usuario"):
    return f"Hola, {nombre}"

print(saludar("Ana"))
```

Las funciones permiten reutilizar lógica y documentar su propósito.

## Estructuras de datos

```python
lista = ["Ana", "Ben", "Eva"]
tupla = ("Lectura", "Escritura")
conjunto = {"linux", "python", "bash"}
diccionario = {"nombre": "Ana", "edad": 25}

print(lista[0])
print(diccionario["nombre"])
```

- Las listas son ordenadas y modificables.
- Las tuplas son ordenadas e inmutables.
- Los conjuntos no contienen elementos duplicados.
- Los diccionarios relacionan claves con valores.

## Módulos y archivos

```python
from pathlib import Path

ruta = Path("datos.txt")
ruta.write_text("Contenido", encoding="utf-8")
contenido = ruta.read_text(encoding="utf-8")
print(contenido)
```

Para división del código y reutilización:

```python
# utilidades.py
def doble(numero):
    return numero * 2

# programa.py
from utilidades import doble

print(doble(5))
```

## Excepciones

```python
try:
    valor = int(input("Número: "))
except ValueError:
    print("No has introducido un número válido")
else:
    print("El doble es", valor * 2)
finally:
    print("Fin de la operación")
```

No captures `Exception` de forma indiscriminada: maneja únicamente los errores que puedas resolver o informar claramente.

## Entornos virtuales

Aísla las dependencias de cada proyecto:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install nombre-paquete
python -m pip freeze > requirements.txt
```

Para salir del entorno:

```bash
deactivate
```

## Buenas prácticas

- Usa nombres descriptivos y letras minúsculas separadas por guiones bajos.
- Añade espacios alrededor de operadores.
- Mantén funciones pequeñas y con una responsabilidad clara.
- Usa docstrings y anotaciones de tipos cuando aporten claridad.
- No introduzcas rutas absolutas innecesarias.
- Valida entradas y evita acceder a recursos sin comprobar permisos.
- Consulta `python3 -m venv` y `python3 -m pip` para gestionar entornos y paquetes.
