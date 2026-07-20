# Dockerfile De Cero A Buenas Practicas

Un Dockerfile describe como construir una imagen. Debe ser claro, reproducible y pequeno cuando sea posible.

## Orden recomendado

1. Elegir imagen base especifica.
2. Definir directorio de trabajo.
3. Copiar primero archivos de dependencias.
4. Instalar dependencias.
5. Copiar codigo.
6. Exponer puerto si aplica.
7. Definir comando de arranque.

## Buenas practicas

- No copiar archivos innecesarios.
- Usar `.dockerignore`.
- No ejecutar como root cuando no sea necesario.
- Evitar secretos dentro de la imagen.
- Fijar versiones importantes.
