# Instrucciones para agentes de código

## Inicio de sesión

Antes de proponer o realizar cambios:

1. Lee [`BRIEFING.md`](./BRIEFING.md) para conocer el contexto de negocio de TrackFlow.
2. Lee [`memory-bank/projectbrief.md`](./memory-bank/projectbrief.md), [`memory-bank/techContext.md`](./memory-bank/techContext.md) y [`memory-bank/progress.md`](./memory-bank/progress.md).
3. Lee el README de cada área del repositorio que pueda verse afectada por la tarea.
4. Lee las reglas aplicables de `.agents/rules/` y la skill pertinente de `.agents/skills/`, si corresponde.
5. Comprueba la rama actual y el estado del árbol de trabajo antes de editar.

Si falta contexto necesario o hay datos contradictorios, explica la incertidumbre y pregunta antes de asumir algo que pueda afectar el diseño.

## Flujo de aprendizaje e implementación

- Trabaja en bloques pequeños y verificables. Antes de editar, explica el objetivo, el motivo, los archivos y el concepto que se practicará.
- Prefiere el cambio más pequeño que cumpla el requisito. No crees aplicaciones de producto ni un árbol paralelo de frontend/API como parte del hito de infraestructura de agentes.
- Después de implementar y verificar un bloque, explica cómo comprobarlo y hazle al estudiante una pregunta breve sobre el concepto. No empieces el siguiente bloque hasta que confirme que lo entendió.
- Informa explícitamente de los fallos de pruebas o validaciones. No describas un bloque como verificado si sus comprobaciones relevantes fallaron o no se ejecutaron.

## Flujo obligatorio antes de cada commit

Completa estos pasos en orden antes de cada commit:

1. **Confirmar el alcance:** compara los archivos modificados con el bloque solicitado; detente y pregunta si fuera necesario cambiar archivos no relacionados o protegidos.
2. **Validar el cambio:** ejecuta las pruebas, comprobaciones o validaciones de documentación más pequeñas que correspondan y registra el resultado real.
3. **Revisar el contenido preparado:** inspecciona el diff staged para detectar errores, archivos accidentales, secretos o cambios ajenos; ejecuta comprobaciones de espacios en blanco.
4. **Actualizar la memoria del proyecto:** actualiza el archivo de `memory-bank/` correspondiente si cambió el contexto de negocio, una decisión técnica o el progreso.
5. **Hacer commit y push:** commitea solo los archivos verificados con un mensaje descriptivo y luego publica la rama del ejercicio. No hagas commit si falla una comprobación requerida.

Para este hito, usa la rama `feature/agent-memory-bank` y apunta la pull request final a `main`. Abre la PR solo después de verificar la lista de requisitos e incluye en su descripción un enlace directo a este archivo.

## Archivos y áreas que requieren confirmación explícita

No modifiques lo siguiente sin explicar primero por qué hace falta el cambio y recibir autorización explícita del desarrollador:

- `BRIEFING.md`, la fuente de verdad proporcionada para la empresa.
- `CONTEXT.md`, el archivo de contexto independiente de la plantilla; no lo reemplaces como efecto secundario de este hito.
- Los datasets fuente de `data/raw/`.
- Archivos `.env`, almacenes de credenciales u otros archivos que contengan secretos.
- Configuración de infraestructura, despliegue o CI cuando la tarea no requiera explícitamente esos cambios.

Nunca expongas valores secretos en logs, explicaciones o commits. Si una tarea parece requerir cambiar un área protegida, detente y pregunta en lugar de inferir una excepción.

## Ubicación de aplicaciones

Cuando una tarea futura solicite explícitamente aplicaciones de producto, sigue la estructura existente:

- Sitio web público de la empresa: `uis/website`
- Aplicación interna de la empresa: `uis/backoffice`
- APIs y servicios backend: `services/`

Lee el README del área correspondiente antes de añadir código de aplicación. No crees otro árbol de aplicaciones en una ruta distinta.
