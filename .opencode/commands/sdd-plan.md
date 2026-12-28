---
description: SDD · Genera el plan técnico de una spec aprobada
agent: plan
---
Lee docs/constitution.md, AGENTS.md, plan_proyecto.md (si existe) y specs/$1/spec.md. Usa la skill sdd.
NO escribas código.
Genera specs/$1/plan.md con: archivos que se crean o modifican y la
responsabilidad de cada uno, funciones puras con las dependencias externas inyectadas según AGENTS.md,
algoritmo en pseudocódigo, cómo se pinta en la interfaz,
decisiones técnicas justificadas (con su alternativa descartada), controles de
seguridad derivados de los RF de seguridad (validación de entradas,
autorización, secretos, cifrado, dependencias) y estrategia de tests con el
comando de pruebas declarado en AGENTS.md.
Todo debe respetar la constitución y cubrir todos los RF. Marca qué RF cubre
cada parte. Comprueba la coherencia con la arquitectura objetivo de plan_proyecto.md (si existe); documenta cualquier desviación como decisión justificada. Si la spec no está aprobada o tiene dudas abiertas, para y avísame.
Al terminar, explícame la arquitectura y los cambios aplicados y PARA hasta que confirme explícitamente antes de avanzar. 