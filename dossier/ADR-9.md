# ADR-4.9 — Modelo de autorización y control de acceso por roles en servidor

- **Fecha:** 2026-11-30
- **Proyecto:** Registro de incidencias

## 1. Contexto

El sistema opera con dos roles: `reportante` y `administrador`. Un reportante solo debe poder ver y comentar sus propias incidencias, mientras que un administrador puede consultar todas las incidencias, acceder al panel de administración y actualizar estados. Ocultar enlaces o botones en las plantillas HTML no protege contra solicitudes HTTP directas.

## 2. Opciones consideradas

### Opción A: Control basado únicamente en interfaz (plantillas Jinja2)

Ocultar enlaces administrativos y botones de cambio de estado en HTML según el rol.

Ventajas:
- Implementación trivial en vistas.

Limitaciones:
- Vulnerable a acceso directo por URL o peticiones `POST` manipuladas (Broken Access Control).

### Opción B: Control de acceso por roles (RBAC) aplicado en servidor con denegación por defecto

Cada ruta sensible valida autenticación (`@login_required`) y autorización explícita en servidor:
- El registro público (`/registro`) asigna siempre `rol="reportante"`, ignorando cualquier intento de escalamiento.
- Las cuentas administrativas solo se crean mediante el comando CLI `flask crear-administrador`.
- `listar_incidencias` filtra por `reportante_id == current_user.id` para no administradores.
- `obtener_incidencia_autorizada` devuelve `403 Forbidden` si un reportante intenta acceder o comentar una incidencia ajena.
- `actualizar_estado_incidencia` y `panel_administracion` exigen `current_user.es_administrador()` y devuelven `403 Forbidden` en caso contrario.

Ventajas:
- Cumple el principio de denegación por defecto y verificación en servidor recomendado por OWASP.
- Comprobable de forma automatizada mediante pruebas HTTP.

Limitaciones:
- Requiere mantener sincronizadas las verificaciones en cada nueva ruta que se agregue al sistema.

## 3. Criterio de evaluación

1. Prevención de escalamiento de privilegios en el registro público.
2. Aislamiento estricto entre incidencias de distintos reportantes.
3. Verificación automatizada de respuestas `302` (no autenticado) y `403` (no autorizado).

## 4. Decisión

Se implementa **control de acceso por roles (RBAC) verificado en servidor** en todas las rutas protegidas, complementado con el ajuste visual en plantillas únicamente como apoyo de usabilidad.

## 5. Consecuencias

- Las reglas de autorización están cubiertas por pruebas en `tests/test_incidents.py` y `tests/test_auth.py`.
- Los errores `403` y `404` se presentan mediante una plantilla dedicada (`error.html`) manteniendo el código de estado HTTP correcto.
- No existe ninguna ruta web pública capaz de crear o promover administradores.

## 6. Qué me haría cambiar de opinión

Si el sistema incorporara múltiples roles intermedios (por ejemplo, técnico de soporte, supervisor y auditor) con permisos granulares por acción, convendría migrar de verificaciones por rol booleano (`es_administrador()`) a una matriz explícita de permisos por recurso.

## 7. Fuentes

- OWASP — Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- Flask Documentation — View Decorators: https://flask.palletsprojects.com/en/stable/patterns/viewdecorators/
