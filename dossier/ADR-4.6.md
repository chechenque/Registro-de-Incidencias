# ADR-4.6 — Validación de formularios y protección CSRF con Flask-WTF

- **Fecha:** 2026-11-30
- **Proyecto:** Registro de incidencias

## 1. Contexto

Todas las operaciones que modifican estado en la aplicación (registro, inicio y cierre de sesión, creación de incidencias, publicación de comentarios y actualización de estado) se realizan mediante formularios HTTP `POST`. Se requiere validar estrictamente los datos recibidos en el servidor y mitigar ataques Cross-Site Request Forgery (CSRF).

## 2. Opciones consideradas

### Opción A: Validación manual con `request.form` y tokens CSRF propios

Leer campos directamente de `request.form` y programar manualmente validadores y generación/verificación de tokens CSRF.

Ventajas:
- Cero dependencias adicionales.

Limitaciones:
- Alto riesgo de omitir validaciones o introducir fallos de seguridad en la verificación de tokens.
- Código repetitivo en cada ruta y plantilla.

### Opción B: Flask-WTF + WTForms + `email-validator`

Definir clases de formulario tipadas en `forms.py` con validadores declarativos (`DataRequired`, `Email`, `EqualTo`, `Length`, `SelectField`) y habilitar `CSRFProtect` globalmente en la aplicación.

Ventajas:
- Protección CSRF automática en todas las peticiones que modifican estado, incluido `POST /logout` mediante `csrf_token()`.
- Validación centralizada en servidor independiente de los atributos HTML del navegador.
- Mensajes de error estructurados por campo, fáciles de renderizar en Jinja2.

Limitaciones:
- Requiere incluir `{{ form.hidden_tag() }}` o `csrf_token()` en cada formulario `POST`.

## 3. Criterio de evaluación

1. Cobertura sistemática contra ataques CSRF en toda operación de escritura.
2. Validación consistente de longitudes, formatos de correo y opciones permitidas en servidor.
3. Facilidad de verificación mediante pruebas automatizadas.

## 4. Decisión

Se adopta **Flask-WTF** con `CSRFProtect` habilitado de forma global y formularios declarativos de **WTForms** (`RegistroForm`, `LoginForm`, `IncidenciaForm`, `ComentarioForm`, `EstadoIncidenciaForm`).

## 5. Consecuencias

- Ninguna solicitud `POST` sin token CSRF válido es aceptada cuando `WTF_CSRF_ENABLED` está activo (comportamiento por defecto).
- Existen pruebas dedicadas en `tests/test_csrf.py` que verifican el rechazo de peticiones sin token válido.
- Las opciones de prioridad y estado se validan estrictamente contra listas cerradas definidas en servidor.

## 6. Qué me haría cambiar de opinión

Si la aplicación migrara a un esquema puramente JSON/API sin cookies de sesión, la validación pasaría a librerías orientadas a esquemas JSON como Pydantic o Marshmallow.

## 7. Fuentes

- OWASP — Cross-Site Request Forgery Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- Flask-WTF Documentation — CSRF Protection: https://flask-wtf.readthedocs.io/en/stable/csrf.html
