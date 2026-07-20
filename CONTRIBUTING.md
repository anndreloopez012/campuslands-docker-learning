# Guia de contribucion

## Flujo obligatorio

```bash
git checkout dev
git pull origin dev
git checkout -b nombre-apellido/docker-ejercicio-xx
```

El Pull Request debe apuntar a `dev`. Los Pull Requests hacia `main` se rechazan porque `main` representa produccion estable.

## Entregas

Cada ejercicio debe resolverse dentro de:

```text
niveles/nivel/ejercicio-xx/resoluciones/nombre-apellido/
```

Ejemplo:

```text
niveles/basico/ejercicio-01/resoluciones/maria-lopez/
```

## Commits

Usa:

```text
tipo(scope): descripcion corta
```

Tipos recomendados:

- `feat`: nueva solucion o nuevo material.
- `fix`: correccion de error.
- `docs`: documentacion.
- `chore`: mantenimiento.
- `refactor`: mejora sin cambiar resultado.
- `test`: validaciones o pruebas.

## No permitido

- Subir `.env`.
- Subir datos reales o credenciales.
- Subir carpetas `data`, `volumes`, `node_modules`, `vendor`, `dist` o `build`.
- Modificar soluciones de otros estudiantes.
- Borrar archivos base del ejercicio.
- Abrir PR hacia `main`.
