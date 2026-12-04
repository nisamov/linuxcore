# Argumentos de línea de comandos

El módulo `argparse` permite definir argumentos con ayuda automática y validación de tipos.

```python
# programa.py
import argparse

parser = argparse.ArgumentParser(
    description="Ejemplo de argumentos en Python"
)
parser.add_argument("nombre", help="Nombre a mostrar")
parser.add_argument(
    "-n",
    "--numero",
    type=int,
    default=1,
    help="Número de saludos",
)
parser.add_argument(
    "-v",
    "--verbose",
    action="store_true",
    help="Muestra información adicional",
)

argumentos = parser.parse_args()

for _ in range(argumentos.numero):
    print(f"Hola, {argumentos.nombre}")

if argumentos.verbose:
    print("Programa ejecutado en modo detallado")
```

Ejecución:

```bash
python3 programa.py Ana --numero 3 --verbose
python3 programa.py --help
```

El primer argumento posicional es obligatorio. `--numero` debe ser un entero y `--verbose` activa una opción booleana.
