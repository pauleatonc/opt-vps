# Servicios (Docker Compose)

Este repositorio levanta servicios con `docker compose` y persiste datos en la carpeta `./data` (montajes tipo bind).

## Estructura de carpetas requerida

Crea esta estructura **desde la raíz del repo** (donde está `docker-compose.yml`):

```text
.
├── docker-compose.yml
├── .env                # opcional (no se commitea)
└── data/               # no se commitea
    ├── portainer/      # Portainer: /data
    ├── uptime-kuma/    # Uptime Kuma: /app/data
    └── netdata/
        ├── config/     # Netdata: /etc/netdata
        ├── lib/        # Netdata: /var/lib/netdata
        └── cache/      # Netdata: /var/cache/netdata
```

Comandos rápidos:

```bash
mkdir -p \
  data/portainer \
  data/uptime-kuma \
  data/netdata/config \
  data/netdata/lib \
  data/netdata/cache
```

## Requisito: red externa

El `docker-compose.yml` declara una red **externa** llamada `monitoring_network`, por lo que debe existir antes de levantar los servicios:

```bash
docker network create monitoring_network || true
```

## Levantar servicios

```bash
docker compose up -d
```

## Variables opcionales (Netdata)

En `docker-compose.yml` existen estas variables para “claim” de Netdata (están vacías por defecto):

- `NETDATA_CLAIM_TOKEN`
- `NETDATA_CLAIM_URL`

Si las vas a usar, puedes definirlas en un archivo `.env` (este repo lo ignora según `.gitignore`).

Variables necesarias:
- TZ=America/Santiago

- PORTAINER_PORT=127.0.0.1:9000
- KUMA_PORT=127.0.0.1:3001
- NETDATA_PORT=127.0.0.1:19999

