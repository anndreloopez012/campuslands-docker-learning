# Seguridad En Docker

La seguridad empieza en desarrollo: imagenes pequenas, usuarios limitados, puertos necesarios y secretos fuera del repositorio.

## Checklist

- No subir `.env` real.
- No guardar passwords reales en README.
- No ejecutar como root si no hace falta.
- No exponer puertos que no se usan.
- Revisar imagenes base y versiones.
