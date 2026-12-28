# AGENTS.md — [Nombre del proyecto]

[Una o dos frases: qué es, para quién y cuál es su objetivo.]

## Stack y estructura
- [Tecnologías y versiones claves]
- Qué hay en cada carpeta o archivo importante (solo lo que no es obvio). 
- `docs/constitution.md`: principios. `specs/`: una carpeta por funcionalidad. `src/`: código. `tests/`: pruebas.
- `plan_proyecto.md`: plan general del proyecto (objetivos y arquitectura objetivo, aplica a todas las specs). No confundir con `specs/NNN-nombre/plan.md`, que es el diseño técnico de una spec específica.

## Comandos
- Cómo ejecutar, probar, hacer lint y compilar (comandos exactos, copiables). 
- Ejecutar: `[comando]` · Probar: `[comando]` · Lint: `[comando]` · Compilar: `[comando]`

## Convenciones
- Estilo de código, nombres, idioma de comentarios y textos.
- Patrones que hay que seguir (y cuál es el archivo de referencia). 

## Reglas de dominio / trampas conocidas
- Lo que es fácil hacer mal y el agente no puede deducir leyendo el código. 


## Memoria
- Al empezar, lee `MEMORY.md` para conocer el estado del proyecto y las decisiones
tomadas.
- Al terminar una tarea, actualízalo: estado actual, decisiones importantes (con su porqué) y errores a evitar.
- Mantenlo breve (máximo ~50 líneas): resume o elimina lo que ya no aporte.
- Si algo se convierte en una regla permanente, propón moverlo a `AGENTS.md` en lugar de dejarlo en la memoria.
- No guardes nunca datos sensibles (claves, tokens, datos personales). 


## Forma de trabajar
- Spec → aprobación → plan → aprobación → tareas → construir una a una → verificar.
- No escribas código sin una tarea aprobada. Cambios pequeños.
- Al terminar explica qué cambió, cómo se verificó y qué falta.

## Reglas
- Lee `docs/constitution.md` y la spec activa (`specs/NNN-*/`) antes de tocar código. 


## Límites
- ✅ Siempre: lo que debe hacer sin preguntar. Ej. actualizar `MEMORY.md` al terminar cada tarea; recordar al usuario hacer commit y `git push` al cerrar, sin ejecutarlos. 
- ⚠️ Pregunta antes: dependencias nuevas, archivos fuera del plan, cambios en el formato de datos.
- 🚫 Nunca:  lo que no debe tocar bajo ningún concepto, secretos, producción, `git push`, debilitar pruebas.

## Verificación
- Cómo comprobar que un cambio funciona antes de darlo por terminado. 
- Las pruebas y el lint pasan (muestra la salida) y cada requisito de la spec tiene evidencia.
