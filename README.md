# Registro de Incidencias

Aplicación web desarrollada en Python y Flask para el registro, consulta, seguimiento por comentarios y administración de incidencias con control de acceso basado en roles.

- **URL pública en producción (Render):** https://registro-incidencias-eh0a.onrender.com
- **Video de defensa (5 min):** https://youtu.be/havZX3XVVfI

---

## 1. Descripción general y problema que resuelve

Un proceso de reporte de incidencias sin seguimiento centralizado dificulta conocer el estado actual de cada caso, conservar el historial de comunicaciones y controlar quién puede consultar o modificar cada registro.

**Registro de Incidencias** centraliza este flujo en una aplicación web con autenticación, validación de formularios en servidor, protección CSRF y separación estricta de permisos entre usuarios **reportantes** y **administradores**.

## 2. Objetivos

- Permitir el registro e inicio de sesión seguro de usuarios.
- Facilitar la creación, consulta y seguimiento de incidencias con prioridad y estado.
- Mantener un historial ordenado de comentarios vinculados a cada incidencia y autor.
- Garantizar la autorización por roles en el servidor y la protección contra CSRF.
- Contar con una suite de pruebas automatizadas reproducible y documentación arquitectónica completa.

## 3. Funcionalidades

### Reportante
- Registro de cuenta e inicio/cierre de sesión.
- Registro de nuevas incidencias (título, descripción, prioridad).
- Consulta exclusiva de sus propias incidencias y su estado actual.
- Publicación de comentarios de seguimiento en sus propios reportes.

### Administrador
- Acceso al panel de administración (`/administracion`) con indicadores por estado (`abierta`, `en_proceso`, `resuelta`, `cerrada`).
- Consulta de todas las incidencias registradas en el sistema.
- Actualización del estado de cualquier incidencia.
- Participación en el historial de comentarios.
- Creación de cuentas administrativas únicamente desde la CLI (`flask crear-administrador`).

## 4. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python 3.12+ | Lenguaje principal |
| Flask | Framework web (Application Factory + Blueprints) |
| Flask-SQLAlchemy (SQLAlchemy 2.0) | ORM y persistencia relacional |
| Flask-Login | Gestión de sesiones y autenticación |
| Flask-WTF / WTForms | Formularios, validación y protección CSRF |
| SQLite | Base de datos de desarrollo y pruebas en memoria |
| pytest | Pruebas automatizadas |
| uv | Gestión reproducible de dependencias (`pyproject.toml` + `uv.lock`) |

## 5. Arquitectura y estructura de directorios

La aplicación sigue el patrón **Application Factory** (`create_app`) con separación de responsabilidades:

```text
Registro-de-Incidencias/
├── wsgi.py                              # Punto de entrada WSGI y autodescubrimiento Flask CLI
├── pyproject.toml                       # Configuración del proyecto y dependencias
├── uv.lock                              # Archivo de bloqueo reproducible
├── .env.example                         # Plantilla de variables de entorno
├── render.yaml                          # Configuración de despliegue automático en Render
├── protocol.md                          # Protocolo y alcance del proyecto
├── fuentes.md                           # Bitácora consolidada de 15 fuentes (11 primarias)
├── autocritica.md                       # Reflexión y evaluación crítica del proyecto
├── sources-4.1.md                       # Fuentes del experimento de dependencias
├── sources-problem.md                   # Fuentes del planteamiento y seguridad
├── dossier/
│   └── ADR-4.1.md ... ADR-4.8.md, ADR-9.md  # 9 registros de decisiones arquitectónicas
├── spike-4.1/                           # Evidencias experimentales de reproducibilidad
├── src/registro_incidencias/
│   ├── __init__.py                      # Factory create_app(), errorhandlers y main()
│   ├── extensions.py                    # Instancias de db, login_manager y csrf
│   ├── models.py                        # Modelos Usuario, Incidencia y Comentario
│   ├── forms.py                         # Formularios WTForms y validadores
│   ├── routes.py                        # Blueprint main, control de acceso y selectinload
│   ├── commands.py                      # Comando CLI crear-administrador
│   ├── static/css/styles.css            # Estilos de la interfaz
│   └── templates/                       # Plantillas Jinja2 con herencia desde base.html
└── tests/
    ├── test_app.py                      # Inicialización y rutas base
    ├── test_auth.py                     # Registro, login, logout y sesiones
    ├── test_commands.py                 # Pruebas del comando CLI crear-administrador
    ├── test_csrf.py                     # Verificación de protección CSRF
    ├── test_incidents.py                # Permisos, incidencias, comentarios y panel admin
    └── test_models.py                   # Modelos, relaciones y hashing de contraseñas
```

## 6. Requisitos e instalación local

### Requisitos
- Python 3.12 o superior (probado en Python 3.12.14).
- [`uv`](https://docs.astral.sh/uv/) instalado.

### Instalación desde un entorno limpio

```bash
git clone <URL_DEL_REPOSITORIO>
cd Registro-de-Incidencias
uv sync
```

### Variables de entorno

Copia `.env.example` a `.env` (opcional en desarrollo local; obligatorio configurar en producción):

```bash
cp .env.example .env
```

Variables soportadas:
- `SECRET_KEY`: clave secreta para firmar cookies de sesión y tokens CSRF.
- `DATABASE_URL`: URI de conexión SQLAlchemy (por defecto usa SQLite en `instance/incidencias.db`).

## 7. Ejecución local

Iniciar el servidor de desarrollo:

```bash
uv run flask run
```

También se puede iniciar mediante el script del paquete:

```bash
uv run registro-incidencias
```

La aplicación estará disponible en `http://127.0.0.1:5000`.

## 8. Creación del usuario administrador

Por seguridad, el formulario público `/registro` siempre crea usuarios con rol `reportante`. Para crear una cuenta con rol `administrador`, ejecuta:

```bash
uv run flask crear-administrador
```

El comando solicitará nombre completo, correo electrónico y una contraseña de al menos 12 caracteres.

## 9. Ejecución de pruebas

Ejecutar toda la suite de pruebas (28 pruebas automatizadas aisladas con SQLite en memoria):

```bash
uv run pytest
```

Verificar compilación sintáctica de todo el código:

```bash
uv run python -m compileall -q src tests
```

## 10. Seguridad implementada

- **Contraseñas:** almacenadas mediante hash seguro con `werkzeug.security` y longitud mínima de 12 caracteres.
- **Protección CSRF:** habilitada globalmente con `Flask-WTF` en todos los formularios `POST`, incluido `POST /logout`.
- **Autorización en servidor:** verificación de propiedad y rol en cada ruta protegida (respuestas `302` para no autenticados y `403` para accesos no autorizados).
- **Consultas eficientes:** uso de `selectinload` en listados y vistas de detalle para evitar consultas N+1.
- **Manejo de errores:** páginas personalizadas para códigos HTTP `403`, `404` y `500`.

## 11. Despliegue

La aplicación está desplegada en **Render** mediante [`render.yaml`](render.yaml), ejecutando `gunicorn wsgi:app` con base de datos PostgreSQL persistente y variables de entorno (`SECRET_KEY`, `DATABASE_URL`).

- **URL pública:** https://registro-incidencias-eh0a.onrender.com

## 12. Documentación y referencias

- Protocolo del proyecto: [`protocol.md`](protocol.md)
- Decisiones arquitectónicas (ADR 4.1 – 4.8 y ADR 9): [`dossier/`](dossier/)
- Bitácora de fuentes (15 referencias, 11 primarias): [`fuentes.md`](fuentes.md)
- Autocrítica del proyecto: [`autocritica.md`](autocritica.md)
