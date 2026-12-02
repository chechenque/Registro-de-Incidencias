# ADR-4.8 — Estrategia de despliegue público y servidor WSGI

- **Fecha:** 2026-12-01
- **Proyecto:** Registro de incidencias
- **Estado:** Aceptado (desplegado en Render)

## 1. Contexto

El servidor integrado de Flask (`flask run`) está diseñado únicamente para desarrollo local y no debe utilizarse en producción. Además, el proyecto debe publicarse en una URL pública real, sin exponer secretos en el repositorio y garantizando persistencia de datos.

## 2. Opciones consideradas

### Opción A: Servidor de desarrollo de Flask o túnel temporal (ngrok / cloudflared)

Exponer la máquina local mediante un túnel temporal.

Ventajas:
- Configuración inmediata para demostraciones puntuales.

Limitaciones:
- No constituye un despliegue público real ni permanente.
- Depende de que el equipo local permanezca encendido y no es apto para producción.

### Opción B: Servidor WSGI de producción (`Gunicorn`) + plataforma PaaS (Render / Railway / PythonAnywhere)

Servir la aplicación mediante `gunicorn wsgi:app`, gestionando `SECRET_KEY` y `DATABASE_URL` exclusivamente por variables de entorno en la plataforma de alojamiento y conectando una base de datos persistente (PostgreSQL administrado o volumen persistente).

Ventajas:
- Cumple estándares reales de despliegue para aplicaciones Flask.
- Evita almacenar secretos en Git.
- Permite reproducir la instalación a partir de `pyproject.toml` / `requirements.txt` y ejecutar el comando `flask crear-administrador` en el entorno remoto.

Limitaciones:
- Los planes gratuitos de plataformas PaaS pueden presentar tiempos de arranque en frío (*cold start*) o límites en almacenamiento efímero si no se configura una base de datos externa.

## 3. Criterio de evaluación

1. Disponibilidad mediante URL pública estable con HTTPS.
2. Manejo seguro de secretos y configuración por variables de entorno.
3. Persistencia real de usuarios, incidencias y comentarios entre reinicios.

## 4. Decisión

Se adopta **Gunicorn** como servidor WSGI apuntando a `wsgi:app` y **Render** como plataforma PaaS mediante infraestructura declarativa en `render.yaml`, con base de datos **PostgreSQL** administrada y variables de entorno (`SECRET_KEY`, `DATABASE_URL`).

- **URL pública desplegada:** https://registro-incidencias-eh0a.onrender.com

## 5. Consecuencias

- La aplicación lee `SECRET_KEY` y `DATABASE_URL` desde `os.environ` en `create_app()`, normalizando el prefijo `postgres://` / `postgresql://` a `postgresql+psycopg://` para compatibilidad con `psycopg` v3.
- El archivo `.env.example` documenta las variables requeridas sin exponer secretos en el repositorio.
- Cada `git push` a la rama conectada dispara una construcción reproducible y despliegue automático con HTTPS.

## 6. Qué me haría cambiar de opinión

Si el tráfico o los requisitos operativos exigieran control completo sobre la infraestructura, se evaluaría empaquetar la aplicación con Docker y desplegarla en un VPS o servicio de contenedores gestionados.

## 7. Fuentes

- Flask Documentation — Deploying to Production: https://flask.palletsprojects.com/en/stable/deploying/
- Gunicorn Documentation: https://docs.gunicorn.org/en/stable/
