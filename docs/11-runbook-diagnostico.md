# Runbook De Diagnostico

Usa este orden cuando un stack no funciona.

## 1. Revisar estado

```bash
docker compose ps
docker ps -a
```

## 2. Revisar logs

```bash
docker compose logs -f
docker compose logs --tail=50 nombre_servicio
```

## 3. Validar YAML

```bash
docker compose config
```

## 4. Revisar puertos

```bash
docker compose ps
lsof -i :PUERTO
```

## 5. Revisar variables

```bash
cat .env.example
test -f .env && echo "existe .env"
```

## 6. Revisar volumenes

```bash
docker volume ls
docker compose down
docker compose up -d
```

## 7. Reinicio limpio

Solo si entiendes que se perderan datos locales:

```bash
docker compose down -v
docker compose up -d
```
