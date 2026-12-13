# media-server

Stack multimedia autohospedado con Docker Compose para:
- Streaming (Jellyfin)
- Biblioteca de libros (Calibre Web)
- Gestion de fotos y videos (Immich)
- Sincronizacion bidireccional con OneDrive (rclone bisync)
- Reverse proxy HTTPS con certificados Let's Encrypt (SWAG + DuckDNS)
- VPN (WireGuard) y navegador aislado por VPN (Kasm Chrome)

## Arquitectura

Servicios incluidos en [docker/docker-compose.yml](docker/docker-compose.yml):
- `swag`: Nginx reverse proxy + SSL automatico.
- `rclone-sync`: sincroniza `pelis`, `musica`, `fotos` y `calibre-biblioteca` con OneDrive.
- `jellyfin`: servidor multimedia.
- `calibre-web`: interfaz web para biblioteca Calibre.
- `immich-server`: servidor principal de Immich.
- `immich-machine-learning`: modelos ML para Immich.
- `immich-redis`: cache/cola para Immich.
- `immich-postgres`: base de datos PostgreSQL con `pgvecto-rs`.
- `wireguard`: servidor VPN.
- `navegador`: navegador Chrome (Kasm) con `network_mode: service:wireguard`.
- `cv-manager-bcn`: gestor de CVs y candidaturas.
- `portatiles-manager`: comparador de portatiles y precios.
- `apps-gateway`: portal Nginx que incrusta ambas aplicaciones.

## Caracteristicas principales

- HTTPS automatico con Let's Encrypt mediante SWAG.
- Soporte de subdominios DuckDNS para cada app.
- Proxy-confs versionados en git:
  - [docker/swag/nginx/proxy-confs/jellyfin.subdomain.conf](docker/swag/nginx/proxy-confs/jellyfin.subdomain.conf)
  - [docker/swag/nginx/proxy-confs/calibre-web.subdomain.conf](docker/swag/nginx/proxy-confs/calibre-web.subdomain.conf)
  - [docker/swag/nginx/proxy-confs/immich-server.subdomain.conf](docker/swag/nginx/proxy-confs/immich-server.subdomain.conf)
  - [docker/swag/nginx/proxy-confs/navegador-vpn.subdomain.conf](docker/swag/nginx/proxy-confs/navegador-vpn.subdomain.conf)
  - [docker/swag/nginx/proxy-confs/cv-manager-bcn.subdomain.conf](docker/swag/nginx/proxy-confs/cv-manager-bcn.subdomain.conf): `kamikix-web.duckdns.org` hacia el portal de aplicaciones.
- Sincronizacion rclone con estrategia robusta:
  - Primera ejecucion con `--resync`.
  - Ejecuciones periodicas (`SYNC_INTERVAL`).
  - Recuperacion automatica de errores con resync.
  - Limpieza de locks de bisync.
- Persistencia por volumenes Docker para configuraciones y BD.
- Librerias multimedia locales fuera de git (`pelis/`, `musica/`, `fotos/`, `calibre-biblioteca/`).

## Estructura del repo

```text
media-server/
  .gitignore
  README.md
  calibre-biblioteca/
  fotos/
  musica/
  pelis/
  docker/
    .env
    docker-compose.yml
    apps-gateway/
      Dockerfile
      index.html
      nginx.conf
    cv-manager-bcn/
    portatiles-manager/
    rclone/
      rclone.conf
      sync.sh
    swag/
      nginx/
        proxy-confs/
          calibre-web.subdomain.conf
          immich-server.subdomain.conf
          jellyfin.subdomain.conf
          navegador-vpn.subdomain.conf
          cv-manager-bcn.subdomain.conf
```

## Requisitos

- Debian/Ubuntu recomendado.
- Docker Engine + Docker Compose plugin.
- Dominio DuckDNS configurado (si usas acceso externo con SWAG).
- Puertos abiertos en router/firewall (al menos 80, 443, 51820/udp).

## Instalacion rapida (Debian)

1. Instalar Docker:

```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-plugin git
sudo usermod -aG docker $USER
newgrp docker
```

2. Clonar en `/opt` y ajustar permisos:

```bash
sudo mkdir -p /opt/media-server
sudo chown -R $USER:$USER /opt/media-server
git clone https://github.com/kamikix-2/media-server.git /opt/media-server
```

3. Revisar variables en [docker/.env](docker/.env):
- Rutas locales (`PELIS_DIR`, `MUSICA_DIR`, `FOTOS_DIR`, `CALIBRE_DIR`)
- DuckDNS (`SWAG_SUBDOMAIN`, `DUCKDNS_TOKEN`)
- SSL (`SWAG_EMAIL`, `SWAG_VALIDATION`, `SWAG_CERTPROVIDER`)
- Immich (`IMMICH_DB_PASSWORD`)
- CV Manager (`CV_MANAGER_USERNAME`, `CV_MANAGER_PASSWORD`); define unique credentials and keep them only in `docker/.env`.
- WireGuard (`WIREGUARD_*`)

