# Programación orientada a objetos

La programación orientada a objetos agrupa datos y comportamiento en clases.

## Clase básica

```python
class Usuario:
    def __init__(self, nombre: str, activo: bool = True):
        self.nombre = nombre
        self.activo = activo

    def desactivar(self) -> None:
        self.activo = False

    def mostrar(self) -> str:
        estado = "activo" if self.activo else "inactivo"
        return f"{self.nombre} ({estado})"


ana = Usuario("Ana")
print(ana.mostrar())
ana.desactivar()
print(ana.mostrar())
```

- `class` declara la clase.
- `__init__` inicializa cada instancia.
- `self` representa la instancia actual.
- Los métodos son funciones definidas dentro de la clase.

## Herencia

```python
class Persona:
    def __init__(self, nombre: str):
        self.nombre = nombre

    def presentar(self) -> str:
        return f"Soy {self.nombre}"


class Administrador(Persona):
    def presentar(self) -> str:
        return f"Soy {self.nombre}, administrador"


usuario = Administrador("Eva")
print(usuario.presentar())
```

## Propiedades

```python
class Cuenta:
    def __init__(self, saldo: float):
        self._saldo = saldo

    @property
    def saldo(self) -> float:
        return self._saldo

    def ingresar(self, cantidad: float) -> None:
        if cantidad < 0:
            raise ValueError("La cantidad no puede ser negativa")
        self._saldo += cantidad
```

Las propiedades permiten controlar el acceso a datos sin exponer directamente el estado interno.

## Dataclass

```python
from dataclasses import dataclass

@dataclass
class Servidor:
    nombre: str
    puerto: int = 22

    def descripcion(self) -> str:
        return f"{self.nombre}:{self.puerto}"


servidor = Servidor("linux.local")
print(servidor.descripcion())
```

Las dataclasses reducen el código necesario para clases que representan principalmente datos.
