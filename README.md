# Buscador de Convocatorias de Empleo Público

![Python](https://img.shields.io/badge/Python-3.12-blue.svg)
![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-orange)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green)

---

## Descripción

**Buscador de Convocatorias de Empleo Público** es una aplicación desarrollada en Python cuyo objetivo es localizar automáticamente convocatorias publicadas por distintas Administraciones Públicas españolas y detectar reservas de plazas para personas con discapacidad mediante el análisis completo de anuncios, bases y anexos.

El proyecto está diseñado para realizar búsquedas automáticas, consolidar la información obtenida desde distintas fuentes oficiales y generar informes en formato Microsoft Excel.

---

# Objetivos

El proyecto pretende automatizar completamente el proceso de búsqueda de convocatorias revisando:

- Boletín Oficial del Estado (BOE)
- Boletín Oficial de la Junta de Andalucía (BOJA)
- Boletín Oficial de la Provincia de Almería (BOP)
- Portal del Empleado de la Junta de Andalucía
- Instituto Andaluz de Administración Pública (IAAP)
- Diputación Provincial de Almería
- Ayuntamientos
- Sedes Electrónicas
- Tablones de anuncios
- Bases completas
- Anexos
- Correcciones de errores

---

# Características

- Descarga automática de boletines.
- Seguimiento de bases enlazadas.
- Análisis de anexos.
- Detección de reservas para discapacidad.
- Detección de normativa aplicable.
- Eliminación de convocatorias duplicadas.
- Base de datos SQLite.
- Exportación automática a Microsoft Excel.
- Arquitectura modular.
- Preparado para incorporar nuevos organismos.

---

# Arquitectura

El proyecto está dividido en módulos independientes.

```text
Internet

↓

HTTP Client

↓

Conectores

↓

Parsers

↓

Motor de búsqueda

↓

SQLite

↓

Exportadores

↓

Excel
```

Toda la documentación técnica se encuentra en la carpeta:

```text
docs/
```

---

# Estructura del proyecto

```text
BUSCADOR-CONVOCATORIAS/

docs/

buscador/

tests/

datos/

cache/

logs/

excel/

main.py

pyproject.toml
```

---

# Requisitos

- Python 3.12 o superior
- Git
- pip

---

# Instalación

Clonar el repositorio

```bash
git clone https://github.com/usuario/buscador-convocatorias.git
```

Entrar en el proyecto

```bash
cd buscador-convocatorias
```

Crear entorno virtual

```bash
python -m venv .venv
```

Activarlo

Linux

```bash
source .venv/bin/activate
```

Windows

```bash
.venv\Scripts\activate
```

Instalar dependencias

```bash
pip install -e .
```

---

# Ejecución

```bash
python main.py
```

---

# Flujo de trabajo

```text
Descarga

↓

Análisis

↓

Extracción

↓

Normalización

↓

Consolidación

↓

Base de datos

↓

Exportación Excel
```

---

# Organismos soportados

- BOE
- BOJA
- BOP Almería
- IAAP
- Portal del Empleado
- Diputación Provincial de Almería
- Ayuntamiento de Almería
- Ayuntamiento de Huércal de Almería
- Ayuntamiento de Viator
- Ayuntamiento de Benahadux

La arquitectura permitirá añadir nuevos organismos sin modificar los existentes.

---

# Estado del proyecto

Versión inicial en desarrollo.

Actualmente se está construyendo la infraestructura base del sistema.

---

# Roadmap

- Infraestructura
- Cliente HTTP
- Parsers
- Conectores
- Base de datos
- Motor de búsqueda
- Exportador Excel
- Interfaz de línea de comandos
- Automatización de búsquedas

---

# Documentación

La documentación técnica completa está disponible en:

```text
docs/
```

Incluye:

- ADR
- Arquitectura
- Diseño
- Decisiones técnicas

---

# Licencia

MIT License.

---

# Autor

Miguel Moscardó

Proyecto desarrollado como herramienta de ayuda para el seguimiento automatizado de convocatorias de empleo público con especial atención a los procesos selectivos que incluyen reservas para personas con discapacidad.
