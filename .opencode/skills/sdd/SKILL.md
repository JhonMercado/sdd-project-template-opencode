---
name: sdd
description: Úsala siempre que trabajes con Spec-Driven Development en este proyecto
(docs/constitution.md o cualquier archivo dentro de specs/) - redactar, revisar o cambiar
specs, planes y tareas, o implementar y validar tareas de una spec.
---

# Spec-Driven Development (SDD)
## Flujo
Constitución → Spec → Clarificación → Plan → Tareas → Implementación → Validación →
Cambio.
- Nunca pases a la siguiente fase sin la aprobación explícita del usuario.
- La spec manda: si algo no está en la spec, no se implementa. Si falta una decisión,
para y pregunta.
- Un cambio de requisitos se hace primero en la spec, luego en el plan y las tareas, y por último en el código.
- Cada spec vive en su carpeta: `specs/NNN-nombre/` con `spec.md`, `plan.md` y `tasks.md`.
- Al terminar cada fase, actualiza `MEMORY.md`. 

## Plantilla de spec (spec.md)
```
# Spec NNN — <Nombre>
Estado: borrador | aprobada | implementada
## Contexto y objetivo
- Referencia: plan_proyecto.md → objetivo/sprint <X> (omitir si no hay plan general).
## Usuarios
## Historias de usuario
- HU-1. Como <rol>, quiero <acción> para <beneficio>.
## Definiciones (solo si hay términos que puedan interpretarse de varias formas)
## Requisitos funcionales
## Requisitos no funcionales
## Seguridad y amenazas
- Activos y datos sensibles (incluidos datos personales y secretos): <...>
- Límites de confianza y superficie de entrada (quién puede hacer qué): <...>
- Amenazas y controles exigidos, en EARS verificable: RF-x: SI <condición de abuso>, ENTONCES EL SISTEMA <respuesta>.
## Casos límite
## Fuera de alcance
## Criterios de finalización
## Dudas abiertas
- [NECESITA ACLARACIÓN] <duda>
```
La spec describe el QUÉ y el POR QUÉ. Nada de stack, arquitectura ni nombres de archivos.

## Requisitos en EARS (en español)
- RF-x: CUANDO <evento>, EL SISTEMA <respuesta>.
- RF-x: SI <condición no deseada>, ENTONCES EL SISTEMA <respuesta>.
- RF-x: MIENTRAS <estado>, EL SISTEMA <respuesta>.
- RF-x: EL SISTEMA <comportamiento permanente>. 

Cada RF debe ser verificable: nada de "rápido", "intenso" o "bonito" sin un criterio
medible. Todo RF de seguridad debe tener al menos una prueba o evidencia
(docs/constitution.md:5).
## Plan (plan.md)
Archivos y responsabilidades · Funciones puras con dependencias externas inyectadas según AGENTS.md · Algoritmo en
pseudocódigo · Interfaz · Decisiones justificadas con su alternativa descartada ·
Estrategia de tests con el comando de pruebas declarado en `AGENTS.md` · Controles de seguridad derivados de los RF de seguridad (validación de entradas, autorización, secretos, cifrado, dependencias) y gestión de secretos · Coherencia con la arquitectura objetivo de `plan_proyecto.md` (si existe): toda desviación se documenta como decisión justificada con su alternativa descartada. Indica qué RF cubre cada parte.
## Tareas (tasks.md)
```
- [ ] **Tn. <Descripción>.** RF-x, RF-y
 - Hecho cuando: <comprobación verificable>.
```
Máximo 20-30 min por tarea, en orden de dependencia. Si salen más de 10, propón dividir
la spec. Incluye tareas y pruebas negativas para los RF de seguridad; cada control debe
tener evidencia verificable.
## Implementación
Una sola tarea cada vez: tests primero (en rojo), después el código, el comando de pruebas declarado en `AGENTS.md` en
verde, marcar la tarea y parar.
El comando de pruebas se lee de la sección Comandos de AGENTS.md; si no está definido, pregúntalo al usuario antes de ejecutarlo y anótalo allí.
Seguridad: nunca escribas secretos en código ni logs; valida entradas no confiables y comprueba autorización antes de accesos o acciones sensibles.

