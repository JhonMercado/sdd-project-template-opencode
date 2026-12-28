---
description: SDD · Valida la spec RF por RF (tests + verificación de interfaz)
agent: build
---
Recorre specs/$1/spec.md requisito por requisito. Para cada RF indica qué test
lo cubre y el resultado de ejecutarlo con el comando de pruebas declarado en AGENTS.md.
Los RF de interfaz, verifícalos con los medios declarados en AGENTS.md.
Si algún RF no está cubierto o falla, dilo claramente. NO arregles nada todavía.
Después comprueba los criterios de finalización y la seguridad (secretos,
validación de entradas, control de acceso, dependencias y evidencia de cada RF
de seguridad; si falta análisis de amenazas o evidencia, emite CAMBIOS NECESARIOS)
y dame un veredicto:
¿la spec está cumplida?
Al terminar, explícame el resultado y lo que implica para la arquitectura y PARA hasta que confirme explícitamente antes de avanzar. Al cerrar, recuérdame hacer commit y `git push` cuando lo apruebe; no los ejecutes.