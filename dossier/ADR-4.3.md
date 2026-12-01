# ADR-4.3 — Estructura modular mediante Application Factory y Blueprints

- **Fecha:** 2026-11-30
- **Proyecto:** Registro de incidencias

## 1. Contexto

En aplicaciones Flask sencillas es común instanciar `app = Flask(__name__)` en un único archivo global. Sin embargo, este proyecto necesita soportar múltiples configuraciones (desarrollo local, pruebas automatizadas con base de datos en memoria y despliegue en producción) sin acoplamientos globales ni importaciones circulares.

## 2. Opciones consideradas

### Opción A: Aplicación monolítica en un solo archivo (`app.py`)

Toda la configuración, modelos y rutas viven en un único módulo con una instancia global de Flask.

Ventajas:
- Arranque inicial muy rápido y menos archivos.

Limitaciones:
- Difícil de probar con configuraciones aisladas (por ejemplo, desactivar CSRF o usar SQLite en memoria por prueba).
- Propenso a importaciones circulares cuando se separan modelos, formularios y vistas.

### Opción B: Patrón Application Factory (`create_app`) + Blueprints + paquete `src/`

La aplicación se construye mediante una función fábrica `create_app(test_config=None)` dentro de `src/registro_incidencias/__init__.py`, las extensiones se declaran desacopladas en `extensions.py`, las rutas se agrupan en un `Blueprint` (`routes.py`) y se expone un punto de entrada `wsgi.py` en la raíz.

Ventajas:
- Permite crear instancias independientes de la aplicación en cada prueba de `pytest`.
- Evita importaciones circulares al inicializar extensiones con `init_app(app)`.
- Compatible con `uv_build` (layout `src/`), descubrimiento automático de `flask` CLI y servidores WSGI como Gunicorn.

Limitaciones:
- Requiere mayor estructura inicial de archivos y conocimiento del ciclo de vida de contexto de aplicación en Flask.

## 3. Criterio de evaluación

1. Aislamiento total en la suite de pruebas automatizadas.
2. Separación clara de responsabilidades (`models.py`, `forms.py`, `routes.py`, `commands.py`, `extensions.py`).
3. Facilidad para descubrir la aplicación desde CLI y servidores WSGI.

## 4. Decisión

Se adopta el patrón **Application Factory (`create_app`)** combinado con **Blueprints** bajo el paquete `src/registro_incidencias/` y un punto de entrada raíz `wsgi.py`.

## 5. Consecuencias

- Cada prueba puede invocar `create_app({...})` con su propia configuración y base de datos en memoria.
- `wsgi.py` expone `app = create_app()`, resolviendo tanto `uv run flask --help` como el despliegue WSGI.
- Los comandos administrativos (`crear-administrador`) y manejadores de error HTTP (403, 404, 500) se registran de forma centralizada dentro de `create_app()`.

## 6. Qué me haría cambiar de opinión

Si la aplicación creciera en número de dominios funcionales (por ejemplo, usuarios, incidencias, reportes y administración avanzada), convendría dividir el único blueprint `main` en blueprints separados por dominio (`auth`, `incidents`, `admin`).

## 7. Fuentes

- Flask Documentation — Application Factories: https://flask.palletsprojects.com/en/stable/patterns/appfactories/
- Flask Documentation — Modular Applications with Blueprints: https://flask.palletsprojects.com/en/stable/blueprints/
