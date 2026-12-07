# ADR-9 — Decisiones modificadas al construir respecto a los ADR 4.1–4.8

- **Fecha:** 2026-12-06
- **Proyecto:** Registro de incidencias
- **Estado:** Aceptado (reconciliación post-implementación y despliegue)

## 1. Propósito

Este registro documenta **qué se decidió distinto durante la construcción y el despliegue real** frente a lo planteado inicialmente en `ADR-4.1` a `ADR-4.8` y `protocol.md`, junto con la evidencia que motivó cada ajuste.

---

## 2. Cambios reales respecto a los ADR previos

### 2.1. Reproducibilidad de dependencias en producción (`ADR-4.1` vs `render.yaml`)
- **Decisión original (`ADR-4.1`):** gestionar e instalar dependencias exclusivamente con `uv sync` y `uv.lock`.
- **Lo que se decidió distinto al construir:** en desarrollo local y pruebas se mantuvo `uv` + `uv.lock`, pero en el despliegue en Render (`render.yaml`) se utilizó `buildCommand: pip install .` sobre `pyproject.toml` (añadiendo `gunicorn` y `psycopg[binary]`).
- **Motivo:** simplificar el arranque en el runtime Python estándar de Render sin instalar `uv` en el build remoto, asumiendo como deuda técnica que producción no consume directamente `uv.lock`.

### 2.2. Descubrimiento de aplicación y punto de entrada (`ADR-4.3`)
- **Decisión original (`ADR-4.3`):** encapsular todo dentro del paquete `src/registro_incidencias/` con `create_app()`.
- **Lo que se decidió distinto al construir:** al ejecutar `uv run flask --help` desde la raíz del repositorio, Flask no localizaba la aplicación y no exponía el comando `crear-administrador`. Además, el script `registro-incidencias` en `pyproject.toml` fallaba con `ImportError` porque no existía `main()`.
- **Ajuste aplicado:** se añadió `wsgi.py` en la raíz (`app = create_app()`) y la función `main()` en `src/registro_incidencias/__init__.py`. Esto resolvió simultáneamente la CLI local y el entrypoint `gunicorn wsgi:app` en producción.

### 2.3. Consultas ORM y normalización de PostgreSQL (`ADR-4.4`)
- **Decisión original (`ADR-4.4`):** usar Flask-SQLAlchemy con `DATABASE_URL` y relaciones estándar.
- **Lo que se decidió distinto al construir:**
  1. En la primera implementación de `panel_administracion()` se usó `Incidencia.query` (estilo legacy) y carga perezosa (*lazy loading*), generando consultas N+1 al renderizar `incidencia.reportante.nombre` y `comentario.autor.nombre`. Se refactorizó todo a SQLAlchemy 2.0 (`db.session.scalars(select(...))`) con `selectinload(...)`.
  2. Al conectar PostgreSQL en Render, se incorporó normalización explícita en `create_app()` para convertir `postgres://` y `postgresql://` a `postgresql+psycopg://` y usar el driver `psycopg` v3.

### 2.4. Creación de cuentas administrativas en producción (`ADR-4.8`)
- **Decisión original (`ADR-4.8`):** ejecutar `flask crear-administrador` dentro del servidor remoto de despliegue.
- **Lo que se decidió distinto al construir:** el plan gratuito de Render no incluye Shell interactivo. Se resolvió ejecutando `DATABASE_URL="<External Database URL>" uv run flask crear-administrador` desde la máquina local hacia la base PostgreSQL de Render, sin abrir ninguna ruta web pública para crear administradores.

### 2.5. Recorte de alcance funcional frente a `protocol.md`
- **Planteamiento inicial (`protocol.md`):** incluía la asignación de un usuario responsable por incidencia.
- **Lo que se decidió distinto al construir:** se priorizó consolidar la seguridad (RBAC en servidor, CSRF, 28 pruebas automatizadas, manejadores de error `403`/`404`/`500` y optimización N+1) y el despliegue público real antes de agregar una segunda relación `Usuario -> Incidencia` (`responsable_id`) que requeriría migraciones de esquema.

---

## 3. Consecuencias de estos ajustes

- El código actual en `src/`, la suite de 28 pruebas en `tests/` y el despliegue vivo en `https://registro-incidencias-eh0a.onrender.com` son 100 % consistentes con lo documentado en este registro.
- Las deudas técnicas introducidas (usar `uv sync --frozen` en Render, añadir Alembic para migraciones y paginar `/administracion`) quedan identificadas explícitamente en `autocritica.md`.
