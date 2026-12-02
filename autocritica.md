# Autocrítica del proyecto: Registro de Incidencias

- **Fecha:** 2026-12-01
- **Proyecto:** Registro de incidencias (Proyecto Integrador — Módulo 4)

## 1. Decisiones acertadas

- **Patrón Application Factory (`create_app`) y Blueprints:** permitió aislar completamente cada prueba automatizada con SQLite en memoria (`sqlite://`) sin tocar ni contaminar la base de datos local de desarrollo.
- **Gestión de dependencias con `uv` y `uv.lock`:** el experimento de reproducibilidad (`spike-4.1`, `ADR-4.1`) confirmó un entorno consistente y facilitó ejecutar pruebas y comandos de forma uniforme.
- **Seguridad verificada en servidor y probada:** implementar control de acceso por roles en las rutas (`@login_required`, `obtener_incidencia_autorizada`, validación de `es_administrador()`) y protección CSRF global con `Flask-WTF`, respaldado por 28 pruebas automatizadas, evitó depender únicamente de ocultar enlaces en las plantillas.
- **Separación de creación de administradores vía CLI:** impedir que `/registro` cree administradores y delegar esa operación a `flask crear-administrador` reduce la superficie de ataque frente a escalamiento de privilegios.

## 2. Dificultades técnicas encontradas y cómo se resolvieron

- **Descubrimiento de la CLI de Flask:** inicialmente `flask --help` no detectaba la aplicación desde la raíz del repositorio. Se resolvió creando `wsgi.py` en la raíz, lo que además estandarizó el punto de entrada para despliegue WSGI con Gunicorn.
- **Consultas N+1 en vistas de listado y detalle:** al auditar `routes.py`, se identificó que las relaciones `incidencia.reportante` y `comentario.autor` se cargaban de forma perezosa al renderizar las plantillas. Se incorporó `selectinload` y se unificó el estilo de consultas a SQLAlchemy 2.0.
- **Higiene del repositorio Git:** durante el desarrollo se detectó la inclusión accidental de `src/instance/incidencias.db`; se eliminó del seguimiento de Git y se reforzó `.gitignore`.
- **Inconsistencias menores de empaquetado y código:** el script `registro-incidencias` en `pyproject.toml` apuntaba a una función `main()` inexistente y existían importaciones duplicadas en `forms.py` y `routes.py`, todo corregido en la fase de consolidación.

## 3. Limitaciones actuales de la aplicación

- **Asignación de responsables:** aunque el protocolo inicial menciona asignar responsables a una incidencia, el alcance implementado se concentró en el flujo de estados (`abierta`, `en_proceso`, `resuelta`, `cerrada`), prioridades y comentarios; la asignación explícita de un responsable queda como mejora pendiente.
- **Sin migraciones formales de esquema:** la inicialización de tablas depende de `db.create_all()`. Para evoluciones futuras del esquema en producción con datos existentes será necesario integrar `Flask-Migrate` (Alembic).
- **Sin filtros ni paginación en listados:** con un volumen alto de incidencias, `/incidencias` y `/administracion` requerirán paginación y filtros por estado o prioridad.
- **Validación empírica del problema pendiente:** como se reconoce honestamente en `protocol.md`, las fuentes respaldan buenas prácticas de diseño y seguridad, pero no sustituyen evidencia directa levantada en una organización específica.

## 4. Aprendizajes y mejoras futuras

- **Aprendizajes clave:** la importancia de probar casos negativos de seguridad (`401`, `403`, `404`, rechazo CSRF), auditar consultas ORM para evitar N+1 y mantener sincronizada la documentación arquitectónica (ADRs) con la implementación real.
- **Próximas mejoras:** incorporar asignación de responsables, filtros y búsqueda por estado/prioridad, migraciones con Alembic, y encabezados de seguridad HTTP adicionales en producción (como `Content-Security-Policy` y cookies `Secure`/`HttpOnly`).
