# Campuslands Docker Learning

Ruta completa para aprender Docker desde cero hasta nivel experto mediante teoria guiada, ejercicios practicos, retos progresivos y entregas ordenadas por Git.

Este repositorio esta pensado para estudiantes que nunca han usado Docker y necesitan avanzar paso a paso hasta poder crear, revisar, diagnosticar y documentar entornos reales de desarrollo.

## Accesos Rapidos

| Necesitas | Ir a |
| --- | --- |
| Instalar Docker | [Instalacion de Docker](docs/01-instalacion-docker.md) |
| Entender comandos basicos | [Comandos esenciales](docs/02-comandos-esenciales.md) |
| Aprender Dockerfile | [Dockerfile de cero a buenas practicas](docs/03-dockerfile.md) |
| Aprender Docker Compose | [Docker Compose](docs/04-docker-compose.md) |
| Resolver problemas | [Troubleshooting](docs/08-troubleshooting.md) |
| Ver rubrica | [Rubrica](docs/RUBRICA.md) |
| Guia para maestros | [Guia para maestros](docs/GUIA-PARA-MAESTROS.md) |
| Empezar nivel basico | [Nivel basico](niveles/basico/README.md) |
| Continuar nivel intermedio | [Nivel intermedio](niveles/intermedio/README.md) |
| Practicar nivel avanzado | [Nivel avanzado](niveles/avanzado/README.md) |
| Llegar a nivel experto | [Nivel experto](niveles/experto/README.md) |

## Ruta De Aprendizaje

| Nivel | Enfoque | Ejercicios |
| --- | --- | --- |
| Basico | Comandos, imagenes, contenedores, puertos, logs, volumenes y primer Compose | 20 |
| Intermedio | Dockerfile, redes, bases de datos, Compose multi-servicio, healthchecks y entorno dev | 20 |
| Avanzado | Multi-stage, seguridad, registros, proxy, observabilidad y CI | 20 |
| Experto | Arquitectura, hardening, troubleshooting profundo, rendimiento y operacion | 20 |

## Estructura

```text
campuslands-docker-learning/
├── docs/
├── niveles/
│   ├── basico/
│   ├── intermedio/
│   ├── avanzado/
│   └── experto/
├── proyectos-finales/
└── .github/
```

## Como Trabaja El Estudiante

1. Lee la guia del tema en `docs/`.
2. Entra al ejercicio correspondiente.
3. Crea su solucion dentro de `resoluciones/nombre-apellido/`.
4. Valida con los comandos pedidos en el README del ejercicio.
5. Hace commit profesional y abre Pull Request hacia `dev`.

## Reglas Principales

- `main` es produccion estable.
- `dev` es la rama base para integrar ejercicios.
- Nadie debe subir directo a `main` o `dev`.
- Cada estudiante trabaja en su propia rama.
- Cada entrega va dentro de `resoluciones/nombre-apellido/`.
- No se permite subir `.env`, datos privados, volumenes, backups o archivos generados por contenedores.
- Los cambios entran por Pull Request hacia `dev`.

## Convencion De Rama

```bash
git checkout dev
git pull origin dev
git checkout -b nombre-apellido/docker-ejercicio-01
```

## Convencion De Commit

```text
tipo(scope): descripcion corta
```

Ejemplos:

```text
feat(basico-01): resolver primer contenedor
docs(intermedio-05): documentar red de servicios
fix(avanzado-10): corregir puerto del reverse proxy
```

## Validacion Rapida

```bash
docker --version
docker compose version
docker run hello-world
```
