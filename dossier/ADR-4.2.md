# ADR-4.2 — Selección del framework web principal

- **Fecha:** 2026-11-30
- **Proyecto:** Registro de incidencias

## 1. Contexto

El proyecto requiere desarrollar una aplicación web con renderizado de plantillas en servidor, autenticación de usuarios, control de acceso por roles, formularios validados y persistencia relacional. Se necesita un framework de Python que permita mantener una arquitectura clara, auditable y adecuada al alcance del sistema.

## 2. Opciones consideradas

### Opción A: Flask

Microframework web de Python basado en Werkzeug y Jinja2. Permite incorporar únicamente las extensiones necesarias para el proyecto.

Ventajas:
- Curva de aprendizaje directa y control explícito sobre cada componente (ORM, autenticación, formularios, rutas).
- Facilidad para aplicar patrones como Application Factory y Blueprints sin estructura rígida impuesta.
- Ecosistema maduro de extensiones oficiales y comunitarias (`Flask-SQLAlchemy`, `Flask-Login`, `Flask-WTF`).

Limitaciones:
- No incluye panel administrativo, ORM ni autenticación de serie; requiere integrar y configurar cada pieza manualmente.
- Exige disciplina arquitectónica para mantener el código organizado conforme crece.

### Opción B: Django

Framework monolítico con enfoque *batteries-included* que provee ORM, autenticación, migraciones y panel de administración integrados.

Ventajas:
- Incluye gran parte de la infraestructura de seguridad y administración lista para usar.
- Convenciones estrictas que aceleran proyectos grandes.

Limitaciones:
- Mayor sobrecarga conceptual y estructural para una aplicación de alcance acotado.
- Oculta detalles de implementación que en este proyecto conviene construir y auditar explícitamente (como la separación de roles y el control de acceso por ruta).

### Opción C: FastAPI

Framework moderno orientado principalmente a APIs REST/JSON asíncronas con validación mediante Pydantic.

Ventajas:
- Excelente rendimiento y documentación OpenAPI automática.
- Tipado estricto en entrada y salida.

Limitaciones:
- Su foco principal son APIs, no aplicaciones tradicionales con plantillas HTML renderizadas en servidor, sesiones basadas en cookies y formularios con protección CSRF.

## 3. Criterio de evaluación

1. Adecuación a una aplicación web con plantillas Jinja2 y sesiones de servidor.
2. Claridad para implementar y auditar seguridad, autenticación y autorización.
3. Simplicidad de configuración, pruebas y despliegue.

## 4. Decisión

Se elige **Flask** como framework web principal del proyecto Registro de incidencias.

Permite construir de manera explícita cada capa de la aplicación (modelos, formularios, rutas, permisos y comandos CLI) y probarla de forma aislada mediante `app.test_client()`.

## 5. Consecuencias

- Las capacidades adicionales se integran mediante extensiones específicas (`Flask-SQLAlchemy`, `Flask-Login`, `Flask-WTF`).
- La configuración de seguridad (CSRF, manejo de errores, protección de rutas) es responsabilidad explícita del código del proyecto.
- El renderizado de vistas se realiza mediante plantillas Jinja2 con herencia a partir de `base.html`.

## 6. Qué me haría cambiar de opinión

Reconsideraría esta decisión si el sistema evolucionara hacia una arquitectura desacoplada con frontend SPA y múltiples microservicios (donde FastAPI sería más adecuado) o si requiriera un ecosistema corporativo extenso con administración automática de decenas de modelos (donde Django reduciría código repetitivo).

## 7. Fuentes

- Flask Documentation — Quickstart & Design Decisions: https://flask.palletsprojects.com/en/stable/
- Flask — Web Security: https://flask.palletsprojects.com/en/stable/web-security/
