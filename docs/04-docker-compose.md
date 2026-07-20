# Docker Compose

Docker Compose permite definir varios servicios en un archivo `docker-compose.yml`.

## Conceptos clave

- `services`: contenedores que forman el stack.
- `ports`: puertos expuestos hacia la maquina local.
- `volumes`: persistencia o montaje de archivos.
- `networks`: comunicacion entre servicios.
- `environment`: configuracion por variables.

## Comandos

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```
