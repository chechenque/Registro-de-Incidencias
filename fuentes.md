# Registro consolidado de fuentes

- **Proyecto:** Registro de incidencias
- **Última actualización:** 2026-11-30
- **Resumen cuantitativo:** 15 fuentes documentadas (11 fuentes primarias oficiales y 4 fuentes secundarias / guías técnicas).

Este documento consolida las fuentes de `sources-4.1.md`, `sources-problem.md` y las referencias técnicas que respaldan las decisiones arquitectónicas (`dossier/ADR-4.1.md` a `dossier/ADR-4.9.md`).

---

## Fuentes primarias (documentación oficial de tecnologías y estándares)

### 1. Python — `venv`
- **URL:** https://docs.python.org/3/library/venv.html
- **Clasificación:** Fuente primaria (documentación oficial de Python).
- **Aporte:** Describe la creación y aislamiento de entornos virtuales de Python.
- **Aplicación al proyecto:** Base de la Opción A en el experimento de reproducibilidad (`ADR-4.1`).

### 2. pip — `pip freeze`
- **URL:** https://pip.pypa.io/en/stable/cli/pip_freeze/
- **Clasificación:** Fuente primaria (documentación oficial de PyPA/pip).
- **Aporte:** Documenta la exportación de dependencias instaladas a `requirements.txt`.
- **Aplicación al proyecto:** Referencia para capturar el estado del entorno en `spike-4.1` (`ADR-4.1`).

### 3. Astral `uv` — Projects
- **URL:** https://docs.astral.sh/uv/concepts/projects/
- **Clasificación:** Fuente primaria (documentación oficial de `uv`).
- **Aporte:** Explica la gestión integrada de `pyproject.toml` y el archivo de bloqueo `uv.lock`.
- **Aplicación al proyecto:** Fundamenta la elección de `uv` como gestor de dependencias (`ADR-4.1`).

### 4. Astral `uv` — Locking and syncing
- **URL:** https://docs.astral.sh/uv/concepts/projects/sync/
- **Clasificación:** Fuente primaria (documentación oficial de `uv`).
- **Aporte:** Detalla cómo sincronizar de forma reproducible el entorno virtual a partir de `uv.lock`.
- **Aplicación al proyecto:** Define el flujo `uv sync` para reconstruir el proyecto en cualquier máquina (`ADR-4.1`).

### 5. Flask — Web Security
- **URL:** https://flask.palletsprojects.com/en/stable/web-security/
- **Clasificación:** Fuente primaria (documentación oficial de Flask).
- **Aporte:** Presenta prácticas de seguridad en cookies, sesiones, encabezados y contenido generado.
- **Aplicación al proyecto:** Guía la configuración de seguridad y el uso de plantillas Jinja2 con auto-escape (`ADR-4.2`, `ADR-4.5`).

### 6. Flask — Application Factories & Blueprints
- **URL:** https://flask.palletsprojects.com/en/stable/patterns/appfactories/
- **Clasificación:** Fuente primaria (documentación oficial de Flask).
- **Aporte:** Documenta el patrón `create_app()` para desacoplar configuración, extensiones y pruebas.
- **Aplicación al proyecto:** Estructura `src/registro_incidencias/__init__.py`, `extensions.py` y `routes.py` (`ADR-4.3`).

### 7. SQLAlchemy 2.0 — Relationship Loading Techniques
- **URL:** https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html
- **Clasificación:** Fuente primaria (documentación oficial de SQLAlchemy).
- **Aporte:** Explica la carga perezosa (*lazy loading*), el problema N+1 y estrategias de carga anticipada como `selectinload`.
- **Aplicación al proyecto:** Respalda la optimización de consultas en `listar_incidencias`, `obtener_incidencia_autorizada` y `panel_administracion` (`ADR-4.4`).

### 8. Werkzeug — Security Helpers
- **URL:** https://werkzeug.palletsprojects.com/en/stable/utils/#module-werkzeug.security
- **Clasificación:** Fuente primaria (documentación oficial de Werkzeug).
- **Aporte:** Documenta `generate_password_hash` y `check_password_hash` para almacenamiento seguro de contraseñas.
- **Aplicación al proyecto:** Implementación de credenciales en el modelo `Usuario` (`ADR-4.5`).

### 9. Flask-WTF — CSRF Protection
- **URL:** https://flask-wtf.readthedocs.io/en/stable/csrf.html
- **Clasificación:** Fuente primaria (documentación oficial de Flask-WTF).
- **Aporte:** Detalla la integración de `CSRFProtect`, tokens ocultos en formularios y validación en peticiones `POST`.
- **Aplicación al proyecto:** Protección global CSRF y formularios en `forms.py` y `tests/test_csrf.py` (`ADR-4.6`).

### 10. pytest — Documentation
- **URL:** https://docs.pytest.org/en/stable/
- **Clasificación:** Fuente primaria (documentación oficial de pytest).
- **Aporte:** Documenta la escritura, aislamiento y ejecución de suites de pruebas en Python.
- **Aplicación al proyecto:** Suite de 28 pruebas automatizadas en `tests/` (`ADR-4.7`).

### 11. Flask — Deploying to Production & Gunicorn
- **URL:** https://flask.palletsprojects.com/en/stable/deploying/
- **Clasificación:** Fuente primaria (documentación oficial de Flask).
- **Aporte:** Explica por qué no usar el servidor de desarrollo en producción y cómo exponer `wsgi:app` con un servidor WSGI como Gunicorn.
- **Aplicación al proyecto:** Diseño de `wsgi.py` y estrategia de despliegue público (`ADR-4.8`).

---

## Fuentes secundarias y guías técnicas de referencia

### 12. Atlassian — Incident Management Handbook
- **URL:** https://www.atlassian.com/incident-management/handbook
- **Clasificación:** Fuente secundaria (guía técnica de industria).
- **Aporte:** Describe el ciclo de vida de incidencias, registro centralizado, seguimiento y estados.
- **Aplicación al proyecto:** Fundamenta el modelo conceptual de `Incidencia` y su flujo de estados (`protocol.md`).

### 13. GitHub Docs — About issues
- **URL:** https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues
- **Clasificación:** Fuente secundaria (documentación de producto de referencia).
- **Aporte:** Ejemplifica cómo estructurar reportes y conversaciones asociadas mediante comentarios.
- **Aplicación al proyecto:** Orienta la relación `Incidencia -> Comentario` y la vista de detalle (`protocol.md`).

### 14. OWASP — Authorization Cheat Sheet
- **URL:** https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- **Clasificación:** Fuente secundaria (guía de seguridad OWASP).
- **Aporte:** Establece principios de mínimo privilegio, denegación por defecto y verificación en servidor.
- **Aplicación al proyecto:** Sustenta el control de acceso por roles (`reportante` vs `administrador`) y respuestas `403` (`ADR-4.9`).

### 15. OWASP — Cross-Site Request Forgery Prevention Cheat Sheet
- **URL:** https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- **Clasificación:** Fuente secundaria (guía de seguridad OWASP).
- **Aporte:** Explica el vector de ataque CSRF y el patrón de tokens sincronizados en formularios que alteran estado.
- **Aplicación al proyecto:** Justifica la obligatoriedad de tokens CSRF en formularios de autenticación, incidencias, comentarios y cierre de sesión (`ADR-4.6`).
