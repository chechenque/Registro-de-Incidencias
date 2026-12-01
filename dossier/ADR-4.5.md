# ADR-4.5 — Autenticación y gestión de sesiones con Flask-Login y Werkzeug

- **Fecha:** 2026-11-30
- **Proyecto:** Registro de incidencias


## 1. Contexto

La aplicación necesita identificar usuarios mediante correo electrónico y contraseña, mantener sesiones activas entre peticiones HTTP y proteger contraseñas en reposo. Al tratarse de una aplicación web renderizada en servidor con formularios HTML, la gestión de sesiones debe integrarse de forma natural con cookies y redirecciones.

## 2. Opciones consideradas

### Opción A: Sesiones firmadas en servidor con `Flask-Login` + hashing de `Werkzeug`

`Flask-Login` administra la sesión del usuario mediante la cookie de sesión firmada de Flask y expone `current_user` y el decorador `@login_required`. Las contraseñas se almacenan como hash con `werkzeug.security.generate_password_hash` y se verifican con `check_password_hash`.

Ventajas:
- Integración nativa con vistas HTML, redirecciones automáticas a `/login` y plantillas Jinja2.
- No almacena contraseñas en texto plano; utiliza funciones de derivación seguras con salt automático.
- Permite cierre de sesión explícito mediante solicitud `POST /logout` protegida con CSRF.

Limitaciones:
- Depende de la confidencialidad de `SECRET_KEY` para firmar cookies de sesión.

### Opción B: Tokens JWT en `localStorage` o encabezados `Authorization`

Autenticación sin estado pensada para clientes SPA o aplicaciones móviles.

Ventajas:
- Útil para APIs consumidas por múltiples clientes independientes.

Limitaciones:
- Innecesariamente complejo para una aplicación renderizada en servidor con Jinja2.
- Dificulta la revocación inmediata de sesiones y expone tokens si se almacenan en `localStorage`.

## 3. Criterio de evaluación

1. Seguridad en el almacenamiento de credenciales.
2. Sencillez y robustez en el ciclo de vida de sesión (`login`, `logout`, rutas protegidas).
3. Compatibilidad con formularios HTML y pruebas con `test_client()`.

## 4. Decisión

Se utiliza **Flask-Login** para gestión de sesiones de usuario y **Werkzeug (`generate_password_hash` / `check_password_hash`)** para el manejo de contraseñas, exigiendo una longitud mínima de 12 caracteres tanto en registro web como en el comando administrativo CLI.

## 5. Consecuencias

- El correo electrónico se normaliza (`strip().lower()`) antes de guardar o consultar para evitar duplicados por mayúsculas o espacios.
- En caso de fallo de autenticación se devuelve un mensaje genérico (`"Correo o contraseña incorrectos."`) con código HTTP 401, sin revelar si el correo existe.
- En producción es obligatorio configurar una `SECRET_KEY` robusta mediante variable de entorno.

## 6. Qué me haría cambiar de opinión

Si en el futuro se añadiera una aplicación móvil nativa o un frontend desacoplado, sería necesario introducir un esquema complementario de autenticación basada en tokens (como OAuth2 o JWT de corta duración).

## 7. Fuentes

- Flask-Login Documentation: https://flask-login.readthedocs.io/en/latest/
- Werkzeug Documentation — Security Helpers: https://werkzeug.palletsprojects.com/en/stable/utils/#module-werkzeug.security
