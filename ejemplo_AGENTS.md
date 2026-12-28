# AGENTS.md — [Nombre del proyecto]

[Una o dos frases: qué es, para quién y cuál es su objetivo.]

## Stack y estructura
- Lenguaje y versión: `[por definir]`. Dependencias principales: `[por definir]`. Gestor: `[por definir]`.
- `src/`: código fuente, organizado por responsabilidad.
- `tests/`: pruebas automatizadas, con nombres que describan el comportamiento verificado.
- `docs/constitution.md`: principios que toda spec y todo plan deben cumplir.
- `specs/NNN-nombre/`: una carpeta por funcionalidad, con `spec.md`, `plan.md` y `tasks.md`.
- `plan_proyecto.md`: objetivos y arquitectura objetivo del proyecto (aplica a todas las specs). No confundir con `specs/NNN-nombre/plan.md`, que es el diseño técnico de una spec concreta.
- `MEMORY.md`: estado y decisiones acumuladas.

## Comandos
- Cómo ejecutar, probar, hacer lint y compilar (comandos exactos, copiables; si un apartado no aplica, indícalo y justifícalo).
- Ejecutar: `[comando]` · Probar: `[comando]` · Lint: `[comando]` · Compilar: `[comando]`

## Convenciones
- Estilo de código, nombres de archivos, funciones y variables, e idioma de comentarios y textos.
- Patrones que hay que seguir y cuál es el archivo de referencia. Comentarios solo cuando expliquen el porqué.

## Reglas de dominio / trampas conocidas
- Lo que es fácil hacer mal y el agente no puede deducir leyendo el código: invariantes, formatos de datos, límites de servicios externos, zonas sensibles.
- Si no hay ninguna, indícalo expresamente: «No hay reglas de dominio específicas».

## Memoria
- Al empezar, lee `MEMORY.md` para conocer el estado del proyecto y las decisiones tomadas.
- Al terminar una tarea, actualízalo: estado actual, decisiones importantes (con su porqué) y errores a evitar.
- Mantenlo breve (máximo ~50 líneas): resume o elimina lo que ya no aporte.
- Si algo se convierte en una regla permanente, propón moverlo a `AGENTS.md` en lugar de dejarlo en la memoria.
- No guardes nunca datos sensibles (claves, tokens, datos personales).

## Forma de trabajar
- Spec → aprobación → plan → aprobación → tareas → construir una a una → verificar.
- No escribas código sin una tarea aprobada. Cambios pequeños y enfocados.
- Si la tarea o el plan son incorrectos o imposibles, para y explícalo; no improvises otra solución.
- Al terminar explica qué cambió, cómo se verificó y qué falta.

## Reglas
- Lee `docs/constitution.md` y la spec activa (`specs/NNN-*/`) antes de tocar código.
- La spec manda: si el código y la spec difieren, se detiene y se pregunta.
- Las pruebas se escriben antes que el código y verifican los criterios de aceptación.

## Límites
- ✅ Siempre: actualizar `MEMORY.md` al terminar cada tarea; mostrar la salida de las pruebas; recordar al usuario hacer commit y `git push` al cerrar, sin ejecutarlos.
- ⚠️ Pregunta antes: dependencias nuevas, archivos fuera del plan, cambios en el formato de datos o en la arquitectura.
- 🚫 Nunca: secretos en el repositorio, `git push`, tocar producción, debilitar o saltar pruebas, añadir funcionalidades fuera de la spec.

## Verificación
- Cómo comprobar que un cambio funciona antes de darlo por terminado: `[procedimiento concreto del proyecto]`.
- Ejecutar el comando de pruebas declarado en Comandos, comprobar el lint si existe y aportar evidencia de que cada RF de la spec está cubierto.