Add the CV Manager credentials to `docker/.env`; Compose refuses to start the service if either is missing:

```dotenv
CV_MANAGER_USERNAME=your_private_username
CV_MANAGER_PASSWORD=replace_with_a_long_unique_password
```

Use the app through the HTTPS SWAG domain. The app asks for these credentials again after a page reload; it does not persist them in browser storage.

CV Manager stores its shared state in the `cv_manager_state` table inside Immich's `immich` PostgreSQL database. On the first authenticated visit, existing browser data is migrated; records from other browsers are merged by ID without replacing records already in PostgreSQL. The old browser database is removed after the server confirms the migration.

4. Crear carpetas de datos si no existen:

```bash
mkdir -p /opt/media-server/pelis \
         /opt/media-server/musica \
         /opt/media-server/fotos \
         /opt/media-server/calibre-biblioteca
```

5. Levantar el stack:

```bash
cd /opt/media-server
docker compose -f docker/docker-compose.yml --env-file docker/.env up -d
```

6. Verificar:

```bash
docker compose -f docker/docker-compose.yml --env-file docker/.env ps
docker compose -f docker/docker-compose.yml --env-file docker/.env logs -f --tail=100
```

## Arranque automatico al reiniciar (systemd)

Para que Debian ejecute `docker compose up -d` automaticamente al iniciar:

0. Asegurar que el usuario `kamikix` existe, tiene acceso a Docker y permiso sobre el proyecto:

```bash
sudo usermod -aG docker kamikix
sudo chown -R kamikix:kamikix /opt/media-server
```

La unidad incluida en este repo ya esta configurada para ejecutarse con `User=kamikix`.

1. Copiar la unidad incluida en el repo:

```bash
sudo cp /opt/media-server/docker/systemd/media-server.service /etc/systemd/system/media-server.service
```

2. Recargar `systemd`, habilitar y arrancar:

```bash
sudo systemctl daemon-reload
sudo systemctl enable media-server.service
sudo systemctl start media-server.service
```

3. Verificar estado:

```bash
sudo systemctl status media-server.service
docker compose -f /opt/media-server/docker/docker-compose.yml --env-file /opt/media-server/docker/.env ps
```

4. Probar reinicio del host:

```bash
sudo reboot
```

5. Al volver, comprobar que todo levanto:

```bash
sudo systemctl status media-server.service
docker compose -f /opt/media-server/docker/docker-compose.yml --env-file /opt/media-server/docker/.env ps
```

## Endpoints y puertos

Locales:
- Jellyfin: `http://HOST:8096`
- Calibre Web: `http://HOST:8083`
- Immich: `http://HOST:2283`
- Navegador Kasm (via WireGuard): `http://HOST:6901`
- Portal de aplicaciones: `http://HOST:8086`
- CV Manager directo: `http://HOST:8084`
- Portatiles Manager directo: `http://HOST:8085`

Externos (HTTPS por SWAG, segun proxy-confs):
- Jellyfin: `https://kamikix.duckdns.org`
- Calibre Web: `https://kamikix-calibre.duckdns.org`
- Immich: `https://kamikix-fotos.duckdns.org`
- Navegador VPN: `https://kamikix-vpn.duckdns.org`
- Portal con CV Manager y Portatiles Manager: `https://kamikix-web.duckdns.org`

## Variables importantes

Archivo: [docker/.env](docker/.env)

- `TZ`: zona horaria.
- `PUID` / `PGID`: uid/gid usados por rclone y contenedores linuxserver.
- `RCLONE_CONFIG_DIR`: ubicacion de `rclone.conf` en el host.
- `SYNC_INTERVAL`: intervalo de sincronizacion en segundos.
- `PELIS_DIR`, `MUSICA_DIR`, `FOTOS_DIR`, `FOTOS_2_DIR`, `FOTOS_3_DIR`, `CALIBRE_DIR`: rutas locales de contenido.
- `IMMICH_DB_PASSWORD`: password de PostgreSQL para Immich.
- `APPS_GATEWAY_PORT`, `CV_MANAGER_PORT` y `PORTATILES_MANAGER_PORT`: puertos locales de las aplicaciones.
- `GEMINI_API_KEY`: clave opcional para la busqueda en vivo de Portatiles Manager.
- `SWAG_*` y `DUCKDNS_TOKEN`: parametros de certificados y dominio.
- `WIREGUARD_*`: configuracion VPN.

## rclone bisync

Script: [docker/rclone/sync.sh](docker/rclone/sync.sh)

