# 🚀 Formbricks: Plataforma Open Source de Gestión de Experiencia y Encuestas

[![GitHub Repo stars](https://img.shields.io/github/stars/formbricks/formbricks?style=social)](https://github.com/formbricks/formbricks)
[![GitHub forks](https://img.shields.io/github/forks/formbricks/formbricks?style=social)](https://github.com/formbricks/formbricks)
[![Docker Pulls](https://img.shields.io/docker/pulls/formbricks/app?style=flat-square)](https://hub.docker.com/r/formbricks/app)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://github.com/formbricks/formbricks/blob/main/LICENSE)
[![Node.js Version](https://img.shields.io/badge/Node.js-%3E%3D24.0.0-green.svg)](https://nodejs.org/)
[![pnpm Version](https://img.shields.io/badge/pnpm-11.7.0-orange.svg)](https://pnpm.io/)

## 📋 Descripción general

**Formbricks** es una plataforma de encuestas y gestión de experiencia (XM) de código abierto que permite recopilar feedback de usuarios en cada punto de su recorrido. Ofrece encuestas in-app, de sitio web, por enlace y por correo electrónico, con un editor sin código, plantillas de mejores prácticas, segmentación de audiencias sin modificar el código de la aplicación y capacidades de análisis preconstruidas.

El núcleo está licenciado bajo **AGPLv3** y puede autohospedarse mediante Docker sin suscripción. Existe una edición Enterprise con funcionalidades adicionales que requieren clave de licencia.

El proyecto está construido con **TypeScript, Next.js, React, TailwindCSS, Prisma, Auth.js (Better Auth), Zod y Vitest**, y utiliza **PostgreSQL, SpiceDB, Cube.js, Redis/Valkey y servicios de correo SMTP**.

> 💡 **Alternativa autohospedable a Qualtrics** para encuestas in-app, web, por enlace y email con análisis integrado.

## ✨ Características principales

- **Editor de encuestas sin código** — Crea encuestas optimizadas para conversión con múltiples tipos de pregunta mediante un editor visual sin necesidad de programar.
- **Plantillas de mejores prácticas** — Biblioteca de plantillas listas para usar que aceleran la creación de encuestas comunes.
- **Segmentación y targeting** — Lanza encuestas a grupos de usuarios específicos sin cambiar el código de tu aplicación, usando atributos y eventos.
- **Encuestas por enlace compartible** — Genera enlaces públicos para distribuir encuestas por correo, redes sociales o cualquier canal.
- **Colaboración en equipo** — Invita a miembros de la organización a colaborar en el diseño y análisis de encuestas.
- **Integraciones nativas** — Conecta con Slack, Notion, Zapier, n8n y otros servicios mediante webhooks y OAuth.
- **Código abierto y autohospedable** — Núcleo AGPLv3 transparente, desplegable en tu infraestructura con Docker sin coste de suscripción.
- **Plataforma de insights integrada** — Analiza respuestas con dashboards preconstruidos o construye tus propios análisis sobre Cube.js.

## 📋 Requisitos del sistema

- **Node.js** ≥ 24.0.0 < 25 (versión fijada en `.nvmrc` y `package.json`)
- **pnpm** 11.7.0 (gestor de paquetes obligatorio)
- **Docker** y **Docker Compose** (para pila de desarrollo: PostgreSQL, SpiceDB, MailHog, Valkey, RustFS, Hub, Cube)
- **PostgreSQL** 15+ (base de datos principal)
- **Redis/Valkey** 7+ (caché, rate limiting, colas BullMQ)
- **Servidor SMTP** (para verificación de email, reset de contraseña, invitaciones)
- **Almacenamiento S3 compatible** (opcional, necesario para subida de archivos en entornos serverless)
- **Clave de licencia Enterprise** (opcional, para desbloquear módulos EE)

## 🐳 Instalación

### Versión Cloud (SaaS) — La forma más rápida

La forma más rápida de empezar es usar la oferta alojada en **formbricks.com** con plan gratuito generoso.

```bash
# Regístrate en:
# https://app.formbricks.com/auth/signup
# Comienza a crear encuestas sin gestionar infraestructura
```

### Autohospedado con Docker (producción)

Consulta la guía oficial de autohospedado en: https://formbricks.com/docs/self-hosting/deployment

Requiere configurar variables de entorno obligatorias y desplegar los contenedores necesarios.

### Entorno de desarrollo local

Clona el repositorio, instala dependencias y levanta la pila completa con un solo comando.

```bash
git clone https://github.com/formbricks/formbricks.git
cd formbricks
pnpm install
pnpm go
# Abre http://localhost:3000
```

> El script `pnpm go` ejecuta `pnpm db:up` (genera `.env` desde `.env.example`, crea secretos y levanta `docker-compose.dev.yml`) y luego inicia la app en modo desarrollo.

## ⚙️ Configuración

1. **Variables de entorno críticas** — Configura al menos:
   - `WEBAPP_URL`, `BETTER_AUTH_URL`
   - `ENCRYPTION_KEY` (`openssl rand -hex 32`)
   - `BETTER_AUTH_SECRET` (`openssl rand -hex 32`)
   - `CRON_SECRET` (`openssl rand -hex 32`)
   - `DATABASE_URL` (`postgresql://...`)
   - `AUTHZED_ENDPOINT`, `AUTHZED_TOKEN`, `AUTHZED_SYSTEM_KEY`, `AUTHZED_CONSISTENCY=fully_consistent`
   - `CUBEJS_API_URL`, `CUBEJS_API_SECRET`
   - `SMTP_HOST`, `SMTP_PORT`, `MAIL_FROM`, `MAIL_FROM_NAME`

2. **Desactivar email si no hay SMTP** — Establece `EMAIL_VERIFICATION_DISABLED=1` y `PASSWORD_RESET_DISABLED=1` solo si no tienes SMTP configurado.

3. **Autohospedado con Docker Compose (perfil producción)** — La documentación oficial describe el compose de producción. Debes proveer imágenes para:
   - `formbricks/app` (web), `postgres`, `spicedb`, `cube`, `valkey/redis`, `hub`, `hub-worker`, `hub-migrate`
   - Opcionalmente: `taxonomy`, `qwen/vllm` para IA

4. **Secretos fuertes** — Usa secretos robustos para: `ENCRYPTION_KEY`, `BETTER_AUTH_SECRET`, `CRON_SECRET`, `CUBEJS_API_SECRET`, `AUTHZED_TOKEN`, `TAXONOMY_SERVICE_TOKEN`, `HUB_INTERNAL_API_TOKEN`.

5. **Perfiles de IA** — Habilita `COMPOSE_PROFILES=taxonomy,qwen` si usas IA autohospedada.

6. **Autenticación y SSO empresarial** — Soporta GitHub, Google, Azure AD, OIDC genérico y SAML. Configura `*_CLIENT_ID`, `*_CLIENT_SECRET`, `*_TENANT_ID` (Azure), `OIDC_ISSUER`, `SAML_DATABASE_URL`.

7. **Asignación automática de organizaciones en SSO** — Usa `AUTH_SSO_DEFAULT_ORGANIZATION_ID` (CUID2 válido) y `AUTH_SSO_DEFAULT_ORGANIZATION_ROLE` (owner, manager, member, billing). *Role Management es feature Enterprise.*

8. **IA y taxonomía (beta)** — Habilita `AI_PROVIDER` (google, aws, azure, openai-compatible) y `AI_MODEL`. Para Qwen/vLLM local:
   ```bash
   COMPOSE_PROFILES=qwen,taxonomy
   AI_PROVIDER=openai-compatible
   AI_MODEL=qwen3-14b-awq
   AI_OPENAI_COMPATIBLE_BASE_URL=http://vllm:8000/v1
   ```

9. **Almacenamiento S3 y assets** — Define `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_REGION`, `S3_BUCKET_NAME`, `S3_ENDPOINT_URL` (para Storj, MinIO, etc.), `S3_FORCE_PATH_STYLE=1` si endpoint no es AWS. `PUBLIC_URL` permite servir rutas de cliente desde dominio distinto a `WEBAPP_URL`. `ASSET_PREFIX_URL` para servir JS/CSS desde CDN.

10. **Observabilidad y telemetría** — OpenTelemetry: `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES`, `OTEL_LOGS_ENABLED=1`. Sentry: `SENTRY_DSN`, `SENTRY_AUTH_TOKEN` (build), `SENTRY_ENVIRONMENT`. Prometheus: `PROMETHEUS_ENABLED=1`, `PROMETHEUS_EXPORTER_PORT`. Telemetría de uso: `TELEMETRY_DISABLED=1` para desactivar (ignorado si hay licencia EE).

11. **Rate limiting y seguridad** — `TRUSTED_PROXY_HOP_COUNT` (default 1) según proxies delante de la app. `RATE_LIMITING_DISABLED=1` para desactivar. `DANGEROUSLY_ALLOW_WEBHOOK_INTERNAL_URLS=1` permite webhooks a IPs privadas (riesgo SSRF). `WEBHOOK_DELIVERY_TIMEOUT_MS` (1000-30000). RECAPTCHA/Turnstile en signup. `PASSWORD_HIBP_CHECK_DISABLED=1` en redes aisladas.

## 🚀 Primeros pasos

1. **Clona el repositorio** y entra al directorio:
   ```bash
   git clone https://github.com/formbricks/formbricks.git
   cd formbricks
   ```

2. **Instala dependencias** con pnpm:
   ```bash
   pnpm install
   ```

3. **Levanta el entorno de desarrollo** (genera `.env`, crea secretos, levanta stack Docker y arranca la app):
   ```bash
   pnpm go
   ```

4. **Accede a la aplicación web** en http://localhost:3000

5. **Explora los servicios de desarrollo**:
   - API Hub: http://localhost:8080
   - Cube.js Analytics API: http://localhost:4000
   - SpiceDB gRPC: localhost:50051
   - MailHog UI: http://localhost:8025

6. **Para producción**, configura las variables de entorno obligatorias, termina TLS en un reverse proxy (nginx, Traefik, Cloudflare) y configura `TRUSTED_PROXY_HOP_COUNT` según tu topología.

## 💡 Casos de uso

- Recopilar feedback contextual dentro de aplicaciones SaaS (in-app surveys) para medir NPS, CSAT, CES o validar nuevas funcionalidades.
- Encuestas de sitio web para capturar intención de visitantes, satisfacción de checkout o investigación de mercado.
- Encuestas por enlace distribuidas por email, redes sociales o SMS para estudios puntuales o paneles de usuarios.
- Encuestas transaccionales por email tras eventos clave (compra, onboarding, soporte) con plantillas predefinidas.
- Análisis de sentimiento, emociones y taxonomía de respuestas abiertas mediante IA (proveedores Google, AWS Bedrock, Azure, OpenAI-compatible).
- Automatización de flujos con webhooks hacia Slack, Notion, Zapier, n8n o sistemas internos al recibir respuestas.
- Gestión de experiencia de empleado (eNPS, pulse surveys) en entornos corporativos con SSO (SAML, OIDC, Azure AD, Google, GitHub).
- Cumplimiento de privacidad y soberanía de datos al autohospedar en infraestructura propia bajo AGPLv3.

## 🔒 Acceso remoto seguro

Para exponer Formbricks de forma segura en producción:

- **Termina TLS** en un reverse proxy (nginx, Traefik, Cloudflare Tunnel).
- Configura `TRUSTED_PROXY_HOP_COUNT` según el número de proxies delante de la app.
- Usa `WEBAPP_URL` y `BETTER_AUTH_URL` con HTTPS.
- Considera **Cloudflare Tunnel** o **Tailscale Funnel** para acceso sin abrir puertos.
- Habilita `RATE_LIMITING_DISABLED=0` (por defecto) y configura `WEBHOOK_DELIVERY_TIMEOUT_MS`.
- Activa `RECAPTCHA`/`Turnstile` en registro para evitar abusos.

## 🛠️ Gestión y mantenimiento

### Actualización de imágenes Docker

```bash
docker compose pull
docker compose up -d
```
> Verifica notas de release en GitHub para migraciones de BD o cambios en variables de entorno.

### Migraciones de base de datos

Las migraciones Prisma se aplican automáticamente al arrancar la app web. Para entornos controlados:

```bash
docker compose run --rm web pnpm db:migrate:deploy
```

### Backfill y mantenimiento de SpiceDB

Comandos CLI para autorización (requieren `.env` cargado):

```bash
pnpm authzed:backfill   # Reescribe relaciones
pnpm authzed:outbox     # Procesa outbox
pnpm authzed:schema     # Aplica esquema
pnpm authzed:upgrade    # Migra versión
```

### Limpieza de recursos de desarrollo

```bash
pnpm db:down
# O manualmente:
docker compose -f docker-compose.dev.yml down -v
```

### Rotación de secretos

Regenera y actualiza en `.env` y gestor de secretos:
- `ENCRYPTION_KEY`, `BETTER_AUTH_SECRET`, `CRON_SECRET`
- `CUBEJS_API_SECRET`, `AUTHZED_TOKEN`
- `TAXONOMY_SERVICE_TOKEN`, `HUB_INTERNAL_API_TOKEN`

Reinicia todos los servicios tras el cambio.

### Logs y depuración

- `LOG_LEVEL=debug|info|warn|error|fatal`
- `DEBUG_SHOW_RESET_LINK=1` muestra enlaces de reset en consola del servidor
- `BULLMQ_WORKER_ENABLED=0` desactiva workers internos (usar deployment separado)
- `AUDIT_LOG_ENABLED=1` y `AUDIT_LOG_GET_USER_IP=1` activan auditoría

## 📝 Licencia

Este proyecto está licenciado bajo la **GNU Affero General Public License v3.0 (AGPL-3.0)**.

- [Licencia completa](https://github.com/formbricks/formbricks/blob/main/LICENSE)
- [Política de seguridad](https://github.com/formbricks/formbricks/blob/main/SECURITY.md)
- [Guía de contribución](https://github.com/formbricks/formbricks/blob/main/CONTRIBUTING.md)
- [Changelog / Releases](https://github.com/formbricks/formbricks/releases)

---

> 📖 **Artículo original**: [Formbricks: Plataforma Open Source de Gestión de Experiencia y Encuestas](https://genbyte.blogspot.com/2026/11/formbricks-plataforma-open-source-de.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> ☕ **Apoya el canal**: [Ko-fi](https://ko-fi.com/genbyte) | [Newsletter](https://genbyte.blogspot.com/newsletter) | [Contacto](mailto:genbyte@proton.me)