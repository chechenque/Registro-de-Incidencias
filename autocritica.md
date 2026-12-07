# Autocrítica del proyecto: Registro de Incidencias

- **Fecha:** 2026-12-06
- **Proyecto:** Registro de incidencias (Proyecto Integrador — Módulo 4)

---

## 1. ¿Qué no probaste y qué riesgo asumiste?

Aunque la suite automatizada cuenta con **28 pruebas exitosas** (`uv run pytest`) que verifican autenticación, protección CSRF, control de acceso por roles (`302`, `403`, `404`), relaciones de modelos y el comando CLI `crear-administrador`, quedaron fuera de prueba cuatro áreas concretas:

1. **Pruebas de integración contra PostgreSQL real:** todas las pruebas en `tests/` se ejecutan contra SQLite en memoria (`sqlite://`).
   - **Riesgo asumido:** diferencias de comportamiento entre SQLite y PostgreSQL (tipos estrictos, zonas horarias en `DateTime(timezone=True)`, bloqueos de escritura concurrente y la normalización de `DATABASE_URL` a `postgresql+psycopg://`) solo se detectan al desplegar en Render, no en CI/local.
2. **Pruebas de carga, concurrencia y sesiones bajo tráfico simultáneo:** no se realizaron pruebas de estrés ni de peticiones concurrentes sobre `/incidencias`, `/administracion` o creación simultánea de comentarios.
   - **Riesgo asumido:** desconocer el punto exacto de saturación de memoria y latencia del servidor WSGI en producción.
3. **Pruebas end-to-end en navegador real (JavaScript/renderizado/cookies):** todas las pruebas usan `app.test_client()` de Flask sin navegador real.
   - **Riesgo asumido:** posibles detalles de usabilidad móvil, renderizado CSS o manejo real de cookies `Secure`/`SameSite` detrás del proxy inverso HTTPS de Render.
4. **Encabezados de seguridad HTTP y límites de tasa (*rate limiting*):** no se implementó ni probó limitación de intentos en `/login` ni encabezados como `Content-Security-Policy` o `X-Frame-Options`.
   - **Riesgo asumido:** exposición a fuerza bruta en `/login` en la URL pública si no se añade posteriormente un *rate limiter* (ej. `Flask-Limiter`).

---

## 2. ¿Qué componente exacto se rompe primero con 10× usuarios y por qué?

Con un incremento de **10× usuarios concurrentes** (y su consiguiente volumen de incidencias), los dos componentes que fallan primero en cadena son:

1. **El servidor WSGI en `render.yaml` (`gunicorn wsgi:app` sin workers/threads configurados en el plan Free de Render):**
   - Por defecto, Gunicorn arranca con **1 solo worker síncrono** (`sync`). Cada petición que espera I/O de red hacia PostgreSQL bloquea por completo al único worker disponible. Con 10× usuarios simultáneos, la cola de peticiones se satura, los tiempos de respuesta crecen linealmente y el proxy inverso de Render comienza a devolver errores `502 Bad Gateway` / `504 Gateway Timeout`.
2. **Las consultas sin paginación y agregación en Python en `panel_administracion()` y `listar_incidencias()` (`src/registro_incidencias/routes.py`):**
   - `panel_administracion()` ejecuta `db.session.scalars(consulta).all()` cargando **todas** las incidencias y sus reportantes en memoria RAM (limitada a 512 MB en Render Free), y luego recorre la lista completa **4 veces en Python** con `sum(...)` para calcular el resumen (`abiertas`, `en_proceso`, `resueltas`, `cerradas`) en lugar de usar `COUNT(*) ... GROUP BY estado` en SQL y paginación (`LIMIT`/`OFFSET`).
   - Al crecer el volumen de registros con 10× usuarios, tanto el consumo de RAM del worker como el tiempo de serialización HTML de la tabla en `administracion.html` degradan el servicio hasta provocar reinicios por *Out Of Memory (OOM)*.

---

## 3. ¿En qué ADR te equivocaste o qué evidencia te faltó ver a tiempo?

1. **Inconsistencia en `ADR-4.1` (Gestión de dependencias con `uv` y `uv.lock`):**
   - **El error:** en `ADR-4.1` se eligió `uv` + `uv.lock` para garantizar reproducibilidad exacta de versiones. Sin embargo, al configurar el despliegue real en `render.yaml`, se utilizó `buildCommand: pip install .`, lo que instala las versiones más recientes compatibles con `pyproject.toml` e **ignora `uv.lock`**.
   - **Evidencia que faltó ver a tiempo:** no se probó el comando de build en el entorno de Render usando `uv sync --frozen` antes de dar por cerrada la reproducibilidad en producción.
2. **Subestimación operativa en `ADR-4.8` (Despliegue en Render Free):**
   - **El error:** se asumió que podría ejecutarse `flask crear-administrador` directamente desde la consola web (Shell) de Render.
   - **Evidencia que faltó ver a tiempo:** el plan gratuito de Render no habilita Shell interactivo, por lo que hubo que crear el administrador desde local apuntando a la `External Database URL` de PostgreSQL.
3. **Omisión de migraciones en `ADR-4.4` (Persistencia con `db.create_all()`):**
   - **El error:** confiar en `db.create_all()` dentro de `create_app()` funciona para una primera creación limpia, pero impide evolucionar el esquema en producción sin borrar tablas (por ejemplo, si se quisiera agregar el campo `responsable_id` mencionado en `protocol.md`). Faltó evaluar `Flask-Migrate` (Alembic) desde el inicio.
