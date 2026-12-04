# Condicionales en Python

Python usa la sangría para delimitar los bloques de una condición.

```python
nota = 7

if nota >= 9:
    print("Sobresaliente")
elif nota >= 7:
    print("Notable")
elif nota >= 5:
    print("Aprobado")
else:
    print("Suspenso")
```

## Expresión condicional

```python
resultado = "Aprobado" if nota >= 5 else "Suspenso"
print(resultado)
```

## match

Disponible desde Python 3.10:

```python
comando = "estado"

match comando:
    case "inicio":
        print("Iniciando")
    case "estado":
        print("Consultando estado")
    case "parada":
        print("Deteniendo")
    case _:
        print("Comando no reconocido")
```

El patrón `_` actúa como alternativa predeterminada.
