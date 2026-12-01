# ADR-4.7 — Estrategia de pruebas automatizadas con pytest

- **Fecha:** 2026-11-30
- **Proyecto:** Registro de incidencias

## 1. Contexto

El proyecto requiere verificar de forma reproducible las reglas de negocio, la autenticación, la autorización por roles, la protección CSRF, los modelos relacionales y los comandos administrativos CLI. Las pruebas no deben depender ni contaminar la base de datos local de desarrollo.

## 2. Opciones consideradas

### Opción A: `unittest` de la biblioteca estándar

Framework de pruebas incluido en Python basado en clases `TestCase`.

Ventajas:
- No requiere dependencias externas.

Limitaciones:
- Sintaxis más verbosa (`self.assertEqual`, `setUp`, `tearDown`) frente a pruebas funcionales concisas.

### Opción B: `pytest` como dependencia de desarrollo

Framework de pruebas con aserciones nativas de Python (`assert`), descubrimiento automático y ejecución rápida con `uv run pytest`.

Ventajas:
- Pruebas legibles y concisas organizadas por área funcional (`test_app.py`, `test_models.py`, `test_auth.py`, `test_csrf.py`, `test_incidents.py`, `test_commands.py`).
- Integración directa con `app.test_client()` y `app.test_cli_runner()` de Flask.
- Separación clara de dependencias de desarrollo en `[dependency-groups] dev` de `pyproject.toml`.

Limitaciones:
- Requiere instalar `pytest` en el entorno de desarrollo.

## 3. Criterio de evaluación

1. Aislamiento completo entre pruebas usando SQLite en memoria (`sqlite://`).
2. Cobertura de casos positivos y negativos de seguridad (401, 403, 404, 400, CSRF).
3. Rapidez y facilidad de ejecución tras cada cambio.

## 4. Decisión

Se adopta **pytest** ejecutado mediante `uv run pytest`, creando una instancia fresca de la aplicación con `create_app()` y base de datos SQLite en memoria en cada prueba.

## 5. Consecuencias

- La suite actual cuenta con **28 pruebas automatizadas** que cubren inicialización, modelos, autenticación, CSRF, permisos de incidencias/comentarios, panel administrativo y comando CLI `crear-administrador`.
- Ninguna prueba lee ni modifica `src/instance/incidencias.db`.
- Permite validar cambios de refactorización (como la optimización N+1) de forma inmediata.

## 6. Qué me haría cambiar de opinión

Si la suite creciera significativamente y surgieran diferencias de comportamiento específicas de PostgreSQL en producción, convendría complementar las pruebas unitarias con pruebas de integración contra un contenedor PostgreSQL.

## 7. Fuentes

- pytest Documentation: https://docs.pytest.org/en/stable/
- Flask Documentation — Testing Flask Applications: https://flask.palletsprojects.com/en/stable/testing/
