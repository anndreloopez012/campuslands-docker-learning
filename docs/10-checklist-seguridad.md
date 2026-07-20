# Checklist De Seguridad

Antes de entregar un ejercicio o stack, revisa:

## Archivos

- No existe `.env` en el commit.
- Existe `.env.example` si el ejercicio necesita variables.
- No hay passwords reales.
- No hay tokens, llaves privadas ni certificados reales.
- No se subieron carpetas `data`, `volumes`, `backups`, `dumps`, `node_modules`, `vendor`, `dist` o `build`.

## Dockerfile

- La imagen base tiene version clara.
- No copia archivos innecesarios.
- Usa `.dockerignore` cuando aplica.
- No guarda secretos dentro de la imagen.
- Ejecuta como usuario no root cuando el nivel lo exige.

## Compose

- Solo expone puertos necesarios.
- Los servicios tienen nombres claros.
- Los volumenes estan justificados.
- Las variables se pueden entender desde `.env.example`.
- El README explica como levantar y apagar el stack.

## Git

- El PR apunta a `dev`.
- La rama tiene nombre del estudiante.
- El commit usa convencion profesional.
- No modifica entregas de otros estudiantes.
