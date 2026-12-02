# ADR-4.4 — Persistencia relacional con Flask-SQLAlchemy y optimización de consultas

- **Fecha:** 2026-11-30
- **Proyecto:** Registro de incidencias

## 1. Contexto

El sistema gestiona tres entidades relacionales principales: `Usuario`, `Incidencia` y `Comentario`. Un usuario puede reportar múltiples incidencias y escribir múltiples comentarios; cada incidencia pertenece a un reportante y contiene un historial ordenado de comentarios. Se requiere una capa de persistencia segura frente a inyección SQL, portable entre desarrollo/pruebas y producción, y libre de problemas de rendimiento N+1.

## 2. Opciones consideradas

### Opción A: SQL directo con `sqlite3` / `psycopg`

Consultas SQL escritas manualmente con cursores nativos de Python.

Ventajas:
- Control absoluto sobre el SQL generado y cero abstracciones intermedias.

Limitaciones:
- Mayor código repetitivo para mapear filas a objetos y gestionar relaciones.
- Cambiar de motor de base de datos (SQLite en desarrollo a PostgreSQL en producción) implica reescribir dialecto y gestión de conexiones.

### Opción B: Flask-SQLAlchemy (SQLAlchemy 2.0)

ORM relacional integrado con Flask que abstrae el motor de base de datos mediante `SQLALCHEMY_DATABASE_URI` y utiliza consultas parametrizadas por defecto.

Ventajas:
- Protección nativa contra inyección SQL mediante sentencias parametrizadas.
- Portabilidad directa entre SQLite (desarrollo/pruebas en memoria) y PostgreSQL (producción) a través de la variable `DATABASE_URL`.
- Soporte explícito para carga anticipada (*eager loading*) con `selectinload` para eliminar consultas N+1.

Limitaciones:
- Requiere comprender la carga perezosa (*lazy loading*) para no introducir consultas N+1 al renderizar plantillas.

## 3. Criterio de evaluación

1. Integridad referencial y modelado claro de relaciones uno-a-muchos.
2. Portabilidad entre entornos de pruebas (`sqlite://`), desarrollo local y producción.
3. Control explícito sobre el número de consultas ejecutadas en vistas de listado y detalle.

## 4. Decisión

Se adopta **Flask-SQLAlchemy** con el estilo de consultas de SQLAlchemy 2.0 (`db.session.scalars(select(...))`), utilizando **SQLite** para desarrollo local y pruebas en memoria, y dejando la URI configurable mediante `DATABASE_URL` para producción.

Además, se aplica `selectinload` en las rutas que renderizan relaciones (`listar_incidencias`, `obtener_incidencia_autorizada` y `panel_administracion`) para evitar consultas N+1 al acceder a `incidencia.reportante` y `comentario.autor`.

## 5. Consecuencias

- Las relaciones `Usuario -> Incidencia`, `Usuario -> Comentario` e `Incidencia -> Comentario` quedan definidas con llaves foráneas indexadas y borrado en cascada (`cascade="all, delete-orphan"`) para comentarios.
- Las pruebas automatizadas ejecutan `sqlite://` en memoria, garantizando independencia total respecto al archivo local `incidencias.db`.
- La base de datos local (`src/instance/incidencias.db`) permanece excluida del repositorio Git.

## 6. Qué me haría cambiar de opinión

Si el esquema de base de datos comenzara a evolucionar frecuentemente en producción con datos existentes, sería necesario incorporar migraciones formales mediante `Flask-Migrate` (Alembic) en lugar de depender únicamente de `db.create_all()`.

## 7. Fuentes

- SQLAlchemy 2.0 Documentation — Relationship Loading Techniques (`selectinload`): https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html
- Flask-SQLAlchemy Documentation: https://flask-sqlalchemy.palletsprojects.com/en/stable/
