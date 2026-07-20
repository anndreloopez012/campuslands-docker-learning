# Troubleshooting

Cuando algo falla, no adivines. Revisa estado, logs, puertos, variables y volumenes.

## Orden recomendado

```bash
docker compose ps
docker compose logs -f
docker compose config
docker ps -a
docker volume ls
docker network ls
```

## Fallos comunes

- Puerto ocupado.
- `.env` inexistente.
- Nombre de servicio incorrecto.
- Volumen ocultando archivos.
- Base de datos aun iniciando.
