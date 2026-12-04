# Módulos y entornos virtuales

## Importar módulos

```python
import math
from pathlib import Path
from datetime import datetime

print(math.sqrt(16))
print(datetime.now())
```

Convenciones habituales:

```python
import os
import sys

import requests

from proyecto import configuracion
```

## Crear un módulo propio

Archivo `utilidades.py`:

```python
def doble(numero):
    return numero * 2
```

Archivo `programa.py`:

```python
from utilidades import doble

print(doble(5))
```

## Paquetes

Un paquete agrupa módulos dentro de una carpeta. `__init__.py` puede inicializar el paquete:

```text
mi_paquete/
├── __init__.py
├── sistema.py
└── usuarios.py
```

Importación:

```python
from mi_paquete import sistema
```

## Entorno virtual

Crea un entorno aislado dentro del proyecto:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

En PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Instala las dependencias desde un archivo:

```bash
python -m pip install -r requirements.txt
python -m pip freeze > requirements.txt
```

Sal del entorno:

```bash
deactivate
```

No añadas `.venv/` al control de versiones. Compromete `requirements.txt`, `pyproject.toml` o el gestor de dependencias elegido.
