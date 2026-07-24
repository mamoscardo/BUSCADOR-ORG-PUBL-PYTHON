# ADR-0001 - Arquitectura General del Proyecto

| Campo | Valor |
|-------|--------|
| ADR | 0001 |
| Estado | ACEPTADO |
| Fecha | 24/07/2026 |
| Versión | 1.0 |
| Proyecto | Buscador de Convocatorias de Empleo Público |

---

# 1. Objetivo

Definir la arquitectura oficial del proyecto **Buscador de Convocatorias de Empleo Público**.

Este documento constituye la referencia principal para todas las decisiones de desarrollo.

Una vez aceptado, únicamente podrá modificarse mediante un nuevo ADR.

---

# 2. Objetivos del software

El programa deberá ser capaz de localizar automáticamente convocatorias públicas relacionadas con empleo y detectar reservas específicas para personas con discapacidad mediante el análisis completo de anuncios, bases y anexos.

Entre otras fuentes, deberá analizar:

- BOE
- BOJA
- BOP
- IAAP
- Portal del Empleado
- Diputación Provincial de Almería
- Ayuntamientos
- Sedes Electrónicas
- Tablones de anuncios
- Bases enlazadas
- Correcciones de errores

---

# 3. Objetivos de calidad

El proyecto deberá cumplir los siguientes requisitos.

## Modular

Cada módulo tendrá una única responsabilidad.

## Reutilizable

El mismo código deberá poder utilizarse para cualquier administración.

## Escalable

Añadir un nuevo organismo no requerirá modificar módulos existentes.

## Robusto

Los errores deberán controlarse mediante excepciones propias.

## Testeable

Todo módulo deberá disponer de pruebas automáticas.

## Documentado

Todo el código deberá estar documentado.

---

# 4. Arquitectura

El proyecto seguirá una arquitectura por capas.

```

Presentación

↓

Fuentes de datos

↓

Parsers

↓

Motor de búsqueda

↓

Modelo de datos

↓

Base de datos

↓

Exportadores

```

Cada capa únicamente podrá comunicarse con la inmediatamente inferior.

---

# 5. Estructura oficial

```

BUSCADOR-CONVOCATORIAS/

```

Dentro existirá un único paquete Python denominado

```

buscador/

```

Ningún código funcional estará fuera de dicho paquete salvo:

- README
- LICENSE
- VERSION
- pyproject.toml
- tests

---

# 6. Responsabilidades

## core/

Infraestructura reutilizable.

No conocerá ninguna administración pública.

---

## fuentes/

Obtención de información.

Cada organismo tendrá un único conector.

Ejemplo

- BOE
- BOJA
- IAAP

---

## parsers/

Conversión de documentos.

Nunca descargarán información.

---

## modelos/

Representación de datos.

No contendrán lógica de negocio.

---

## buscador/

Reglas para localizar convocatorias.

Palabras clave.

Normativa.

Reservas.

Filtros.

---

## database/

Persistencia SQLite.

---

## exportadores/

Excel

CSV

JSON

---

## utils/

Funciones auxiliares.

---

# 7. Dependencias permitidas

Las dependencias deberán seguir estrictamente el siguiente sentido.

```

Fuentes

↓

Core

↓

Modelos

↓

Parsers

↓

Buscador

↓

Database

↓

Exportadores

```

No estarán permitidas dependencias circulares.

---

# 8. Principios SOLID

Todo el desarrollo seguirá los principios SOLID.

Especialmente:

- Single Responsibility Principle
- Dependency Inversion Principle

---

# 9. Convenciones

Python 3.12+

Type Hints obligatorios.

PEP8.

Black.

Ruff.

Mypy.

Pytest.

---

# 10. Logging

Queda prohibido utilizar

```

print()

```

salvo en pruebas.

Todo mensaje utilizará el Logger del proyecto.

---

# 11. HTTP

Queda prohibido utilizar directamente

```

requests.get()

```

o

```

requests.post()

```

Fuera del módulo

```

HTTPClient

```

---

# 12. Base de datos

El acceso a SQLite únicamente podrá realizarse mediante la capa

```

database/

```

---

# 13. Exportación

Ningún módulo generará directamente archivos Excel.

La exportación será responsabilidad exclusiva del paquete

```

exportadores/

```

---

# 14. Tratamiento de errores

Queda prohibido utilizar

```

raise Exception

```

Todas las excepciones heredarán de

```

BuscadorError

```

---

# 15. Convenciones de nombres

Clases

PascalCase

Funciones

snake_case

Variables

snake_case

Constantes

UPPER_CASE

---

# 16. Flujo general

```

Internet

↓

HTTPClient

↓

HTTPResponse

↓

Conector

↓

Parser

↓

Modelo Convocatoria

↓

Motor de búsqueda

↓

SQLite

↓

Excel

```

---

# 17. Compatibilidad

Las interfaces públicas deberán mantenerse estables.

Los cambios incompatibles requerirán un nuevo ADR.

---

# 18. Versionado

El proyecto utilizará Semantic Versioning.

Ejemplo

```

0.1.0

```

```

0.2.0

```

```

1.0.0

```

---

# 19. Objetivo final

El software deberá poder ejecutar una búsqueda completa mediante una única instrucción.

Ejemplo

```python
from buscador import Buscador

buscador = Buscador()

resultado = buscador.buscar(dias=30)

resultado.exportar_excel()
```

---

# 20. Estado

**ACEPTADO**

Este ADR constituye la arquitectura oficial del proyecto.

Toda modificación futura deberá documentarse mediante un nuevo Architecture Decision Record.
