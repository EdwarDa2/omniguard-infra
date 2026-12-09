# omniguard-infra

Infraestructura contenerizada de **OmniGuard SOC** desplegada en la nube (**DigitalOcean**, `165.227.121.157`) mediante Docker Compose.

## Servicios

- **Redis (`omniguard-redis`):** Bus `network_events`, caché de métricas por dispositivo (`metrics:traffic:<sensor_id>:latest`) y soporte de sesiones.
- **PostgreSQL (`omniguard-postgres`):** Base de datos con esquemas `iam`, `assets` y `alerts`.
- **Core Backend (`omniguard-core`):** API REST en Java 21 / Spring Boot 3.2 que recibe la telemetría M2M enviada por los ejecutables Windows (`OmniGuard-SOC.exe` / `omniguard-sensor.exe`) y atiende a la consola web.
- **Analizador Python (`omniguard-analyzer`):** Detección heurística NIDS, persistencia en PostgreSQL y alertas a Discord.
- **Sincronizador NVD (`omniguard-cve-sync`):** Consulta exclusiva de la API NVD 2.0 para correlación de CVEs.
- **Frontend Web (`omniguard-frontend`):** Consola React 19 servida por Nginx en `http://165.227.121.157` (puertos 80/443) con proxy inverso hacia el backend.

## Inicio rápido

```bash
docker compose up --build
```

El worker de escaneo se inicia por separado y solo después de configurar el
endpoint interno, el token y las IP propias autorizadas:

```bash
docker compose --profile active-scan up -d --build scan-worker
```

Configura `SCAN_ALLOWED_TARGETS` como una lista de IP literales exactas. Si no
se configura, el perfil falla al iniciar. En Docker, `127.0.0.1` identifica al
contenedor del worker, no al host; configura únicamente la(s) IPv4 propia(s)
del equipo autorizado. El worker rechaza otros destinos y rangos que excedan
`SCAN_MAX_PORTS`. La orden llega por Redis Pub/Sub, por lo que no queda en cola
si el worker no está conectado.

Verificar Redis:

```bash
docker compose exec redis redis-cli ping
docker compose exec redis redis-cli SUBSCRIBE network_events
```

Detener y conservar datos de PostgreSQL:

```bash
docker compose down
```

Detener y eliminar volúmenes locales:

```bash
docker compose down -v
```

## PostgreSQL

El contenedor crea los esquemas `iam`, `assets` y `alerts` al inicializar por
primera vez el volumen `postgres-data`.

Variables requeridas en `.env`:

- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_PORT`

No publiques el puerto PostgreSQL fuera del servidor de despliegue.

## Sincronización NVD

El servicio `cve-sync` consulta la API NVD 2.0 únicamente para los CPE registrados
en `assets.services.cpe_name`.

Variables requeridas o opcionales:

- `NVD_API_KEY`: opcional, aumenta el límite de consultas.
- `NVD_BASE_URL`: endpoint NVD 2.0.
- `CVE_SYNC_INTERVAL_SECONDS`: intervalo de sincronización.

El cruce exacto requiere que el activo registre `cpe_name` y, opcionalmente,
`product_version`. El proyecto no usa otra fuente CVE.

## Persistencia del analizador

El analizador guarda en PostgreSQL:

- Activos origen y destino detectados en `assets.network_assets`.
- Servicios destino en `assets.services`.
- Alertas MEDIUM y HIGH en `alerts.events`.

PostgreSQL debe ser saludable antes de iniciar el analizador. Si la base está
temporalmente fuera, el analizador registrará el error y seguirá escuchando Redis.

## Estado actual del despliegue

- La plataforma completa (PostgreSQL, Redis, Core Java, Analizador Python, `cve-sync` y Frontend Nginx) se encuentra desplegada y operando en **DigitalOcean (`165.227.121.157`)** mediante `docker-compose.cloud.yml`.
- Los sensores en equipos Windows se distribuyen mediante el instalador `OmniGuard-SOC-Setup.exe`, que ejecuta el lanzador `OmniGuard-SOC.exe` y el sensor `omniguard-sensor.exe` comunicándose directamente por HTTP/HTTPS con el backend en DigitalOcean.
- Los esquemas `iam`, `assets` y `alerts` operan en PostgreSQL 16 con migraciones Flyway.
- El Core Java implementa Arquitectura Hexagonal, autenticación PASETO v4 en cookies `HttpOnly`, Argon2id, RBAC, Rate Limiting con Bucket4j y Server-Sent Events (SSE).
- El Frontend React 19 + Nginx expone la consola SOC en `http://165.227.121.157` sin exponer Redis ni PostgreSQL al exterior.