Sincroniza estas rutas:
- `/data/pelis` <-> `onedrive2:/NUBE/Pelis`
- `/data/musica` <-> `onedrive:/NUBE/Musica`
- `/data/fotos` <-> `onedrive:/Imágenes`
- `/data/fotos2` <-> `onedrive2:/fotos`
- `/data/fotos3` <-> `onedrive3:/Pictures`
- `/data/calibre` <-> `onedrive:/NUBE/Calibre Biblioteca`

Comportamiento:
- Primera ejecucion por carpeta: `--resync`.
- Ejecucion normal posterior: `bisync`.
- Si falla: elimina flag y reintenta con `--resync`.
- Estado persistente en volumen `rclone-bisync-state`.

La carpeta indicada por `FOTOS_3_DIR` debe existir en el host y permitir
lectura y escritura al UID/GID configurado para `rclone-sync`. Tras cambiar
el montaje, recrear el contenedor con `docker compose up -d rclone-sync`.

## Seguridad y buenas practicas

- No subir secretos a git:
  - `docker/.env`
  - `docker/rclone/rclone.conf`
  - claves/certs generados por SWAG y WireGuard.
- Rotar inmediatamente secretos reales si se han expuesto publicamente (tokens, passwords, email de administracion).
- Usar passwords fuertes para Immich, WireGuard y Kasm (`VNC_PW`).
- Limitar acceso publico con firewall y/o fail2ban si expones servicios.

## Operacion diaria

Actualizar imagenes y recrear contenedores:

```bash
cd /opt/media-server
docker compose -f docker/docker-compose.yml --env-file docker/.env pull
docker compose -f docker/docker-compose.yml --env-file docker/.env up -d
```

Parar todo:

```bash
docker compose -f docker/docker-compose.yml --env-file docker/.env down
```

Reiniciar un servicio:

```bash
docker compose -f docker/docker-compose.yml --env-file docker/.env restart jellyfin
```

Ver logs de un servicio:

```bash
docker compose -f docker/docker-compose.yml --env-file docker/.env logs -f immich-server
```

## Troubleshooting rapido

- Error de permisos en `/opt/media-server`:

```bash
sudo chown -R $USER:$USER /opt/media-server
```

- SWAG no emite certificados:
  - Revisar `DUCKDNS_TOKEN`, `SWAG_SUBDOMAIN`, `SWAG_VALIDATION` y apertura de puertos 80/443.

## DuckDNS: revisar y actualizar IP automatica

El stack incluye el servicio `duckdns-updater` en [docker/docker-compose.yml](docker/docker-compose.yml), que:
- Detecta la IP publica del host (`api.ipify.org`).
- Actualiza DuckDNS con tu token una sola vez al arrancar.
- Marca estado `healthy` tras esa actualizacion correcta.
- Queda en modo inactivo (sin bucle de actualizacion periodica).
- Hace que `swag` espere a esa primera actualizacion antes de arrancar.

Variables relacionadas en [docker/.env](docker/.env):
- `DUCKDNS_DOMAINS`: subdominios DuckDNS separados por coma (sin `.duckdns.org`).
- `DUCKDNS_TOKEN`: token de DuckDNS.

Levantar o recrear servicios:

```bash
docker compose -f docker/docker-compose.yml --env-file docker/.env up -d duckdns-updater swag
```

Ver estado del updater:

```bash
docker compose -f docker/docker-compose.yml --env-file docker/.env ps duckdns-updater swag
```

Ver logs de actualizacion:

```bash
docker compose -f docker/docker-compose.yml --env-file docker/.env logs -f --tail=50 duckdns-updater
```

Comparar IP publica actual vs DNS de DuckDNS:

```bash
PUBLIC_IP=$(curl -s https://api.ipify.org)
DNS_IP=$(getent ahostsv4 kamikix.duckdns.org | awk 'NR==1{print $1}')
echo "PUBLIC_IP=$PUBLIC_IP"
echo "DNS_IP=$DNS_IP"
```

Forzar una actualizacion manual puntual (sin esperar al intervalo):

```bash
curl "https://www.duckdns.org/update?domains=<subdominios>&token=<token>&ip=$(curl -s https://api.ipify.org)"
```

Si DuckDNS responde `OK`, la actualizacion fue aceptada.
  - Ver logs de `swag`.

- rclone no sincroniza:
  - Verificar [docker/rclone/rclone.conf](docker/rclone/rclone.conf).
  - Ver logs de `rclone-sync`.

- Immich no arranca:
  - Comprobar `IMMICH_DB_PASSWORD` consistente entre `immich-server` y `immich-postgres`.
  - Ver estado de `immich-redis` y `immich-postgres`.

## Notas

- Este proyecto prioriza datos persistentes en host y configuracion por variables de entorno.
- Los `proxy-confs` estan pensados para mantenerse versionados y desplegarse por git.
