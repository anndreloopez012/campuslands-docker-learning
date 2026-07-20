# Ejercicio 01: Arquitectura de contenedores

**Nivel:** Experto

**Dificultad:** Inicial

**Contexto**

Estas trabajando como parte de un equipo tecnico que necesita levantar entornos locales de forma rapida, ordenada y repetible. El objetivo no es memorizar comandos, sino entender que problema resuelve cada parte de Docker y como documentarlo para que otra persona pueda repetirlo.

**Objetivo**

Disenar un ecosistema local con servicios claros y responsabilidades separadas.

**Que vas a practicar**

- Lectura cuidadosa de instrucciones.
- Uso profesional de terminal.
- Organizacion de archivos.
- Validacion tecnica antes de entregar.
- Documentacion clara para otros estudiantes.

**Paso a paso**

1. Lee completo este README antes de ejecutar comandos.
2. Crea una carpeta con tu nombre dentro de `resoluciones/`.
3. Trabaja solamente dentro de tu carpeta personal.
4. Ejecuta los comandos solicitados por el ejercicio.
5. Guarda archivos, notas, capturas o scripts que demuestren tu solucion.
6. Escribe un `README.md` corto dentro de tu entrega explicando que hiciste.
7. Valida el resultado antes de hacer commit.

**Estructura esperada de entrega**

```text
niveles/experto/ejercicio-01/resoluciones/nombre-apellido/
├── README.md
├── comandos-usados.md
└── archivos-del-ejercicio/
```

**Instrucciones detalladas**

- Usa comandos de Docker relacionados con el objetivo.
- Si creas un `Dockerfile`, explica cada instruccion importante.
- Si creas un `docker-compose.yml`, documenta servicios, puertos, volumenes y variables.
- Si algo falla, documenta el error y como lo resolviste.
- No uses credenciales reales.
- No subas `.env`; usa `.env.example` cuando necesites variables.

**Ejemplo de evidencia**

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs --tail=30
docker compose down
```

**Entregable esperado**

- Carpeta personal dentro de `resoluciones/`.
- README de solucion claro.
- Comandos usados.
- Archivos necesarios para reproducir el ejercicio.
- Evidencia de validacion.

**Reglas**

- No modificar entregas de otros estudiantes.
- No borrar archivos base.
- No subir carpetas generadas por Docker.
- No subir `.env` real.
- El Pull Request debe apuntar a `dev`.

**Errores comunes**

- Ejecutar comandos desde una carpeta incorrecta.
- Usar un puerto ocupado.
- Olvidar copiar `.env.example` como `.env`.
- No validar con `docker compose config`.
- Subir archivos que deben quedar ignorados.

**Pistas opcionales**

- Si el contenedor se apaga, revisa logs primero.
- Si no puedes entrar al servicio, revisa puertos.
- Si dos servicios no se comunican, revisa nombres y red.
- Si un cambio no aparece, revisa volumenes y cache.

**Como validar que quedo bien**

- El comando principal del ejercicio funciona sin errores.
- Cualquier persona puede leer tu README y repetir tu solucion.
- Tu carpeta no contiene credenciales reales ni archivos generados pesados.
- El PR pasa la validacion automatica de estructura.
